# Handover with VoLTE

A phone on Wi-Fi Calling and a phone on LTE reach the same gateway, as [How VoWiFi works](index.md#how-vowifi-works) shows, so a phone can move between them. Carriers call it **handover** between VoLTE and VoWiFi: the call goes on, with the same number, the same registration and the same address.

## Two roads to one anchor

A phone on LTE and a phone on Wi-Fi Calling reach the core by different roads, which meet at the gateway that holds the phone's address: LTE's **[PGW](../glossary.md#pgw)**, which in Open5GS is the **[SMF](../glossary.md#smf)** for control and the **[UPF](../glossary.md#upf)** for data:

```mermaid
flowchart TD
    P[Phone]
    P -- "Wi-Fi" --> AP[Wi-Fi AP]
    AP -- "the phone's IPsec tunnel, across the internet" --> EP[ePDG]
    P -- "LTE radio" --> ENB[eNodeB]
    ENB -- "S1-MME" --> MME
    ENB -- "S1-U" --> SGW
    MME --- SGW
    EP -- "S2b: data" --> UPF
    SGW -- "S5: data" --> UPF
    EP -. "S2b: control" .- SMF
    SGW -. "S5: control" .- SMF
    SMF -. "controls" .- UPF
    SMF --- PCRF
    UPF -- "ims network" --> IMS[P-CSCF]
    PCRF --- IMS
```

The IMS only sees the phone's address. If the address stays the same, the IMS doesn't need to know that the phone moved, and the call goes on. Keeping it is called **IP address preservation** (3GPP [TS 23.402](https://www.3gpp.org/DynaReport/23402.htm)).

## What the phone says

A phone that moves its `ims` connection says it's a **handover**, not a new connection:

| Moving to | How the phone says it | What the core receives |
|---|---|---|
| LTE | Asks for the `ims` APN with request type *handover* | The MME's Create Session Request carries the **[Handover Indication](../glossary.md#handover-indication)** (HI) |
| Wi-Fi | Asks the ePDG, in IKEv2, for the address it already has | The ePDG's Create Session Request on S2b carries the **Handover Indication** |

The SMF then finds the phone's session for `ims` on the other access, and gives the new session **the same address**.

## Wi-Fi to LTE

```mermaid
sequenceDiagram
    participant P as Phone
    participant M as MME, SGW
    participant S as SMF, PCRF
    participant E as ePDG
    Note over P,E: In a call over Wi-Fi Calling
    P->>M: Connect ims: handover
    M->>S: Create Session + HI
    Note over S: Same address as on Wi-Fi.<br>New Gx session for it
    M->>S: Modify Bearer + HI
    S->>E: Delete Bearer: Wi-Fi session goes
    Note over S: The address now belongs to<br>the LTE session. The call's rules move to it
    S->>M: Create Bearer: QCI 1
    Note over P,E: The call goes on over LTE
```

1. **The phone connects `ims` on LTE**, attaching first if it had left LTE, and marks the request as a handover. The SMF gives the LTE session the Wi-Fi session's address. For a moment, both sessions use it.
2. **The Modify Bearer Request** completes the move: the SMF removes the Wi-Fi session. The phone may already have closed its tunnel, and that must not be an error.
3. **The address passes to the LTE session**, so it stays allocated.
4. **The call's capacity follows:** the [PCRF](../glossary.md#pcrf) moves the call from the old [Gx](../glossary.md#gx) session to the new one, and asks for a QCI 1 bearer on LTE.

## LTE to Wi-Fi

```mermaid
sequenceDiagram
    participant P as Phone
    participant E as ePDG
    participant S as SMF, PCRF
    participant M as MME, SGW, eNodeB
    Note over P,M: In a call over LTE, on a QCI 1 bearer
    P->>E: IKEv2: keep my address
    E->>S: Create Session + HI
    Note over S: Same address as on LTE.<br>New Gx session for it
    S->>M: Delete Bearer: ims leaves LTE
    Note over M: E-RAB Release: every<br>bearer of ims, the call's too
    Note over P,M: The call goes on over Wi-Fi
```

1. **The phone opens its Wi-Fi Calling tunnel** and asks for the address it has. The ePDG asks the SMF for a handover, and gets that address.
2. **The SMF removes `ims` from LTE.** The MME must tell the eNodeB to release **every** bearer of the connection, the call's QCI 1 bearer included. Otherwise the eNodeB keeps a stale bearer, and refuses a new one when the phone comes back.
3. **If the phone has already left LTE coverage,** it can't be paged to confirm. The MME then removes the bearers itself ([TS 23.401](https://www.3gpp.org/DynaReport/23401.htm) allows it), so that LTE agrees with the rest of the core when the phone returns.

!!! note "The phone keeps another LTE connection"
    A phone can only move `ims` to Wi-Fi if it keeps another connection on LTE, such as `internet`. Otherwise it would have nothing left on LTE. The standards would then have the MME detach the phone from LTE; Open5GS's MME refuses instead, with GTP cause 126.

## What Open5GS needed

Open5GS's `main` code had pieces of this, but not enough for a call to survive. The changes, proposed as [pull request 5315](https://github.com/open5gs/open5gs/pull/5315):

| Part | Change | Without it |
|---|---|---|
| SMF, UPF | Keep the phone's address when a connection moves; it goes back to the pool only when the last session using it ends | A new address: the phone registers again, and the call drops |
| SMF | Removing a session that's already going isn't an error | The handover can fail |
| PCRF | When the old session ends, keep the address's link to the new Gx session | The call's QoS requests find no session |
| PCRF | Move the call's QoS ([Rx](../glossary.md#rx)) to the new Gx session | The call loses its voice bearer |
| MME | Release all of a connection's bearers on the eNodeB | The call can't come back to LTE |
| MME | Remove bearers itself when the phone can't confirm | The phone loses every LTE connection when it comes back |

## What the phone decides

The network never moves a phone: the phone chooses, from its signal levels and its settings. An iPhone with Wi-Fi Calling on usually stays on LTE while its signal is good, and moves to Wi-Fi as it gets weak; it moves back when LTE is strong again.
