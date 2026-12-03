---
title: Resources
---

# Resources

## Final Code (MPLAB X project)

[FillABot_Main.zip](FillABot_Main.zip) is the final program for my Main Control Board. It's what ran in the team system verification with all four boards. You can also download just [main.c](main.c).

- Built with MPLAB X v6.35 and XC8 v3.10 for the PIC18F57Q43 Curiosity Nano. It doesn't use MCC; all the setup is in `init()`.
- UP and DOWN pick preset 1 or 2, START runs a fill, STOP cancels. SW5 prints a status line, or forces Done while filling.
- It sends the pump command to Clay (J2) and the preset to Troy (J3), and reads Cole's flow status (J1) and Troy's weight status (J3). The pump stops when Troy's board says the target is reached, after 3 s with no flow, after 60 s, when STOP is pressed, or when the cup is lifted off the sensor.
- Every button, ribbon signal, and state change prints to a laptop over the Nano's USB. Open the Nano's COM port in PuTTY at 115200 baud, flow control None.
- The settings at the top of main.c: `FAKE_CUP` (skip the cup sensor for testing), `TROY_FAKE_WIRE` (test with a 5V wire on J3 pin 4 instead of Troy's board), `YELLOW_LED` (off, because R19 is the wrong value), and `NO_FLOW_MS`.

The pins and peripherals it uses are on my [Component Selection](../02-Component-Selection/Component-Selection.md#pin-assignments-and-peripheral-setup) page, and the states are in my [Appendix](../Appendix/index.md#main-board-states).

<details markdown="1">
<summary>Show main.c</summary>

```c
// Fill-A-Bot main control board - fill program (final version)
// Nikita Bangiyev, EGR 304 Team 201
// Used for the system verification with all four boards (Dec 2026)
// Every signal and state change prints to the laptop over the Nano's USB
// (open the Nano's COM port at 115200 baud, flow control None)

#include <xc.h>
#include <stdint.h>
#include <stdio.h>

#pragma config FEXTOSC = OFF
#pragma config RSTOSC = HFINTOSC_64MHZ
#pragma config MCLRE = EXTMCLR
#pragma config WDTE = OFF
#pragma config LVP = ON
#pragma config XINST = OFF
#pragma config MVECEN = OFF

#define _XTAL_FREQ 64000000

// ribbon codes from the team connection table
#define PUMP_STOP 0
#define PUMP_RUN 1

#define WT_NOT_READY 0
#define WT_BELOW 1
#define WT_REACHED 2
#define WT_ERROR 3

#define FLOW_NONE 0
#define FLOW_FLOWING 1
#define FLOW_FAULT 3

// timing in ms
#define NO_FLOW_MS 3000     // pump can run this long with no flow before it's a fault
#define FILL_MAX_MS 60000   // safety limit for one fill
#define DONE_MS 3000
#define CANCEL_MS 1000

// cup sensor: a cup blocks the light, so the reading goes UP
#define CUP_ON 2148         // above this = cup
#define CUP_OFF 1948        // below this = no cup

// testing only: 1 = pretend a cup is always there (skips the LDR)
#define FAKE_CUP 0

// 1 = Troy is faked with a 5 V wire (J5 pin 1 to J3 pin 4)
// 0 = Troy's real board is plugged into J3 (take the wire off first)
#define TROY_FAKE_WIRE 0

// 1 = use the yellow LED, 0 = keep it off
// R19 went in as 2.2 ohm instead of 2.2k, and turning the LED on was
// resetting the board, so the final version keeps it off
#define YELLOW_LED 0

// states
#define S_IDLE 0
#define S_FILLING 1
#define S_FAULT 2
#define S_DONE 3
#define S_CANCEL 4

const char *state_name[] = {"IDLE", "FILLING", "FAULT", "DONE", "CANCEL"};
const char *flow_name[] = {"00 no flow", "01 flowing", "10 not used", "11 sensor fault"};
const char *weight_name[] = {"00 not ready", "01 below target", "10 target reached", "11 error"};

// watch these in the debugger
volatile uint32_t ms;
volatile uint8_t yellow;    // 1 = yellow LED on
uint8_t state;
uint8_t preset;             // 0 = preset 1, 1 = preset 2
uint8_t flow;               // from Cole
uint8_t weight;             // from Troy
uint8_t pump;               // to Clay
uint8_t cup;                // 1 = cup on the sensor
uint16_t adc_value;

uint32_t t_enter, t_flow, t_blink;
uint8_t blinks_left;
uint16_t blink_ms;
uint8_t flow_last, flow_count, weight_last, weight_count;

// 1 ms tick from Timer2
void __interrupt() isr(void) {
    static uint8_t pwm = 0;
    if (PIR3bits.TMR2IF) {
        PIR3bits.TMR2IF = 0;
        ms++;
        // the yellow LED only gets 1 ms out of every 5 to keep the
        // current down on RD0 (R19 is the wrong value)
        pwm++;
        if (pwm >= 5) pwm = 0;
        LATDbits.LATD0 = !(YELLOW_LED && yellow && pwm == 0);
    }
}

uint32_t millis(void) {
    uint32_t t;
    INTCON0bits.GIE = 0;
    t = ms;
    INTCON0bits.GIE = 1;
    return t;
}

// printf sends through UART3 to the Nano's USB
void putch(char c) {
    while (!U3FIFObits.TXBE) {
    }
    U3TXB = c;
}

void stamp(void) {
    uint32_t t = millis();
    printf("[%lu.%03lu] ", t / 1000, t % 1000);
}

uint16_t read_adc(void) {
    uint16_t timeout = 0;
    ADCON0bits.ADGO = 1;
    while (ADCON0bits.ADGO) {
        timeout++;
        if (timeout > 20000) {
            ADCON0bits.ADGO = 0;
            return 0;
        }
    }
    return (uint16_t)((ADRESH << 8) | ADRESL);
}

void set_pump(uint8_t code) {
    LATDbits.LATD4 = (code >> 1) & 1;
    LATDbits.LATD3 = code & 1;
    if (code != pump) {
        pump = code;
        stamp();
        printf("Clay (pump) <- %s\r\n", code == PUMP_RUN ? "01 RUN" : "00 STOP");
    }
}

void set_preset(uint8_t p) {
    preset = p;
    LATFbits.LATF6 = (p >> 1) & 1;
    LATFbits.LATF5 = p & 1;
    stamp();
    printf("Troy (preset) <- %d%d preset %d\r\n", (p >> 1) & 1, p & 1, p + 1);
}

// why the PIC last reset (the PCON0 flags are 0 when that reset happened)
const char *reset_name(uint8_t r) {
    if (!(r & 0x02)) return "power on";
    if (!(r & 0x01)) return "BROWN-OUT (5 V dipped)";
    if (!(r & 0x08)) return "MCLR (programmer or reset pin)";
    if (!(r & 0x10)) return "watchdog";
    if (!(r & 0x04)) return "reset instruction";
    if (r & 0xC0) return "stack";
    return "unknown";
}

void print_status(void) {
    stamp();
    printf("STATUS: %s, preset %d, cup %s (adc %u = %lu mV), Cole %s, Troy %s, Clay %s\r\n",
           state_name[state], preset + 1, cup ? "yes" : "no", adc_value,
           (uint32_t)adc_value * 5000 / 4095, flow_name[flow], weight_name[weight],
           pump == PUMP_RUN ? "01 RUN" : "00 STOP");
}

// yellow blinks while idle (preset picked, or can't start)
void blink(uint8_t times, uint16_t speed) {
    blinks_left = times * 2;
    blink_ms = speed;
    t_blink = millis();
    yellow = 0;
}

void enter(uint8_t s) {
    state = s;
    t_enter = millis();
    stamp();
    printf("STATE -> %s\r\n", state_name[s]);
    blinks_left = 0;
    yellow = 0;
    if (s == S_FILLING) {
        t_flow = t_enter;
        yellow = 1;
        set_pump(PUMP_RUN);
    } else {
        set_pump(PUMP_STOP);
    }
}

void fault(const char *why) {
    stamp();
    printf("FAULT: %s\r\n", why);
    enter(S_FAULT);
}

void note(const char *msg) {
    stamp();
    printf("%s\r\n", msg);
    blink(3, 100);
}

// Cole's lines. My board already has 100k pull-downs on them (R26, R27).
// While we were debugging the ribbons I also started pulling them low for
// a split second before each read. It doesn't hurt anything, so it stayed.
uint8_t read_cole(void) {
    uint8_t i;
    LATCbits.LATC7 = 0;
    LATCbits.LATC6 = 0;
    INTCON0bits.GIE = 0;
    TRISCbits.TRISC7 = 0;
    TRISCbits.TRISC6 = 0;
    TRISCbits.TRISC7 = 1;
    TRISCbits.TRISC6 = 1;
    INTCON0bits.GIE = 1;
    for (i = 0; i < 20; i++) NOP();
    return (uint8_t)((PORTCbits.RC7 << 1) | PORTCbits.RC6);
}

// Troy's lines (R28, R29 pull-downs), same thing as Cole's. Skipped when
// the fake 5 V wire is on, since pulling a pin low that's wired straight
// to 5 V would short it.
uint8_t read_troy(void) {
    uint8_t i;
    if (!TROY_FAKE_WIRE) {
        LATEbits.LATE1 = 0;
        LATEbits.LATE0 = 0;
        INTCON0bits.GIE = 0;
        TRISEbits.TRISE1 = 0;
        TRISEbits.TRISE0 = 0;
        TRISEbits.TRISE1 = 1;
        TRISEbits.TRISE0 = 1;
        INTCON0bits.GIE = 1;
        for (i = 0; i < 20; i++) NOP();
    }
    return (uint8_t)((PORTEbits.RE1 << 1) | PORTEbits.RE0);
}

// read Cole's and Troy's ribbons, only accept a value after 3 reads in a row
void read_ribbons(void) {
    uint8_t f = read_cole();
    uint8_t w = read_troy();

    if (f == flow_last) {
        if (flow_count < 3) flow_count++;
    } else {
        flow_last = f;
        flow_count = 1;
    }
    if (flow_count == 3 && f != flow) {
        flow = f;
        stamp();
        printf("Cole (flow) -> %s\r\n", flow_name[f]);
    }

    if (w == weight_last) {
        if (weight_count < 3) weight_count++;
    } else {
        weight_last = w;
        weight_count = 1;
    }
    if (weight_count == 3 && w != weight) {
        weight = w;
        stamp();
        printf("Troy (weight) -> %s\r\n", weight_name[w]);
    }
}

void read_cup(void) {
    adc_value = read_adc();
    if (FAKE_CUP) {
        if (!cup) {
            cup = 1;
            stamp();
            printf("Cup sensor -> FAKE_CUP is on, cup always there\r\n");
        }
        return;
    }
    if (!cup && adc_value > CUP_ON) {
        cup = 1;
        stamp();
        printf("Cup sensor -> cup there (adc %u)\r\n", adc_value);
    }
    if (cup && adc_value < CUP_OFF) {
        cup = 0;
        stamp();
        printf("Cup sensor -> no cup (adc %u)\r\n", adc_value);
    }
}

void init(void) {
    // everything digital except RA5 (cup sensor)
    ANSELA = 0x20;
    ANSELB = 0;
    ANSELC = 0;
    ANSELD = 0;
    ANSELE = 0;
    ANSELF = 0;

    LATD = 0x07;    // LEDs off, pump outputs 00
    LATF = 0x09;    // Nano LED off, preset outputs 00, UART TX idle high
    TRISA = 0xFF;
    TRISB = 0xFF;
    TRISC = 0xFF;
    TRISE = 0xFF;
    TRISD = 0xE0;   // RD0-RD4 outputs
    TRISF = 0x96;   // RF0 (UART TX), RF3, RF5, RF6 outputs
    INLVLC = 0x3F;  // TTL levels on Cole's lines (RC6, RC7)
    INLVLE = 0xFC;  // TTL levels on Troy's lines (RE0, RE1)

    // ADC on RA5, 0-5V, right justified
    ADREF = 0x00;
    ADPCH = 0x05;
    ADCON0 = 0x94;

    // UART3 TX on RF0 -> Nano USB, 115200 baud
    RF0PPS = 0x26;
    U3BRGL = 138;
    U3BRGH = 0;
    U3CON0 = 0xA0;
    U3CON1 = 0x80;
    U3CON2 = 0x00;

    // Timer2: 64 MHz / 4 / 64 = 250 kHz, 250 counts = 1 ms
    T2CLKCON = 0x01;
    T2HLT = 0x00;
    T2RST = 0x00;
    T2PR = 249;
    T2TMR = 0;
    PIR3bits.TMR2IF = 0;
    PIE3bits.TMR2IE = 1;
    T2CON = 0xE0;
    INTCON0bits.GIE = 1;

    __delay_ms(50);
}

void main(void) {
    uint8_t buttons, last_buttons = 0x0F, pressed;
    uint8_t dbg, last_dbg = 1;
    uint32_t now, t10 = 0, t50 = 0;
    uint8_t why;

    why = PCON0;
    PCON0 = 0x3F;   // reset the flags so the next reset shows its own cause
    init();
    printf("\r\n\r\nFill-A-Bot main board, Team 201\r\n");
    printf("Reset cause: %s (PCON0 = %02X)\r\n", reset_name(why), why);
    printf("UP = preset 1, DOWN = preset 2, START, STOP, SW5 = status (forces DONE while filling)\r\n");
    set_preset(0);
    stamp();
    printf("Clay (pump) <- 00 STOP\r\n");
    read_cup();
    enter(S_IDLE);

    // a button that's already held down at start-up doesn't count as a press
    last_buttons = PORTA & 0x0F;
    last_dbg = PORTFbits.RF4;

    while (1) {
        now = millis();

        // Nano LED blinks so I know it's running
        LATFbits.LATF3 = (now / 500) & 1;

        if (now - t50 >= 50) {
            t50 = now;
            read_cup();
        }

        if (now - t10 < 10) continue;
        t10 = now;

        read_ribbons();

        // buttons are active low, "pressed" = went from 1 to 0
        buttons = PORTA & 0x0F;
        pressed = last_buttons & (uint8_t)~buttons;
        last_buttons = buttons;

        // SW5 debug button: while filling it forces DONE (in case Troy's
        // scale isn't working), any other time it prints the status
        dbg = PORTFbits.RF4;
        if (last_dbg && !dbg) {
            if (state == S_FILLING) {
                stamp();
                printf("SW5: forcing DONE (debug)\r\n");
                enter(S_DONE);
                last_dbg = dbg;
                continue;
            } else {
                print_status();
            }
        }
        last_dbg = dbg;

        if ((pressed & 0x08) && state != S_IDLE && state != S_CANCEL) {
            stamp();
            printf("STOP pressed\r\n");
            enter(S_CANCEL);
            continue;
        }

        switch (state) {
        case S_IDLE:
            if (pressed & 0x08) {
                stamp();
                printf("STOP pressed (already stopped)\r\n");
            }
            if (pressed & 0x01) {
                set_preset(0);
                blink(1, 200);
            }
            if (pressed & 0x02) {
                set_preset(1);
                blink(2, 200);
            }
            if (pressed & 0x04) {
                stamp();
                printf("START pressed\r\n");
                if (!cup) note("Can't start: no cup");
                else if (flow == FLOW_FAULT) fault("Cole's flow sensor says 11 (fault)");
                else if (weight == WT_ERROR) fault("Troy's scale says 11 (error)");
                else if (weight == WT_REACHED) note("Can't start: cup is already full");
                else if (weight != WT_BELOW) note("Can't start: Troy's scale is not ready");
                else enter(S_FILLING);
            }
            if (blinks_left > 0 && now - t_blink >= blink_ms) {
                t_blink = now;
                yellow = !yellow;
                blinks_left--;
            }
            break;

        case S_FILLING:
            if (flow == FLOW_FLOWING) t_flow = now;

            if (weight == WT_REACHED) enter(S_DONE);
            else if (!cup) {
                stamp();
                printf("Cup removed\r\n");
                enter(S_CANCEL);
            }
            else if (flow == FLOW_FAULT) fault("Cole's flow sensor says 11 (fault)");
            else if (weight == WT_ERROR) fault("Troy's scale says 11 (error)");
            else if (weight == WT_NOT_READY) fault("Troy's scale went to 00 (not ready)");
            else if (now - t_flow >= NO_FLOW_MS) fault("no flow from Cole's board for 3 s");
            else if (now - t_enter >= FILL_MAX_MS) fault("fill took longer than 60 s");
            break;

        case S_FAULT:
            yellow = (now / 125) & 1;     // fast flash until STOP
            break;

        case S_DONE:
            yellow = ((now - t_enter) / 500) % 2 == 0;   // slow blink
            if (now - t_enter >= DONE_MS) enter(S_IDLE);
            break;

        case S_CANCEL:
            if (now - t_enter >= CANCEL_MS) enter(S_IDLE);
            break;
        }
    }
}
```

</details>

## Hardware Test Code

[Rev7_HW_Test.zip](../07-Microcontroller-Code/Rev7_HW_Test.zip) is the program I used for the individual subsystem verification. It checks the ribbon outputs, ribbon inputs, and the cup sensor ADC. It's explained on my [Microcontroller Code](../07-Microcontroller-Code/Code.md) page.

## CAD

My board doesn't have any 3D-printed parts, so I don't have any CAD files for this page.

## Design Files

| File | What it is |
|---|---|
| [KiCad project (Rev 7.1)](../04-Schematic/EGR304_Main_Control_Nikita_Rev7.1.zip) | Schematic, PCB, footprint library, symbols, and 3D models |
| [Gerber files](../06-PCB/NikitaBangiyev201.zip) | What I sent to be manufactured |
| [Schematic PDF](../04-Schematic/Nikita-Main-Control-Schematic.pdf) | Full-size schematic |
| [PCB layout PDF](../06-PCB/PCB_Layout.pdf) | Top and bottom of the board |
| [Block diagram source](../01-Block-Diagram/nikita-block-diagram-final-source.zip) | draw.io file and PNG |
| [Power budget](../05-Power-Budget/Fill-A-Bot-Main-Control-Power-Budget-Final.xlsx) | Final spreadsheet |
