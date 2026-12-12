# Links, encryption and roaming

How a base station connects to the core network, which of the links on the way are encrypted, how a phone works on another carrier's network, and why that's the reason VoLTE wraps its signaling in IPsec of its own.

## How a base station connects

A base station has two links to the core: one for **control** (signaling), one for the phones' **data**. Base stations also talk to their neighbors, to hand phones over.

```mermaid
flowchart LR
    P[Phone] -. "radio" .- E[eNodeB]
    E -- "S1-MME: S1AP over SCTP" --> MME
    E == "S1-U: GTP-U over UDP" ==> SGW[SGW-U]
    E -. "X2: handovers" .- E2[Neighbor eNodeB]
```

| | LTE | 5G |
|---|---|---|
| Control | **S1-MME**: [S1AP](https://www.3gpp.org/DynaReport/36413.htm) over [SCTP](../glossary.md#sctp), port 36412, to the [MME](../glossary.md#mme) | **N2**: NGAP over SCTP, port 38412, to the AMF |
| Data | **S1-U**: [GTP-U](../glossary.md#gtp-u) over UDP, port 2152, to the SGW-U | **N3**: GTP-U, port 2152, to the UPF |
| Between base stations | **X2** | **Xn** |

[GTP-U](https://www.3gpp.org/DynaReport/29281.htm) wraps each of the phone's IP packets in a small header that names its tunnel, and sends it in UDP. It doesn't encrypt anything.

## What's encrypted, hop by hop

Encryption in a mobile network is in layers, and each layer ends somewhere different:

```mermaid
flowchart TD
    P[Phone] -- "radio: encrypted,<br>by the phone and the eNodeB" --> E[eNodeB]
    E -- "backhaul: plain,<br>unless the carrier adds IPsec" --> C["Core<br>MME, SGW, PGW"]
    C -- "plain, unless the app encrypts it" --> I((internet))
    P -. "NAS signaling: encrypted<br>from the phone to the MME" .-> C
```

| Hop | Encrypted? | By what |
|---|---|---|
| **Radio**, phone to base station | ✅ | The radio's own encryption, with keys from the SIM check: AES, SNOW 3G or ZUC ([TS 33.401](https://www.3gpp.org/DynaReport/33401.htm), [TS 33.501](https://www.3gpp.org/DynaReport/33501.htm)). It ends **at the base station**, which sees everything in the clear. A network can choose no encryption (EEA0), and some do. |
| **NAS**, the phone's messages to the MME or AMF | ✅ | Encrypted end to end between the phone and the MME, so the base station can't read or change them |
| **Backhaul**, base station to core (S1, N2, N3) | ❌ By default | Plain SCTP and GTP-U. Where the backhaul isn't trusted, the standards have the carrier add IPsec, through a **security gateway** at the edge of the core ([TS 33.210](https://www.3gpp.org/DynaReport/33210.htm)). Small cells in homes and offices must use it ([TS 33.320](https://www.3gpp.org/DynaReport/33320.htm)). |
| **Inside the core** (S11, S5, Gx, S6a) | ❌ Usually | Plain GTP and Diameter, inside the carrier's own trusted network. IPsec or TLS is possible, not required. |
| **To the internet** | ❌ | Plain, as on any other network: apps encrypt their own traffic, with TLS |

**The IPsec tunnel of a second-hand base station** is exactly this: its old carrier had it send its S1 links through IPsec to the carrier's security gateway. That's why [Part 3](../../lte/1-enb.md#connect-it) has you turn IPsec off: your server is the core, on your own network, with no gateway.

## Roaming

When a phone is on another carrier's network, two carriers serve it at once: the **visited** network, whose cells it uses, and its **home** network, which knows its SIM.

```mermaid
flowchart LR
    subgraph V["Visited network"]
        direction TB
        E[eNodeB] --> MME
        E --> SGW
        VP["P-CSCF, with<br>local breakout"]
    end
    X(("IPX<br>between carriers"))
    subgraph H["Home network"]
        direction TB
        HSS
        PGW
        IMS["IMS: S-CSCF"]
        HP["P-CSCF, when<br>home-routed"] --> IMS
    end
    MME -- "S6a: Diameter" --> X
    SGW -- "S8: GTP" --> X
    VP -- "SIP" --> X
    X --> HSS
    X --> PGW
    X --> IMS
```

- **The SIM check** still comes from home. The visited MME asks the home HSS for challenges over Diameter (S6a). The carriers' networks meet through the **IPX**, a private network that connects carriers.
- **Data is usually home-routed.** The visited SGW sends the phone's data over the IPX to the home network's PGW (S8), so the phone gets an address from home and its home carrier's services. The other way, **local breakout**, uses a gateway in the visited network.
- **VoLTE can go either way.** With local breakout, the **P-CSCF** is in the visited network, and SIP goes from there to the home IMS over the IPX. With home-routed IMS (called S8HR), the `ims` connection is home-routed like data, and the P-CSCF is at home.
- **Between carriers, the links are often plain too.** LTE's Diameter and GTP between carriers were designed for a closed club of carriers, and their weaknesses, such as tracking phones and redirecting their traffic, are well studied. 5G adds a **SEPP** at each carrier's edge ([TS 33.501](https://www.3gpp.org/DynaReport/33501.htm)), which protects the messages between carriers.

## Why VoLTE has IPsec of its own

Put the last two sections together. Between a phone and its P-CSCF, SIP can cross:

- the radio, encrypted only as far as the base station;
- a backhaul that may be plain;
- the visited carrier's core;
- with home-routed IMS, the IPX between carriers.

The IMS can't rely on any of those. It doesn't even know which access the phone uses: LTE, Wi-Fi, or 5G. So it protects SIP itself, end to end between the phone and the P-CSCF ([TS 33.203](https://www.3gpp.org/DynaReport/33203.htm)):

```mermaid
sequenceDiagram
    participant P as Phone
    participant C as P-CSCF
    participant S as S-CSCF
    P->>C: REGISTER
    C->>S: REGISTER
    S-->>C: 401: RAND, AUTN, and the keys CK, IK
    Note over C: Keeps CK and IK
    C-->>P: 401: RAND, AUTN
    Note over P: The SIM gives RES, CK, IK
    Note over P,C: Both sides set up IPsec with CK and IK
    P->>C: REGISTER again, now through IPsec
```

- **The keys come from the SIM check for the IMS**, IMS-AKA: the same Milenage calculation, run again for the IMS. The S-CSCF hands CK and IK to the P-CSCF, which never tells the phone.
- **The IPsec is ESP, in transport mode**: it protects the SIP messages between the phone's and the P-CSCF's addresses, without a tunnel.
- **Integrity is required, encryption isn't.** Many carriers turn only integrity on, and rely on the radio's encryption, or the Wi-Fi Calling tunnel, for privacy.
- **The voice itself isn't in it.** Only SIP is. Voice goes as RTP, protected only by the radio's encryption on LTE, or by the tunnel on Wi-Fi Calling.

That's why a VoLTE phone's SIP is in IPsec, and why Wi-Fi Calling has two layers: the tunnel to the ePDG for everything, and this one inside it for SIP, as [Part 1](../../vowifi/index.md#two-layers-of-ipsec) shows. easyims, as the P-CSCF, sets up this IPsec with every phone.
