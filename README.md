# ESE 123 Lab 8: SOS in C

**Interactive page:** https://cad281.github.io/ese123-lab8/

All labs: [⌂ Home](https://cad281.github.io/ese123-fall2026/) · [Lecture notes](https://cad281.github.io/ese123-fall2026/lecture/) · [Lab 1: DC Power & Ohm's Law](https://cad281.github.io/ese123-lab1/) · [Lab 2: Digital Multimeter](https://cad281.github.io/ese123-lab2/) · [Lab 3: SPICE & Soldering](https://cad281.github.io/ese123-lab3/) · [Lab 4: Function Generator & Scope](https://cad281.github.io/ese123-lab4/) · [Lab 5: Capacitors & Scope](https://cad281.github.io/ese123-lab5/) · [Lab 6: Operational Amplifiers](https://cad281.github.io/ese123-lab6/) · [Lab 7: Assembly Language & Buzzer](https://cad281.github.io/ese123-lab7/) · [Lab 8: SOS in C](https://cad281.github.io/ese123-lab8/) · [Lab 9: Stopwatch & Timer](https://cad281.github.io/ese123-lab9/) · [Lab 10: Crystal & Clock](https://cad281.github.io/ese123-lab10/) · [Lab 11: ADC & USB Charger](https://cad281.github.io/ese123-lab11/) · [Lab 12: USB-C & Final Assembly](https://cad281.github.io/ese123-lab12/)

A TA-written guide for ESE 123 students who are new to programming hardware: **what** you do in Pre-lab 8 and Lab 8, **why** it works, and **how** to do it step by step. The interactive page flashes Morse code with real timing, lets you flip port bits and watch the LEDs, walks through the debugger session, and shows the SOS code at every stage.

Handouts: [Pre-lab 8](https://github.com/cad281/ese123-fall2026/blob/main/handouts/lab08/) · [Lab 8 procedure](https://github.com/cad281/ese123-fall2026/blob/main/handouts/lab08/)

---

## What this lab is about

| You will… | Using… |
|---|---|
| (Pre-lab) Learn Morse code timing and read/write it on a dit grid | Paper or a spreadsheet |
| (Pre-lab) Trace LEDs D2–D7 through RP2 to port pins; turn on Q5 | Board schematic |
| Write, build and program your first C program | MPLAB X, XC8, Snap programmer |
| Pause the chip and flip single bits | MPLAB debugger, IO View |
| Flash S, O, then SOS | `_delay_ms()` |
| Clean up the code | `#define`, functions |
| Solder R8 (240 Ω) and Q6 (p-MOSFET) | Soldering iron |

## Why it matters

- C hides the registers and cycle counting you did by hand in Lab 7, so you can think about **what** the program does.
- **Active-low** outputs and **pnp/p-channel switches** are everywhere in embedded boards. Writing 0 to turn something ON is normal.
- The **debugger** is the fastest way to find out whether a problem is in your code or in your soldering.
- `#define` and **functions** turn 60 lines of copy-paste into a program you can read and change in one place.

## How to do it, step by step

### Pre-lab

1. **Morse rules:** dot = 1 dit on + 1 off; dash = 3 on + 1 off; letter gap = 3 dits total; word gap = 7 dits total.
2. **Timing questions:** count every dit (on and off, including gaps) and multiply by the dit length.
3. **Reading the grid:** 1 box = 1 dit. Runs of 1 lit box are dots, runs of 3 are dashes; a 3-box dark gap ends a letter, 7 ends a word.
4. **LED table:** follow each LED to RP2 and then to a PAn pin and its package pin number (D2 → PORTA bit 5 → pin 38 is given).
5. **Turn on Q5:** Q5’s base is on PC0. Make PC0 an output in `PORTC_DIR` and drive it low in `PORTC_OUT` (pnp turns on with 0).

### Lab: first program (steps 1–16)

1. Fixture plugged into AC and USB, power off, insert board, power on.
2. **File › New Project** → Microchip Embedded → Application Project(s).
3. Family **8-bit AVR MCUs**, device **ATmega4809**, tool **Snap**, compiler **XC8**, project name without spaces.
4. **Source Files › New › avr-main.c**, delete the template, type the program exactly.
5. **Build** (hammer) → `BUILD SUCCESSFUL`. **Make and Program Device** → `Programming Complete`. The LEDs flash dots.

### Debugger (steps 17–34)

1. Click the line numbers of `PORTA_DIR = 0b11111111;` and `PORTA_OUT = 0b00000000;` to set two breakpoints (red stop signs).
2. **Debug**: the chip stops at the first breakpoint (green arrow). **Continue**: it stops before the LED line; LEDs still dark.
3. **Window › Debugging › IO View** → PORTA → OUT = 0xFF (all filled = all high = all off).
4. Click bit 0 → it empties (0) → rightmost LED lights. Repeat for bits 1–5. Bits 6–7 aren’t connected. **Finish** the session.

### SOS (steps 35–45)

1. Copy the dot code three times and add `_delay_ms(400)` → **S** (it repeats: SSSS…).
2. Copy the S and change the on-times to 600 ms → **O**.
3. Add another S and `_delay_ms(800)` for the word gap → **SOS** (34 dits = 6.8 s per loop).
4. Print this first version to PDF.

### Cleaner code (steps 46–64)

1. `#define dit 200` (no semicolon) under `#define F_CPU`. **Edit › Replace** `_delay_ms (200)` → `_delay_ms (dit)` (15 matches). Write the others as `3*dit`, `2*dit`, `4*dit`. Try `dit 100`, then put it back.
2. Write `void dot (void)` and `void dash (void)` **above** `main`, and replace the long code with calls.
3. Write `S()` and `O()` (after dot/dash, before main). Then move the port setup into `setup()`.
4. Build, test, print the final version to PDF. Power off, remove the board.

### Solder for next week

1. **R8 = 240 Ω** (red, yellow, brown, gold), either direction.
2. **Q6**: metal side above the bold white line on the outline.
3. Solder and trim.

## What you should observe and why

| You see… | Because… |
|---|---|
| All LEDs dark when `PORTA_OUT = 0xFF` | LEDs are active-low; high = off |
| No LED lights at all | Q5 is off: PC0 not an output, or not driven low |
| SSSS… after step 38 | `while(1)` repeats the S forever |
| SOS looks rushed between repeats | Missing the extra 800 ms word gap |
| Changing `dit` changes the whole speed | `#define` is a find-and-replace before compiling |
| Compiler doesn’t know `S` | The function is written below `main` |

## Formula sheet

### Morse element timing

```
dot  = 1 on + 1 off
dash = 3 on + 1 off
```

**Use it when:** Writing the delay for each flash.

**Example:** dit = 200 ms → dot = 200 ms on, 200 ms off; dash = 600 ms on, 200 ms off.

### Gaps between letters and words

```
letter gap = 3 dits (add 2)
word gap   = 7 dits (add 4 more)
```

**Use it when:** Choosing the extra _delay_ms after a letter or word. Each dot/dash already ends with 1 dit of dark.

**Example:** At 200 ms/dit add 400 ms after a letter and another 800 ms after the last letter of a word.

### Total time of a message

```
T = (number of dits) × dit
```

**Use it when:** Pre-lab timing questions. Count on dits + every dark dit, including the gaps.

**Example:** “E” = 1 on + 1 off + 2 letter gap = 4 dits = 0.8 s at 200 ms.

### Bit n mask

```
bit n ↔ 2ⁿ = 1<<n
```

**Use it when:** Writing a binary constant for one pin.

- `bit 0`: 0b00000001 = 1
- `bit 5`: 0b00100000 = 32
- `bit 7`: 0b10000000 = 128

**Example:** PC0 → 0b00000001.

### Port registers

```
DIR: 1 = output, 0 = input
OUT: 1 = high, 0 = low
```

**Use it when:** Setting up any pin before using it.

**Example:** PORTC_DIR = 0b00000001 makes only PC0 an output.

### Active-low LEDs and pnp switches

```
LED on ⇔ its PAn pin = 0  AND  Q5 on (PC0 = 0)
```

**Use it when:** Predicting which LEDs light for given PORTA_OUT / PORTC_OUT values.

**Example:** PORTA_OUT = 0b11111011 with Q5 on → only PA2’s LED lights.


## Practice questions

**Q1.** With a dit of 150 ms, how long does the letter “K” (— • —) take including its letter gap?

<details><summary>Show answer</summary>

**1.8 s (12 dits)**. On 3, off 1, on 1, off 1, on 3, off 1 = 10 dits, then 2 extra dits of letter gap = 12 dits. 12 × 150 ms = 1.8 s.

</details>

**Q2.** How many dits does one full SOS loop take (including the 7-dit word gap at the end)?

<details><summary>Show answer</summary>

**34 dits**. S = 3 dots (6) + 2 = 8; O = 3 dashes (12) + 2 = 14; S = 8 but the word gap adds 4 more → 12. 8 + 14 + 12 = 34 dits = 6.8 s at 200 ms.

</details>

**Q3.** PORTA_DIR = 0b11111111, PORTC_DIR = 0b00000001, PORTC_OUT = 0b11111110 and PORTA_OUT = 0b11101111. Which PORTA bit’s LED is lit?

<details><summary>Show answer</summary>

**PA4 only**. Q5 is on (PC0 output, low). Active-low: the only 0 among bits 5…0 of PORTA_OUT is bit 4.

</details>

**Q4.** Same as above but PORTC_OUT = 0b11111111. How many LEDs light?

<details><summary>Show answer</summary>

**None**. PC0 high turns the pnp transistor Q5 off, so the LED row has no power regardless of PORTA.

</details>

**Q5.** Write the binary constant that has only bit 3 set.

<details><summary>Show answer</summary>

**0b00001000**. Bits are numbered from 0 on the right: 2³ = 8.

</details>

**Q6.** Why does #define dit 200; (with a semicolon) cause errors?

<details><summary>Show answer</summary>

**The ; gets pasted too**. #define is find-and-replace, so _delay_ms(3*dit) becomes _delay_ms(3*200;), which is a syntax error.

</details>

**Q7.** Your program calls S() inside main, but S is written below main. What happens?

<details><summary>Show answer</summary>

**Compile error/warning**. C must know about a function before it is used. Put S (and dot/dash before it) above main.

</details>

**Q8.** What does this text mean if 1 box = 1 dit: ■■■□■□■■■□□□■? (■ on, □ off)

<details><summary>Show answer</summary>

**K, followed by the first flash of the next letter**. ■■■ = dash, □ = 1 dit dark, ■ = dot, □, ■■■ = dash, then □□□ = a 3-dit letter gap. — • — is K. The last ■ belongs to the next letter.

</details>


## Report guide

- **Assembly vs C (4 pts):** compare readability, development time, timing control and portability, with one example from Lab 7 and one from Lab 8.
- **First SOS code (3 pts):** the longhand version from step 45.
- **Final SOS code (3 pts):** the `#define` + functions version from step 63, with comments.

<!--XQ-START-->
## Lecture notes & exam practice

Read first (from the [ESE 123 lecture notes](https://cad281.github.io/ese123-fall2026/lecture/)):

- [14. Analog vs digital & number systems](https://cad281.github.io/ese123-fall2026/lecture/#numbers): Analog signals are voltages proportional to something real. Digital signals use a few discrete levels, usually two (binary). Computers count…
- [16. Ports & C, Morse, LED drivers, ESD & electrical safety](https://cad281.github.io/ese123-fall2026/lecture/#ports): Each port (A…F) has registers: DIR (1 = output), OUT (what an output drives) and IN (what the pin reads). C lets you write PORTA_OUT = 0b111…

### Exam-style questions for Lab 8

**Q1** (Final review Q7). This code is running on your project. Which LED (D1–D7) is illuminated?
```
PORTA_DIR = 0b11111111;
PORTA_OUT = 0b11011111;
PORTC_DIR = 0b00100001;
PORTC_OUT = 0b11111110;
while (1) {}
```


<details><summary>Answer</summary>

**D2**. Only one PORTA pin is driven low: PA5 (bit 5 is the 0). LEDs light when their pin is low, the same rule as the Morse questions. On the lab board, PA5 drives D2; confirm with your schematic.

</details>

**Q2** (Practice set Q1 · Microcontroller). This code runs on your project. Which LED is lit? 
```
PORTA_DIR = 0b11111111;
PORTA_OUT = 0b11110111;
PORTC_DIR = 0b00100001;
PORTC_OUT = 0b11111110;
while (1) {}

```
 Options: D1–D7

<details><summary>Answer</summary>

**D4**. PA3 is the only PORTA bit driven low (LEDs are active-low) and PC0 = 0 turns on the LED-enable transistor, so the LED on PA3 (D4) lights.

</details>

**Q3** (Final review Q5). This code displays text in Morse code, as in your lab. What is the text? (setup: PORTA all outputs, PORTC_DIR = 0b00100001, PORTC_OUT = 0b11111110)
```
// LED on = PORTA_OUT 0x00, off = 0xFF
on 200, off 600
on 200, off 200, on 600, off 600
on 200, off 200, on 200, off 200, on 200, off 600
on 600, off 200, on 200, off 200, on 600, off 200, on 600, off 1400
```


<details><summary>Answer</summary>

**EASY**. LED is on when PORTA_OUT = 0. On 200 = dot, on 600 = dash; off 600 ends a letter, off 1400 ends the word. · | ·− | ··· | −·−− = E A S Y.

</details>

**Q4** (Practice Q16). Same idea with #define dit 200 and PORTC_OUT bit 0 (0 = LED on). What is the text?
```
on 3*dit, off 3*dit
on dit,   off 3*dit
on dit, off dit, on dit, off dit, on dit, off 3*dit
on 3*dit, off 7*dit
```


<details><summary>Answer</summary>

**TEST**. − | · | ··· | − = T E S T. Dash = 3 dits on, letter gap = 3 dits off, word gap = 7 dits off.

</details>

**Q5** (Practice set Q30 · Morse). This code blinks Morse (dit = 200 ms). What is the text? 
```
// on 3·dit, off 3·dit        → dash, letter gap
// on 1·dit, off 3·dit        → dot, letter gap
// on 1, off 1, on 1, off 1, on 1, off 3 → dot dot dot
// on 3·dit, off 7·dit        → dash, word gap

```


<details><summary>Answer</summary>

**TEST**. – = T, · = E, ··· = S, – = T.

</details>

**Q6** (Practice set Q17 · Ports & LEDs). Same code as Q16. Which LED can be illuminated? (D1–D9)

<details><summary>Answer</summary>

**D9**. PORTE_OUT bit 3 drives D9 on the project board.

</details>

**Q7** (Extra practice · TA-written, exam style). PORTA_OUT = 0b11011111 with all LEDs enabled. Which PORTA pin’s LED is on?

<details><summary>Answer</summary>

**PA5**. Only bit 5 is 0, and the LEDs are active-low.

</details>

**Q8** (Extra practice · TA-written, exam style). Morse ‘SOS’ with a 200 ms dot: how long is one dash?

<details><summary>Answer</summary>

**600 ms**. A dash is 3 dot-units: 600 ms.

</details>

**Q9** (Extra practice · TA-written, exam style). What does `_delay_ms(500);` do?

<details><summary>Answer</summary>

**Waits 0.5 s**. It is a busy-wait delay of 500 milliseconds.

</details>

**Q10** (Extra practice · TA-written, exam style). Which C line turns on Q5 (PC0, active-low) without changing other PORTC bits set to 1?

<details><summary>Answer</summary>

**PORTC_OUT = 0b11111110;**. Bit 0 = 0 turns the pnp transistor on; the other bits stay 1.

</details>

<!--XQ-END-->
