# Inside the card

A SIM is a small computer, not a memory card. This page shows what runs on it and what it stores: its commands, its files and applications, its PIN and PUK, and how an eSIM differs.

## A tiny computer

A SIM has its own processor, storage and operating system. The phone can't read its memory directly. It can only send **commands**, called [APDUs](../glossary.md#apdu), and the card decides how to answer:

| Command | What it does |
|---|---|
| `SELECT` | Open a folder, file or application |
| `READ BINARY`, `READ RECORD` | Read a file |
| `UPDATE BINARY` | Write a file, if allowed |
| `VERIFY PIN` | Check a PIN |
| `AUTHENTICATE` | Answer a network's challenge, using [Ki](../glossary.md#ki) |

There is no command that reads Ki or OPc. The card keeps both in protected storage and uses them only inside, to answer `AUTHENTICATE`: it never gives them out, to the phone or anyone else. A carrier, or you with a programmable card, can write them, but not read them back.

## Files and applications

Most of a SIM's storage is a small tree of files:

```mermaid
flowchart LR
    MF["MF<br>the root"] --> USIM["ADF.USIM<br>the USIM application"]
    MF --> ISIM["ADF.ISIM<br>the ISIM application,<br>optional"]
    MF --> ICCID["EF.ICCID<br>the card's serial number"]
    MF --> DIR["EF.DIR<br>the applications on the card"]
    USIM --> IMSI["EF.IMSI<br>the IMSI"]
    USIM --> SPN["EF.SPN<br>the carrier name shown"]
    USIM --> PLMN["EF.PLMNwAcT<br>preferred networks"]
    ISIM --> IMPI["EF.IMPI<br>the IMS login name"]
    ISIM --> IMPU["EF.IMPU<br>the IMS public address"]
    ISIM --> DOM["EF.DOMAIN<br>the IMS home domain"]
```

**MF** (Master File) is the root, a **DF** (Dedicated File, such as `DF.GSM` below) is a folder, an **EF** (Elementary File) is a file, and an **ADF** (Application Dedicated File) is an application's folder. The phone reads `EF.DIR` to find which applications the card has, then opens each by its ID (AID).

An **application** is a set of files plus a way of answering `AUTHENTICATE`, for one kind of network:

| Application | For | AID starts with |
|---|---|---|
| **SIM** | GSM (2G). Not a separate application on modern cards, just a folder (`DF.GSM`) | – |
| **USIM** | UMTS, LTE, 5G and Wi-Fi | `A0000000871002` |
| **ISIM** | Calls over [IMS](../glossary.md#ims) | `A0000000871004` |
| **CSIM** | CDMA networks | `A0000003431002` |

One card can hold several, and they can share the same Ki or have their own.

### Do you need an ISIM?

**No.** Without one, the phone builds its IMS identity from the [IMSI](../glossary.md#imsi):

```mermaid
flowchart LR
    I["IMSI<br>001010000000001"] --> D["Domain<br>ims.mnc001.mcc001.3gppnetwork.org"]
    I --> L["Login<br>001010000000001@ims.mnc001.mcc001.3gppnetwork.org"]
    I --> A["Address<br>sip:001010000000001@ims.mnc001.mcc001.3gppnetwork.org"]
```

After it registers, the IMS tells the phone its real phone number. Many carriers work this way, and so does this guide.

An ISIM is useful when a carrier wants:

- **A different IMS domain**, for example a virtual carrier that shares another carrier's IMSIs but runs its own IMS.
- **Separate keys for calls**, so a leaked IMS key doesn't expose the radio key.

For your own network, it only adds values to get wrong.

## PIN and PUK

These are two locks that stop someone using the SIM if they steal your phone or the card.

| | PIN | PUK |
|---|---|---|
| **What it is** | A 4–8 digit code you type when the phone starts | An 8-digit code that unlocks a blocked PIN |
| **Who sets it** | You can change it. The default is often `0000` or `1234` | The carrier. You can't change it |
| **Wrong tries allowed** | 3, then the PIN is blocked | 10, then **the SIM is locked for good** |
| **Where to find it** | You chose it, or it came with the card | The card's plastic holder, or ask the carrier |

```mermaid
flowchart LR
    A[Phone starts] --> B{Enter PIN}
    B -- right --> OK[SIM works]
    B -- 3 wrong --> C{Enter PUK}
    C -- right --> D[Set a new PIN] --> OK
    C -- 10 wrong --> X[SIM locked for good]
```

- **The SIM checks them, not the phone.** The counters are stored on the card, so moving it to another phone doesn't reset them.
- **Most people turn the PIN off.** The SIM then works without asking, but anyone who takes it can use your number.
- **There's also PIN2 and PUK2.** They protect a few settings, such as a fixed-dialing list. Hardly anything uses them now.
- **They don't protect Ki.** Nothing reads Ki out, PIN or not. The PIN only controls whether the card will work for the phone.

For SIMs you make yourself, the PIN and PUK are whatever you set when writing the card or making the eSIM profile. If the PIN is off, nobody is asked for it.

## eSIMs

An **eSIM** is a SIM whose contents are downloaded rather than written in a factory, onto a chip called an **[eUICC](../glossary.md#euicc)**. Each downloaded SIM is a **profile**: the same files, applications and keys as above. What a profile holds is in [What an eSIM is](../esim/index.md#what-a-profile-is), and how it gets onto the chip without anyone reading it in [Download and push](../esim/download.md).
