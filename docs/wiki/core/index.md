# Core network from 4G to 5G

A core network is a team of programs, each with one job and a name made of initials. This page compares LTE's and 5G's at a glance. [LTE core (EPC)](epc.md) and [5G core (5GC)](5gc.md) give every function's full name and job.

## LTE and 5G side by side

If you know one, you mostly know the other. The same jobs are split up differently:

| Job | LTE | 5G (NR) |
|---|---|---|
| Base station | [eNodeB](../glossary.md#enb) | [gNodeB](../glossary.md#gnb) |
| Logging phones in and tracking them | [MME](../glossary.md#mme) | AMF |
| Managing data connections | MME, [SGW-C](../glossary.md#sgw-c), PGW-C | [SMF](../glossary.md#smf) |
| Carrying data | [SGW-U](../glossary.md#sgw-u), PGW-U | [UPF](../glossary.md#upf) |
| Checking SIMs | [HSS](../glossary.md#hss), MME | AUSF, UDM, AMF |
| Storing subscribers | HSS | UDM, UDR |
| Deciding priority and limits | [PCRF](../glossary.md#pcrf) | PCF |
| Letting phones in over Wi-Fi | [ePDG](../glossary.md#epdg) | N3IWF |
| How the parts talk | [SCTP](../glossary.md#sctp) to the base station; [Diameter](../glossary.md#diameter), GTP-C and [PFCP](../glossary.md#pfcp) for control; [GTP-U](../glossary.md#gtp-u) for data | SCTP to the base station; HTTP/2 between control functions; PFCP to steer data; GTP-U to carry it |

LTE's core is called the **EPC** (Evolved Packet Core), and 5G's is the **5GC** (5G Core).

!!! info "Not all 5G uses the 5G core"
    **Non-standalone** 5G adds 5G antennas to an LTE core. Only **standalone** 5G uses the 5GC.

```mermaid
flowchart LR
    subgraph LTE
        direction TB
        MME
        HSS
        SC["SGW-C, PGW-C"]
        SU["SGW-U, PGW-U"]
        PCRF
    end
    subgraph G5["5G"]
        direction TB
        AMF
        UDM["AUSF, UDM, UDR"]
        SMF
        UPF
        PCF
    end
    MME -. "logging in, tracking" .- AMF
    HSS -. "subscribers, SIM check" .- UDM
    SC -. "sessions" .- SMF
    SU -. "data" .- UPF
    PCRF -. "policy" .- PCF
```

## What changed from 4G to 5G

The jobs stayed; how the programs are cut and how they talk changed:

| | LTE core (EPC) | 5G core (5GC) |
|---|---|---|
| **How functions talk** | A fixed protocol per pair: Diameter (S6a, Gx, Rx), [GTP-C](../glossary.md#gtp-c) (S11, S5) | **Service-based**: each function offers services over HTTP/2 and JSON, and finds the others through the **NRF** |
| **Logging in and sessions** | The MME does both | Split: the **AMF** does access and mobility, the **SMF** does sessions |
| **Control and data** | Mixed in the [SGW](../glossary.md#sgw) and [PGW](../glossary.md#pgw) at first; split later (SGW-C/U, PGW-C/U, "CUPS") | Always split: the SMF controls the **UPF** over [PFCP](../glossary.md#pfcp) (N4) |
| **The SIM check** | The MME checks the answer, with vectors from the HSS | The home network checks it: the **AUSF** checks the answer, with challenges from the **UDM**, and the AMF checks a hash of it; the [IMSI](../glossary.md#imsi) can be hidden as a **[SUCI](../glossary.md#suci)**. See [SIM checks from GSM to 5G](../sim/generations.md#nr-5g). |
| **Data connections** | **PDN connections**, set up when the phone attaches: a phone on LTE always has one | **PDU sessions**, set up when needed: IPv4, IPv6, Ethernet or raw |
| **Quality of service** | **Bearers**, each with a **[QCI](../glossary.md#qci)** | **QoS flows** inside a session, each with a **5QI** (the same numbers for the common classes) |
| **Virtual networks** | One network for everything, or a separate core | **Slices**, chosen per session, with the **NSSF** |
| **Policy** | **PCRF**, over Diameter Gx and Rx | **PCF**, over HTTP/2; the [IMS](../glossary.md#ims) can still use Rx |
| **Untrusted Wi-Fi** | **ePDG** | **N3IWF** |

**Carriers with both combine their functions.** They run such as an SMF that's also the PGW-C, a UPF that's also the PGW-U, and a UDM that's also the HSS, so that a phone keeps its address moving between LTE and 5G. Open5GS works the same way: its SMF and UPF are also LTE's PGW.

## Where calls fit in

The core only carries data. Calls are handled by a separate system, the **IMS**, which works with either core:

| Name | Full name | What it does |
|---|---|---|
| **P-CSCF** | Proxy Call Session Control Function | Talks to phones |
| **[I-CSCF](../glossary.md#i-cscf)** | Interrogating Call Session Control Function | Finds the [S-CSCF](../glossary.md#s-cscf) that serves a subscriber |
| **S-CSCF** | Serving Call Session Control Function | Registers phones and routes calls |

In [Part 1](../../vowifi/3-easyims.md), easyims plays all three.

## What you need for each network

| To build | Run these |
|---|---|
| **Wi-Fi Calling**, as in Part 1 | easyims alone (ePDG and IMS), or easyims with the HSS, SMF, UPF and PCRF |
| **LTE data** | MME, HSS, SGW-C, SGW-U, SMF and UPF (as PGW), PCRF |
| **LTE with calls (VoLTE)**, as in Part 3 | The LTE list, plus the IMS |
| **5G standalone data** | NRF, SCP, AMF, SMF, UPF, AUSF, UDM, UDR, PCF, BSF, NSSF |

These lists are for Open5GS in its usual setup. LTE and 5G also need a base station. Never transmit over the air without a license for your frequency: in a lab without one, keep the radio inside a Faraday cage.
