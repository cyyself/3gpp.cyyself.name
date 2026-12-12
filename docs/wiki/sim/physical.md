# How a phone talks to the card

Under the commands a phone sends a SIM, described in [Inside the card](card.md#a-tiny-computer), is one of the oldest interfaces in a phone: [ISO/IEC 7816-3](https://www.iso.org/standard/38770.html), from 1980s smart cards. [esp32-euicc](https://github.com/cyyself/esp32-euicc), the [eUICC](../glossary.md#euicc) you can build in [Part 4](../../esim/1-euicc.md), implements it on an ESP32's pins, so its [hardware notes](https://github.com/cyyself/esp32-euicc/blob/master/docs/hardware.md) show every detail below at work.

## The contacts

Seen from the gold contact side:

<figure>
<svg viewBox="0 0 420 220" width="420" role="img" aria-label="A SIM card's contacts, seen from the contact side: the left column C1 VCC, C2 RST, C3 CLK; the right column C5 GND, C6 unused, C7 I/O." style="max-width:100%;height:auto;font-family:inherit">
  <rect x="20" y="20" width="370" height="180" rx="18" fill="none" stroke="currentColor" stroke-width="3"/>
  <g font-size="15" text-anchor="middle">
    <rect x="60" y="45" width="120" height="40" rx="6" fill="#3f51b5" opacity=".85"/>
    <text x="120" y="70" fill="#fff">C1 · VCC</text>
    <rect x="60" y="95" width="120" height="40" rx="6" fill="#3f51b5" opacity=".85"/>
    <text x="120" y="120" fill="#fff">C2 · RST</text>
    <rect x="60" y="145" width="120" height="40" rx="6" fill="#3f51b5" opacity=".85"/>
    <text x="120" y="170" fill="#fff">C3 · CLK</text>
    <rect x="230" y="45" width="120" height="40" rx="6" fill="#3f51b5" opacity=".85"/>
    <text x="290" y="70" fill="#fff">C5 · GND</text>
    <rect x="230" y="95" width="120" height="40" rx="6" fill="none" stroke="currentColor" stroke-width="1" opacity=".5"/>
    <text x="290" y="120" fill="currentColor" opacity=".6">C6</text>
    <rect x="230" y="145" width="120" height="40" rx="6" fill="#3f51b5" opacity=".85"/>
    <text x="290" y="170" fill="#fff">C7 · I/O</text>
  </g>
</svg>
<figcaption>The contacts, seen from the gold side. C1 VCC: power. C2 RST: reset. C3 CLK: clock. C5 GND: ground. C7 I/O: data, both ways. C6: unused, or NFC on some cards.</figcaption>
</figure>

Only five matter. The phone supplies power, the clock and reset; the card has no clock of its own. **I/O** is a single wire for both directions, so only one side talks at a time. The phone holds it high through a resistor, and whichever side is sending pulls it low for a 0.

## Voltage

| Class | VCC | Used by |
|---|---|---|
| A | 5 V | Old phones and card readers |
| B | 3 V | Most phones, as a fallback |
| C | 1.8 V | Modern phones, first |

A phone powers the card at the lowest voltage first, reads its answer to reset, and powers it again at a higher one if the card doesn't list that class. esp32-euicc says it supports only class B, so phones move it to 3 V, which the ESP32's pins need.

## Reset and the ATR

1. The phone turns on VCC and CLK, holding RST low.
2. It raises RST. Within 40,000 clock cycles, the card must send its **Answer To Reset** ([ATR](../glossary.md#atr)): a few bytes that say how it wants to talk.
3. The phone may then send a **[PPS](../glossary.md#pps)** request, to talk faster.

esp32-euicc's ATR begins `3B 9A 96 …`: `3B` means bits are sent with the usual polarity and order, and `96` offers a faster speed, which most phones take.

## Speed and characters

The card has no clock of its own: it counts the phone's clock cycles, and each bit lasts a set number of them. After reset, that's 372 cycles; with PPS, the two sides can agree on far fewer:

| | Cycles per bit | At a 3.25 MHz clock |
|---|---|---|
| After reset | 372 | about 8.7 kbit/s |
| After PPS, as esp32-euicc offers | 16 | about 203 kbit/s |

Each byte is sent like an old serial port's: a start bit, 8 data bits, an even parity bit, then at least two bit-times of rest, 12 in all.

## T=0: how a command travels

Smart cards have two transmission protocols, both defined in **ISO/IEC 7816-3**, the standard for a card's electrical interface. [ETSI TS 102 221](https://www.etsi.org/deliver/etsi_ts/102200_102299/102221/), the standard for SIM cards (UICCs), takes them over: every phone must support both, and the card may use either. The card's ATR says which it supports, and nearly every SIM picks T=0.

| | T=0 | T=1 |
|---|---|---|
| Sends | Byte by byte | Whole blocks |
| Each unit carries | Nothing extra: the parity bit of each byte | A header (address, control, length) and a checksum |
| After an error | The byte is repeated | The block is repeated, and either side can ask for it |
| Long messages | Split into several commands by the phone | Chained in several blocks |
| Used by | Nearly every SIM | Many bank cards and card readers; every phone supports it, but few SIMs use it |

SIMs in phones nearly always use the byte-oriented **T=0**. The phone sends a 5-byte header, and the card answers each step with a **procedure byte**:

```mermaid
sequenceDiagram
    participant P as Phone
    participant C as Card
    P->>C: 00 88 00 81 22 (AUTHENTICATE, 34 bytes follow)
    C-->>P: 88 (go on: same as the command)
    P->>C: 10 RAND 10 AUTN
    C-->>P: 60 (wait, still working), repeated
    C-->>P: 61 35 (done: 53 bytes of answer ready)
    P->>C: 00 C0 00 00 35 (GET RESPONSE)
    C-->>P: C0, then DB 08 RES 10 CK 10 IK …, then 90 00
```

| Header byte | Meaning |
|---|---|
| CLA | Class: which standard, and which **logical channel** |
| INS | Instruction, such as `A4` SELECT, `B0` READ BINARY, `88` AUTHENTICATE |
| P1, P2 | Parameters: here `81` means "a USIM-style check" |
| P3 | How many bytes follow, or how many the phone expects back |

| Card's answer | Meaning |
|---|---|
| The INS byte | Go on: send the data, or here it comes |
| `60` | Wait: still working. Cards send it while they compute, for example a signature for an eSIM download |
| `90 00` | Done, all is well |
| `61 xx` | Done, and `xx` bytes of answer are waiting: fetch them with GET RESPONSE |
| `91 xx` | Done, and the card has something to ask the phone: a **SIM Toolkit** command |
| `63 Cx` | Wrong PIN: `x` tries left |
| `69 82` | Not allowed: for example, a PIN is needed first |

The answer to AUTHENTICATE starts with `DB` when the check passed, followed by RES, CK and IK. It starts with `DC` and an **AUTS**, the card's own counter, hidden and signed, when the card's counter says the challenge is old, so the network can resynchronize.

## Several conversations at once

The low bits of CLA choose a **logical channel**, opened with MANAGE CHANNEL. The phone keeps the [USIM](../glossary.md#usim) on channel 0 and opens others, for example for the [ISIM](../glossary.md#isim), or for the eSIM manager on an eUICC, so each conversation has its own selected file. esp32-euicc gives its USB and Bluetooth readers their own channels the same way, so you can manage it while it's in a phone.

## The card asks too

A card can't start a conversation: only the phone sends commands. So a card that wants something, such as showing a **SIM Toolkit** menu or refreshing after a profile switch, answers its next command with `91 xx`. The phone then sends FETCH, gets the card's request, does it, and reports back with TERMINAL RESPONSE. Phones send a STATUS command every so often, partly to give the card this chance.
