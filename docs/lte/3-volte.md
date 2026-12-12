# 3. Call over LTE

**Goal:** a phone on LTE registers with easyims, and calls a phone on Wi-Fi.

Nothing changes on the server: easyims already answers phones on LTE at the `p-cscf` address in `smf.yaml`, and `o5gs-sub` gave the SIMs their call rules.

## Turn on VoLTE

- **iPhone:** Settings → Cellular → *lab line* → Voice & Data → **LTE**, with **VoLTE** on.
- **Xiaomi:** dial `*#*#86583#*#*` in the phone app: Xiaomi allows VoLTE only for SIMs it knows, and this skips that check. The code switches the check off and on: if the message says it's now on, dial it again. Then turn on **VoLTE** in the lab line's SIM settings.
- **Other Android phones:** usually *VoLTE* or *4G calling* in the SIM's settings. Some hide it for carriers they don't know.

Turn off Wi-Fi, so the phone uses LTE, and turn airplane mode on and off. easyims logs the registration, with no `tunnel up` before it:

```
ims: 1001 registered
```

A phone on LTE reaches easyims through the base station and Open5GS, on its `ims` connection:

```mermaid
flowchart TD
    P["Phone on LTE"] -. radio .- E[eNodeB]
    E -- "GTP-U" --> SG[SGW-U]
    SG --> U[UPF]
    U -- "ims APN, ogstun2" --> I["easyims P-CSCF<br>fd00:ea51:1e55::1"]
```

## Make a call

Call between a phone on LTE and a phone on Wi-Fi Calling, in both directions. When the call starts, easyims asks the [PCRF](../wiki/glossary.md#pcrf) for the call's bearer:

```
ims: 1001 calls 1002
open5gs: the PCRF set up QoS: …
ims: call answered
```

The `PCRF set up QoS` line is for the phone on LTE: the PCRF told the [SMF](../wiki/glossary.md#smf) to add a bearer with [QCI](../wiki/glossary.md#qci) 1 for the call's sound, and the [eNodeB](../wiki/glossary.md#enb) set it up. For the phone on Wi-Fi, there's nothing to reserve.

## Why `mtu: 1450`

It matters when an iPhone moves a call from Wi-Fi Calling to LTE. An IKEv2 tunnel can't tell the phone its MTU, and iPhones ignore the [ICMPv6](https://www.rfc-editor.org/rfc/rfc4443) *Packet Too Big* messages and Router Advertisements that would lower it. So the iPhone keeps sizing its SIP-over-UDP packets for the Wi-Fi Calling tunnel, and after the move, an LTE [MTU](../wiki/glossary.md#mtu) of 1400 drops them: the phone loses its [IMS](../wiki/glossary.md#ims) registration. `mtu: 1450` lets them through. The details are in easyims's [Open5GS guide](https://github.com/cyyself/easyims/blob/master/docs/open5gs.md#if-it-doesnt-work).

[Next: move between LTE and Wi-Fi](4-handover.md){ .md-button .md-button--primary }
