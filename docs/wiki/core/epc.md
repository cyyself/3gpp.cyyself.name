# LTE core (EPC)

LTE's core network is called the **EPC** (Evolved Packet Core). The [overview](index.md) compares it with 5G's.

```mermaid
flowchart TD
    P[Phone] --- E[eNodeB]
    E -- control --> MME
    MME --- HSS
    MME --- SC[SGW-C]
    SC --- PC[PGW-C]
    PC --- PCRF
    E == data ==> SU[SGW-U]
    SU == data ==> PU[PGW-U]
    PU ==> I((Internet<br>or IMS))
    SC -. controls .- SU
    PC -. controls .- PU
```

## Main functions

| Name | Full name | What it does | In Open5GS |
|---|---|---|---|
| **MME** | Mobility Management Entity | Logs phones in, runs the [SIM check](../sim/index.md), tracks where they are, and wakes them for calls | `open5gs-mmed` |
| **HSS** | Home Subscriber Server | Stores subscribers and their SIM keys, and makes the challenges for the SIM check | `open5gs-hssd` |
| **SGW-C** | Serving Gateway, control plane | Sets up the data path, and keeps it working as a phone moves between base stations | `open5gs-sgwcd` |
| **SGW-U** | Serving Gateway, user plane | Carries data between the base station and the PGW-U | `open5gs-sgwud` |
| **PGW-C** | Packet Data Network Gateway, control plane | Gives each phone its IP address, and manages its connections | `open5gs-smfd` |
| **PGW-U** | Packet Data Network Gateway, user plane | Connects phones' data to the internet or the IMS | `open5gs-upfd` |
| **PCRF** | Policy and Charging Rules Function | Decides which traffic gets priority, such as voice calls | `open5gs-pcrfd` |

**C** is for control, which makes the decisions. **U** is for user plane, which moves the data. Older networks combine the two as plain **SGW** and **PGW**.

Open5GS has no separate PGW program: its 5G **SMF and UPF** also do the PGW's job.

## Supporting functions

| Name | Full name | What it does |
|---|---|---|
| **ePDG** | Evolved Packet Data Gateway | Lets phones in over any Wi-Fi, through an [IPsec](../glossary.md#ipsec) tunnel. easyims is one, in [Part 1](../../vowifi/3-easyims.md). |
| **3GPP AAA** | Authentication, Authorization and Accounting server | Runs the SIM check for phones on Wi-Fi. easyims is one, for Wi-Fi Calling and for [Wi-Fi with your SIM](../../wifi/index.md). |
| **TWAG** | Trusted WLAN Access Gateway | Lets phones in over the carrier's own Wi-Fi, without a tunnel |
| **EIR** | Equipment Identity Register | Blocks stolen phones by their serial number (IMEI) |
| **OCS, OFCS** | Online and Offline Charging System | Count usage for prepaid and monthly bills |
| **DRA** | Diameter Routing Agent | Passes Diameter messages between functions in large networks |
| **MSC/VLR** | Mobile Switching Center, Visitor Location Register | The 2G/3G switch an MME uses for phones without VoLTE |
| **SMSC** | Short Message Service Center | Stores and forwards text messages |
| **E-SMLC, GMLC** | Evolved Serving Mobile Location Center, Gateway Mobile Location Center | Find a phone's position, for example for emergency calls |
| **SCEF** | Service Capability Exposure Function | Lets outside apps use the network, mainly for connected devices |
| **BM-SC, MBMS-GW** | Broadcast Multicast Service Center, MBMS Gateway | Send the same video or alert to many phones at once |
