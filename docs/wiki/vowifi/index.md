# VoWiFi

This page explains what Wi-Fi Calling is, and how it reaches the carrier's network. The next pages show how a phone moves a call between LTE and Wi-Fi, in [Handover with VoLTE](handover.md), and what researchers have found wrong with its security, in [Security](security.md). [Part 1](../../vowifi/index.md) sets up Wi-Fi Calling, and [Part 3](../../lte/4-handover.md) adds handover; an [interactive version](https://claude.ai/artifact/TD1xGQFWHhnYzyQqM15J7P) of this page steps through it message by message.

## What VoWiFi is

**VoWiFi**, or *Wi-Fi Calling*, is the carrier's own phone service, over any Wi-Fi. The phone uses its normal dialer, its number and its SIM, and calls and texts reach it as on the cellular network. Nothing tells the other side that it's on Wi-Fi.

It isn't an internet calling app. An app has its own accounts and talks to its own servers. Wi-Fi Calling logs in with the SIM, and puts the phone on the carrier's network as if Wi-Fi were one more kind of base station.

**VoWiFi and VoLTE are the same calls.** Both go through the carrier's **[IMS](../glossary.md#ims)**, with [SIP](../glossary.md#sip) to set up the call and RTP (Real-time Transport Protocol) for the voice. They differ only in how the phone reaches the IMS:

| | VoLTE | VoWiFi |
|---|---|---|
| The phone reaches the core through | The carrier's base station ([eNodeB](../glossary.md#enb)) | Any Wi-Fi, then the internet |
| Protected by | LTE's radio encryption | An [IPsec](../glossary.md#ipsec) tunnel to the **[ePDG](../glossary.md#epdg)** |
| Entry to the core | The [SGW](../glossary.md#sgw), over [S1-U](../glossary.md#s1-u) and S5 | The ePDG, over **[S2b](../glossary.md#s2b)** |
| SIM check | LTE's AKA (EPS-AKA), by the [MME](../glossary.md#mme) | [EAP-AKA](../glossary.md#eap-aka), by the ePDG with an AAA server (easyims is both) |
| The phone's address on the `ims` [APN](../glossary.md#apn) comes from | The [SMF](../glossary.md#smf) (the [PGW](../glossary.md#pgw)) | The SMF (the PGW), the same one |
| A call's capacity | Reserved: a [QCI](../glossary.md#qci) 1 bearer | Best effort: the carrier can't reserve capacity across someone else's Wi-Fi and the internet |
| Registering for calls | AKA inside SIP (IMS-AKA) | The same |

## How VoWiFi works

```mermaid
sequenceDiagram
    participant P as Phone
    participant E as ePDG
    participant C as Core: HSS, SMF
    participant I as IMS
    P->>E: IKEv2: a tunnel for "ims"
    E->>C: A challenge for this SIM, please
    C-->>E: RAND, AUTN, and the expected answer
    E->>P: EAP-AKA: prove you have the SIM
    P-->>E: The SIM's answer
    E->>C: S2b: an address on ims
    C-->>E: This address
    E-->>P: Tunnel up: address, P-CSCF
    P->>I: REGISTER, through the tunnel
    Note over P,I: Calls and texts go through the tunnel
```

1. **Find the ePDG.** The phone builds a name from its SIM's network code and looks it up in DNS. Carriers publish it; in a lab, [you answer it yourself](../../vowifi/2-dns.md).
2. **Open the tunnel.** The phone and the ePDG use **[IKEv2](../glossary.md#ikev2)**, and the phone proves who it is with the SIM, using **EAP-AKA**. The ePDG gets the challenge from the [HSS](../glossary.md#hss), through an AAA server in a large network.
3. **Get an address.** The ePDG asks the core's gateway for an address on the `ims` [APN](../glossary.md#apn), over **S2b**. To the gateway, the ePDG looks like another way in, like the SGW: the same SMF, the same address pool.
4. **Register and call.** Through the tunnel, the phone registers with the IMS, with its own second layer of IPsec, as on LTE. Call setup, voice and texts all go through the tunnel.

[Part 1](../../vowifi/index.md) builds this with easyims, which is both the ePDG and the IMS.
