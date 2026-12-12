# Your own eSIM

In [Part 1](../vowifi/1-esim.md), a commercial provider put your SIM's values on your phone's eSIM. Part 4 shows what happens in that step, and how to build both sides yourself: an **[eUICC](../wiki/glossary.md#euicc)**, the chip that holds eSIMs, on an ESP32 board; and an **[SM-DP+](../wiki/glossary.md#sm-dp)**, the server phones download eSIMs from.

<figure markdown>
![An ESP32-S3 board wired to a SIM adapter, with NekokoLPA2 on an iPhone managing it over Bluetooth](img/esp32-euicc-nekokolpa2.jpg){ width="520" }
<figcaption>An ESP32-S3 wired to a SIM adapter: an eSIM chip you build yourself, managed from a phone over Bluetooth.</figcaption>
</figure>

## How a phone downloads an eSIM

This is **Remote SIM Provisioning** ([RSP](../wiki/glossary.md#rsp)), set out by the GSMA in [SGP.22](https://www.gsma.com/esim/wp-content/uploads/2023/12/SGP.22-v3.1.pdf). The Wiki shows [every download step, and how push works](../wiki/esim/download.md); in short:

```mermaid
sequenceDiagram
    participant L as LPA<br>(phone, or lpac)
    participant E as eUICC
    participant S as SM-DP+
    Note over L: Reads the activation code:<br>LPA:1$smdp.example.com$ABC123
    E->>S: Prove you're a genuine SM-DP+ (through the LPA)
    S-->>E: Signed with its certificate
    S->>E: Now prove you're a genuine eUICC
    E-->>S: Signed with its certificate, with its EID
    S->>E: The profile, encrypted for this eUICC only
    E-->>S: Installed
```

The SM-DP+ proves itself first, so the eUICC never shows its identity to a server it doesn't trust.

| Part | What it is |
|---|---|
| **eUICC** | The chip, soldered in the phone or on a card. Each has an **[EID](../wiki/glossary.md#eid)**, its serial number, and holds several profiles, of which one is enabled. |
| **Profile** | One eSIM: a SIM's files, applications and keys. [What's in one](../wiki/esim/index.md#what-a-profile-is). |
| **[LPA](../wiki/glossary.md#lpa)** | The software that manages the eUICC: the phone's eSIM settings, or apps such as [lpac](https://github.com/estkme-group/lpac) and [NekokoLPA2](https://github.com/iebb/NekokoLPA2) |
| **SM-DP+** | The server that builds each profile for one eUICC and sends it |
| **Activation code** | What a QR code holds: `LPA:1$` the SM-DP+'s address `$` a matching ID for one profile |

## Why you can't just run an SM-DP+ for your phone

The eUICC and the SM-DP+ check each other's certificates. Both must come from a **certificate issuer** (CI) that the other trusts:

| | Real eUICCs, in phones | Test eUICCs |
|---|---|---|
| Trusted CI | The GSMA's | The GSMA's **[SGP.26](../wiki/glossary.md#sgp26) test CI**, whose keys are public |
| SM-DP+ they accept | Commercial ones, which paid for a GSMA certificate | Any, with a certificate from the test CI, including yours |
| Example | Your phone's built-in eSIM | [esp32-euicc](https://github.com/cyyself/esp32-euicc), [SGP.26](https://www.gsma.com/solutions-and-impact/technologies/esim/wp-content/uploads/2025/01/SGP.26-3.0.2.pdf) test cards |

That's why Part 1 used a provider with a GSMA certificate. With a **test eUICC**, there's no such limit: you can download profiles from your own SM-DP+, or from a free test one.

!!! warning "Test eUICCs aren't secure"
    The SGP.26 test keys are public, so anyone can make an SM-DP+ that a test eUICC trusts. Use test eUICCs for lab SIMs only. Commercial carriers' SM-DP+s refuse them, so they can't hold a real carrier's eSIM.

## What you'll use

| Project | What it is |
|---|---|
| [esp32-euicc](https://github.com/cyyself/esp32-euicc) | Firmware that turns an ESP32-S3 or ESP32-C6 board into a test eUICC. Wired to a phone's SIM tray, it's the phone's SIM. |
| [freersp](https://github.com/cyyself/freersp) | An SM-DP+ for test eUICCs. Its [test eSIM page](https://rsp.cyyself.name/demo) makes a profile from your [IMSI](../wiki/glossary.md#imsi), [Ki](../wiki/glossary.md#ki) and [OPc](../wiki/glossary.md#opc), with no account. |

## What you need

- **Everything from [Part 1](../vowifi/index.md)**, with or without Open5GS: your eSIM will be a lab SIM, like the others.
- **An ESP32-S3 board**, such as an ESP32-S3-DevKitC-1. The ESP32-C6 works too, but has no USB card reader of its own.
- **A SIM extender**: a flex circuit shaped like a SIM, whose other end has pads for wires. Search for "SIM test board" or "SIM extender".
- **A computer** with Linux or macOS, to build and flash the firmware.
- **A phone whose SIM tray runs at 3 V**, or a level translator for those that only use 1.8 V. An iPhone 13 Pro has worked wired directly.

Or, if you have an SGP.26 test eUICC card already, skip to [chapter 2](2-profile.md).

[Next: build an eUICC](1-euicc.md){ .md-button .md-button--primary }
