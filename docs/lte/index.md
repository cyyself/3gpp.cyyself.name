# LTE and VoLTE

In Part 3, your phones connect to your own LTE base station: they browse through your core network, call each other over LTE (**VoLTE**), and keep a call going as they move between LTE and Wi-Fi.

!!! danger "Keep the radio inside a Faraday cage"
    A base station transmits on frequencies that carriers pay for. In most countries, transmitting on them without a license is illegal, at any power. Walls don't stop radio: even at the lowest power, a base station in a room reaches past it, and can disturb real phones and the networks people rely on, including for emergency calls.

    **Put the base station and the phones inside a Faraday cage**: a shielded box or tent for radio testing, with the network cable through a shielded feedthrough. Use the lowest transmit power as well. Run it in the open only with a license that covers it, such as a test or experimental license, and within its terms.

## What's new in LTE

On Wi-Fi, a phone reaches your core through the [ePDG](../wiki/glossary.md#epdg)'s tunnel. On LTE, it reaches it through the base station, called an **[eNodeB](../wiki/glossary.md#enb)**:

```mermaid
flowchart TD
    P[Phone] -. radio .- E[eNodeB: pBS4100A]
    E -- "S1-MME: control, SCTP 36412" --> MME
    E == "S1-U: data, GTP-U on UDP 2152" ==> SGWU[SGW-U]
    MME --- HSS
    MME --- SGWC[SGW-C]
    SGWC --- SMF
    SGWU ==> UPF
    UPF ==> I((internet))
    UPF ==> IMS[easyims IMS]
    SMF --- PCRF
    PCRF --- IMS
```

Each box in the figure is one program, or one device:

| Part | Full name | What it does | When it's used |
|---|---|---|---|
| **eNodeB** | Evolved NodeB | The base station: talks to phones over the radio, and passes their messages to the MME and their data to the SGW-U | All the time a phone is on LTE |
| **[MME](../wiki/glossary.md#mme)** | Mobility Management Entity | Logs phones in, runs the [SIM check](../wiki/sim/index.md), tracks which cell each phone is in, and wakes idle phones for calls (paging) | When a phone attaches, moves, goes idle, or gets a call |
| **[HSS](../wiki/glossary.md#hss)** | Home Subscriber Server | The subscriber database: gives the MME the challenge for each SIM check, and the phone's APNs | At every attach |
| **[SGW-C](../wiki/glossary.md#sgw-c)** | Serving Gateway, control part | Sets up the phone's data path between the eNodeB and the UPF, and moves it when the phone changes cell | When a connection is set up, changed or closed |
| **[SGW-U](../wiki/glossary.md#sgw-u)** | Serving Gateway, user part | Carries the phone's data packets between the eNodeB and the UPF, over [GTP-U](../wiki/glossary.md#gtp-u) | For every packet the phone sends or gets |
| **[SMF](../wiki/glossary.md#smf)** | Session Management Function, here also LTE's PGW-C | Gives the phone its address on each APN, and tells the UPF where to send its data | When a connection is set up, as for Wi-Fi Calling |
| **[UPF](../wiki/glossary.md#upf)** | User Plane Function, here also LTE's PGW-U | Connects the phone's data to the internet or the IMS | For every packet |
| **[PCRF](../wiki/glossary.md#pcrf)** | Policy and Charging Rules Function | Decides each connection's priority, and asks for a call's own bearer when easyims says a call starts | When a connection is set up, and at every call |

The eNodeB never sees a SIM's keys. It only passes the phone's messages to the MME, and its data to the SGW-U. Which of these links are encrypted, and why VoLTE adds IPsec of its own, is in the Wiki's [Links, encryption and roaming](../wiki/core/links.md).

## What happens when a phone attaches

1. **It finds the cell.** The eNodeB broadcasts the network code `001 01`. A phone with a lab SIM recognizes it as home.
2. **It attaches.** The MME checks the SIM with the HSS, and asks the SGW-C and the SMF for a connection on the phone's first [APN](../wiki/glossary.md#apn), `internet`. The phone gets its addresses.
3. **It connects to the [IMS](../wiki/glossary.md#ims).** A phone with VoLTE on opens a second connection, on the `ims` APN. With it, the SMF tells it where the IMS is: the `p-cscf` address from `smf.yaml`, where easyims answers.
4. **It registers for calls,** as over Wi-Fi Calling, but without the outer tunnel: LTE's own radio encryption takes its place.

## How a VoLTE call gets its own capacity

A carrier keeps calls clear even when the cell is busy. Each call gets its own **bearer**, a channel on the radio with guaranteed capacity:

```mermaid
sequenceDiagram
    participant P as Phone on LTE
    participant I as easyims
    participant R as PCRF
    participant S as SMF to eNodeB
    P->>I: INVITE 1002
    I->>R: Rx: sound, at these ports
    R->>S: Gx: a bearer, QCI 1
    S-->>P: New bearer for the call
    Note over P,S: Voice goes on its own bearer
```

The bearer's **[QCI](../wiki/glossary.md#qci)**, its class, says what it carries: **1** for call sound, **2** for call video, **5** for the IMS's signaling, **9** for everything else. `o5gs-sub` gave each SIM the rules for QCI 1 and 2 in [Part 1](../vowifi/1-esim.md#make-the-sims).

## Moving between LTE and Wi-Fi

A phone with both can move its `ims` connection between them, even during a call. For the call to survive, the phone must keep its address, and the call's bearer must follow. Open5GS needs a few changes for that, which [chapter 4](4-handover.md) adds.

## What you need

- **Everything from [Part 1](../vowifi/index.md), with Open5GS.** If you chose easyims without it, you'll add it in [chapter 2](2-core.md#if-you-started-without-open5gs), keeping your SIMs. The server must be on the same network as the base station.
- **A Baicells pBS4100A**, an indoor LTE base station for band 40 (2300 to 2400 MHz), which you can find second-hand. This guide uses the [Baicells Toolkit](https://github.com/cyyself/baicells-toolkit) to manage it.
- **A Faraday cage** that fits the base station and your phones: an RF shield box, or a shielded tent, with shielded feedthroughs for the base station's network cable and power. Never pinch a cable in the door or zipper: radio leaks out along it. With gloves or glove ports, you can use the phones inside it. For [chapter 4](4-handover.md), the phones also need Wi-Fi inside the cage: put a small access point in it too, at its lowest power, on the same cable through a small switch.
- **Phones that support band 40** and VoLTE. iPhones and most European and Asian Android phones do, but many North American Android models don't. Check your exact model, since the same phone can come in versions with different bands:
    - **iPhone:** Apple's [Wireless and Cellular](https://www.apple.com/iphone/cellular/) page lists the LTE bands of every model. Find your model number in Settings → General → About.
    - **Android:** the maker's specifications page for your exact model, usually under *Network* or *Connectivity*. LTE band 40 is often written **B40**, or as **TDD-LTE** 2300 MHz.

[Next: set up the base station](1-enb.md){ .md-button .md-button--primary }
