# Build your own cellular network

Your phone trusts a carrier because of a small set of numbers on its SIM. Create those numbers yourself, and **you** are the carrier.

This guide builds a small, private, working phone network, one part at a time. You'll use ordinary phones and open-source software: [easyims](https://github.com/cyyself/easyims) for calls and texts, over Wi-Fi Calling and VoLTE, and [Open5GS](https://open5gs.org/) for the core network, which LTE needs.

```mermaid
flowchart LR
    S["SIMs<br>how the check works"] --> P1["Part 1: Wi-Fi Calling<br>easyims"]
    P1 --> P2["Part 2: Wi-Fi with your SIM"]
    P1 -- "add Open5GS" --> P3["Part 3: LTE and VoLTE<br>pBS4100A"]
    P1 --> P4["Part 4: your own eSIM<br>esp32-euicc, freersp"]
```

## The projects behind it

The guide is built around five open-source projects:

| Project | What it is | Used in |
|---|---|---|
| [easyims](https://github.com/cyyself/easyims) | An IMS, ePDG, SMSC and SIM login server in one program | Parts 1, 2 and 3 |
| [easyepdg-dns](https://github.com/cyyself/easyepdg-dns) | A DNS server that points phones at your ePDG, with the address in its own IPv6 address; free to use at [easyepdg-dns.cyyself.name](https://easyepdg-dns.cyyself.name/) | Part 1 |
| [Open5GS](https://github.com/open5gs/open5gs) | An open-source LTE and 5G core network | Part 1 (optional) and Part 3 |
| [esp32-euicc](https://github.com/cyyself/esp32-euicc) | An eSIM chip (eUICC) running on an ESP32 | Part 4 |
| [freersp](https://github.com/cyyself/freersp) | A small SM-DP+, the server that eSIMs download profiles from | Part 4 |

The guide's own source is at [cyyself/3gpp.cyyself.name](https://github.com/cyyself/3gpp.cyyself.name).

## Start here: how SIMs work

Before building anything, see [how a network recognizes your SIM](wiki/sim/index.md). LTE, 5G and Wi-Fi Calling all rely on the same three values.

[How SIMs work](wiki/sim/index.md){ .md-button } [Start Part 1: Wi-Fi Calling](vowifi/index.md){ .md-button .md-button--primary }

## Part 1: Wi-Fi Calling

In [Part 1](vowifi/index.md), you'll make an eSIM, install it on a phone, and run the servers that let it call and text your other phones over Wi-Fi.

Wi-Fi Calling is the best place to begin because **it needs no radio**. There's no base station to buy and no spectrum to license, yet the SIM, the security and the call system are the same kind a carrier uses.

## Part 2: Wi-Fi with your SIM

In [Part 2](wifi/index.md), you'll make a Wi-Fi network that your phones join with their SIM, with no password, as carriers' Wi-Fi does. Wi-Fi Calling starts on it by itself.

## Part 3: LTE and VoLTE

In [Part 3](lte/index.md), you'll run your own LTE base station, a Baicells pBS4100A. Your phones browse over it, call over LTE (VoLTE), and keep a call going as they move between LTE and Wi-Fi.

## Part 4: Your own eSIM

In [Part 4](esim/index.md), you'll build an [eUICC](wiki/glossary.md#euicc), the chip that holds eSIMs, from an ESP32 board. Then you'll download your lab SIM onto it from an [SM-DP+](wiki/glossary.md#sm-dp), an eSIM server you can run yourself.

<figure markdown>
![An ESP32-S3 board wired to a SIM adapter, with NekokoLPA2 on an iPhone managing it over Bluetooth](esim/img/esp32-euicc-nekokolpa2.jpg){ width="420" }
<figcaption>An ESP32-S3 wired to a SIM adapter: an eSIM chip you build yourself, managed from a phone over Bluetooth.</figcaption>
</figure>

## Wiki

The Wiki explains how it all works, without the setup steps:

- **[SIMs](wiki/sim/index.md):** how a network recognizes a SIM, what's inside the card, how a phone talks to it, and how the SIM check changed from GSM to 5G
- **[Core network](wiki/core/index.md):** every function of LTE's and 5G's core, and what 5G changed, how base stations connect, what's encrypted, and how roaming works
- **[eSIM](wiki/esim/index.md):** how an eUICC and an SM-DP+ trust each other, how a profile is downloaded, and how eSIM push works
- **[VoWiFi](wiki/vowifi/index.md):** what Wi-Fi Calling is, how a call moves between LTE and Wi-Fi, and its security
- **[Glossary](wiki/glossary.md)**

## Before you start

!!! danger "No emergency calls"
    This network can't reach 112, 911 or any other real phone number. Never make a lab eSIM the only line on a phone someone relies on.

- **Stay on the test network code.** Every carrier has a three-digit country code (MCC) and a two- or three-digit network code (MNC). The guide uses **001/01** (also written `00101`), which is reserved for testing. Never use a real carrier's code.
- **Only use SIM keys you made yourself.** Never reuse example keys from documentation, or another SIM's keys: anyone who knows a SIM's keys can pretend to be that phone, or its network.
- **Keep radio in a Faraday cage.** Part 3's base station must stay inside a shielded box with the phones, unless you hold a license to transmit.
- **You should be comfortable with a Linux command line.** You don't need to know anything about mobile networks.
