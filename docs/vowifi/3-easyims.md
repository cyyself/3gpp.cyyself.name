# 3. Run easyims

**Goal:** your phone opens an [IPsec](../wiki/glossary.md#ipsec) tunnel to your server and registers for calls.

## How easyims fits in

=== "Without Open5GS"

    ```mermaid
    flowchart LR
        P[Phone] -- "IKEv2 / IPsec<br>UDP 500, 4500" --> E
        subgraph easyims
            E[ePDG] --> I["IMS<br>P-, I- and S-CSCF"]
            E --> D[(SIMs)]
            I --> D
        end
    ```

    easyims checks each SIM with the keys it keeps, gives the phone an address inside the tunnel from its own private network, `fd00:ea51:1e55::/48`, and answers as the [IMS](../wiki/glossary.md#ims) at `fd00:ea51:1e55::1`. All of it runs in the program, without changing the server's network settings.

=== "With Open5GS"

    ```mermaid
    flowchart TD
        P[Phone] -- "IKEv2 / IPsec<br>UDP 500, 4500" --> E
        subgraph easyims
            E[ePDG]
            I["IMS<br>P-, I- and S-CSCF"]
        end
        E -- "SWx: SIM check" --> H[HSS]
        E -- "S2b: an address" --> S[SMF]
        E -- "S2b: the phone's packets" --> U[UPF]
        U -- "ims network" --> I
        I -- "Rx: calls" --> PC[PCRF]
        S -- "PFCP" --> U
        S -- "Gx" --- PC
    ```

    - **[SWx](../wiki/glossary.md#swx):** for each phone, easyims asks the [HSS](../wiki/glossary.md#hss) for a challenge for the SIM, and the session keys that go with it, instead of using its own SIM file. Ki and OPc are never sent.
    - **[S2b](../wiki/glossary.md#s2b):** easyims asks the [SMF](../wiki/glossary.md#smf) for the phone's address on the `ims` network, as a carrier's [ePDG](../wiki/glossary.md#epdg) would. This is what lets a phone keep its address when it moves to LTE in Part 3.
    - **Rx:** for each call, easyims tells the [PCRF](../wiki/glossary.md#pcrf) what the call needs. Over Wi-Fi there's nothing to reserve; on LTE the call gets its own bearer.

    SWx and Rx are **[Diameter](../wiki/glossary.md#diameter)** connections from `127.0.0.30`, which you allowed in [Add Open5GS](open5gs.md#configure-it). Before giving out an address, the SMF also checks with easyims over Diameter (S6b). S2b itself is **[GTP](../wiki/glossary.md#gtp)**, the protocol LTE's gateways use: GTP-C to the SMF to set up the session, and GTP-U through the UPF for the phone's packets.

## Start it

```sh
systemctl enable --now easyims
journalctl -u easyims -f
```

`journalctl -f` keeps showing new lines as they come. Leave it open to watch the phones connect, and press Ctrl+C to get your prompt back.

It should print:

```
Listening on [192.168.1.10], UDP ports [500, 4500].
Phones look for this server as epdg.epc.mnc001.mcc001.pub.3gppnetwork.org
```

With Open5GS, also:

```
diameter: connected to the HSS
diameter: connected to the SMF
diameter: connected to the PCRF
```

If a `connected to` line is missing, see [If it doesn't work](troubleshooting.md#easyims-doesnt-connect-to-open5gs).

If the server has a firewall, or it's in a cloud with one, allow **UDP ports 500 and 4500**.

## Connect a phone

1. Join the Wi-Fi from chapter 2.
2. Turn on **Wi-Fi Calling** for the lab line:
    - **iPhone:** Settings → Cellular → *your lab line* → Wi-Fi Calling
    - **Xiaomi:** first dial `*#*#869434#*#*` in the phone app. Xiaomi allows Wi-Fi Calling only for SIMs it knows, and this skips that check. The code switches the check off and on: if the message says it's now on, dial it again. Then turn on *Make calls using WLAN* in the lab line's SIM settings.
    - **Other Android phones:** usually in the SIM's settings, under *Wi-Fi calling*
3. Turn airplane mode on, then turn Wi-Fi back on. This makes the phone try right away.

The easyims log shows each step:

```
ike: tunnel up for 001010123456789 (MSISDN: 1001) at 192.168.1.50:4500
ims: 1001 registered
```

1. **`tunnel up`:** the SIM check passed, the phone has its address, and the outer IPsec layer is up.
2. **`registered`:** the phone registered with the IMS, through the inner IPsec layer.

The phone now shows **Wi-Fi** or **Wi-Fi Calling** next to your carrier's name. On an iPhone, the line's name ends in "WiFi".

Nothing in the log? See [If it doesn't work](troubleshooting.md).

[Next: call and text](4-call.md){ .md-button .md-button--primary }
