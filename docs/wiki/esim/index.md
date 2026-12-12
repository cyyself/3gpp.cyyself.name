# What an eSIM is

An eSIM is a SIM you download instead of insert. This page explains what an eSIM is, and who takes part in downloading one. The next pages show how they trust each other, in [Certificates and authentication](trust.md), and how a profile reaches the chip, or is pushed to it, in [Download and push](download.md). It's all in the GSMA's **[SGP.22](https://www.gsma.com/esim/wp-content/uploads/2023/12/SGP.22-v3.1.pdf)**, *Remote SIM Provisioning* ([RSP](../glossary.md#rsp)); [Part 4](../../esim/index.md) does it with your own eUICC and SM-DP+.

## Chip and profiles

An **eSIM** is a SIM whose contents are downloaded rather than written in a factory. The chip is called an **eUICC**, and each downloaded SIM is a **profile**. One chip can hold several profiles.

First, here is what's inside a profile, and who takes part in delivering one.

### What a profile is

A profile is a file in a standard format (the TCA *eUICC Profile Package*), encoded in ASN.1 DER. It's a list of **profile elements**:

| Element | What it holds |
|---|---|
| `ProfileHeader` | Version, [ICCID](../glossary.md#iccid), and which applications the profile needs |
| `MF`, `Telecom`, `GenericFileManagement` | The file tree and file contents |
| `USIM`, `OPT-USIM`, `ISIM`, `CSIM` | Each application's folder and files: IMSI, carrier name, network lists… |
| `PinCodes`, `PukCodes` | PIN and PUK values |
| `AKAParameter` | **Ki, OPc, the algorithm** ([Milenage](../glossary.md#milenage), or the newer 3GPP algorithm TUAK) and counter settings |
| `SecurityDomain`, `RFM` | Keys the carrier uses to update the card over the air |
| `Application` | **Optional Java Card applets**, such as SIM Toolkit menus |
| `End` | End marker |

So a profile is mostly **data**: files to create and keys to store.

When an eUICC installs a profile, it reads each element in turn: it creates the files, stores the PINs, Ki and OPc, and installs any applets.

### Who runs the USIM?

**The card's own firmware.** The USIM's behavior, such as answering the [APDU](../glossary.md#apdu) commands `SELECT`, `READ BINARY` and `AUTHENTICATE` and running Milenage, is built into the eUICC's operating system. The profile supplies only the inputs:

- When the phone opens the USIM, the card opens that profile's USIM folder.
- When the network sends a challenge, the card runs its built-in Milenage with that profile's Ki and OPc.

The only code a profile can carry is in `Application` elements: Java Card programs run by the card's Java virtual machine. Most profiles have none, or a small SIM Toolkit applet.

### Several profiles on one chip

Each profile lives in its own sealed slot, an **[ISD-P](../glossary.md#isd-p)**. A master slot, the **[ISD-R](../glossary.md#isd-r)**, creates, enables and deletes them. Enabling a profile just changes which slot's files and keys the phone sees. Usually only one is enabled at a time. Newer eUICCs can enable two at once, for dual-SIM phones.

!!! tip "Look inside a profile"
    [pySim](https://gitea.osmocom.org/sim-card/pysim) can decode profile files (`contrib/saip-tool.py`). You'll see the file tree and the `AKAParameter` element in readable form.

## The players

```mermaid
flowchart TD
    subgraph Device
        direction LR
        L[LPA] <-- "ES10: APDUs" --> E[eUICC]
    end
    L -- "ES11: HTTPS" --> S[SM-DS]
    L -- "ES9+: HTTPS" --> D[SM-DP+]
    E <-. "ES8+: end to end,<br>through the LPA" .-> D
    D -- "ES12" --> S
    O[Carrier] -- "ES2+" --> D
```

| Part | Job |
|---|---|
| **eUICC** | Embedded UICC: the chip. It has a 32-digit serial number, the **[EID](../glossary.md#eid)**, and holds profiles in its ISD-P slots, managed through its ISD-R. |
| **[LPA](../glossary.md#lpa)** | The software in the device: the phone's eSIM settings, or [lpac](https://github.com/estkme-group/lpac). It carries messages between the eUICC and the servers, but can't read the profile. |
| **SM-DP+** | Subscription Manager Data Preparation: builds each profile for one eUICC, encrypts it for that chip only, and sends it |
| **[SM-DS](../glossary.md#sm-ds)** | A noticeboard: tells an eUICC that an SM-DP+ has a profile waiting for it |
| **Carrier** | Orders profiles from the SM-DP+, with the SIMs' values |

The names on the arrows are SGP.22's interfaces. **ES8+** is the important one: the SM-DP+ talks to the eUICC end to end, and the LPA only passes the messages along.
