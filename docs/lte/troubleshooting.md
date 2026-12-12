# If it doesn't work

Find the first stage that fails:

| Stage | Check on the server | If it fails |
|---|---|---|
| 1. The base station connects | `mme.log` shows `eNB-S1 accepted` | [The base station doesn't connect](#the-base-station-doesnt-connect) |
| 2. The phone attaches | `mme.log` shows `Attach complete` | [The phone doesn't attach](#the-phone-doesnt-attach) |
| 3. Data works | A web page opens on the phone | [No data](#no-data) |
| 4. The phone registers over LTE | easyims shows `registered`, with no `tunnel up` | [No VoLTE](#no-volte) |
| 5. Calls move | `smf.log` shows `Handover` | [Calls drop when moving](#calls-drop-when-moving) |

Open5GS's logs are in `/opt/open5gs/var/log/open5gs/`.

```mermaid
flowchart TD
    A{"eNB-S1 accepted<br>in mme.log?"} -- no --> A1["The base station<br>doesn't connect"]
    A -- yes --> B{"Attach complete?"}
    B -- no --> B1["The phone doesn't attach"]
    B -- yes --> C{"A web page opens?"}
    C -- no --> C1["No data"]
    C -- yes --> D{"registered,<br>with no tunnel up?"}
    D -- no --> D1["No VoLTE"]
    D -- yes --> E{"Handover<br>in smf.log?"}
    E -- no --> E1["Calls drop when moving"]
    E -- yes --> OK["It all works"]
```

## The base station doesn't connect

```sh
apt install tcpdump
tcpdump -ni any sctp
```

| You see | Cause |
|---|---|
| No packets | The base station isn't using your server: check its [MME](../wiki/glossary.md#mme) IP, and that it can reach the server. A unit with its old carrier's [IPsec](../wiki/glossary.md#ipsec) tunnel still on sends everything into the tunnel. |
| Packets, but no `eNB-S1 accepted` | Check `systemctl status open5gs@mme`. If the MME can't open its [SCTP](../wiki/glossary.md#sctp) port, load SCTP: `modprobe sctp`, and add `sctp` to `/etc/modules-load.d/sctp.conf`. On Ubuntu, if the module isn't found, first run `apt install linux-modules-extra-$(uname -r)`. |
| `S1-Setup failure: no advertised PLMN is served`, or `… no advertised TAI matches mme.tai` | The base station's [PLMN](../wiki/glossary.md#plmn) or [TAC](../wiki/glossary.md#tac) differs from `mme.yaml`. |

## The phone doesn't attach

| You see | Cause |
|---|---|
| Nothing in `mme.log` | The phone doesn't see the cell, or doesn't try. Check that it supports band 40 and that LTE is on for the lab line, then choose the network by hand. |
| `Cannot find IMSI in DB` in `hss.log` | The SIM isn't in Open5GS: `o5gs-sub add`, as in [Part 1](../vowifi/1-esim.md#make-the-sims). |
| The attach repeats, with an authentication failure | The keys don't match the eSIM, as in [Part 1](../vowifi/troubleshooting.md#no-tunnel). |

## No data

| Check | |
|---|---|
| The phone has an address | `smf.log` shows a line with `IPv4[10.45.…]` for its [IMSI](../wiki/glossary.md#imsi) |
| The server forwards it | `systemctl status lab-net`, and `nft list table inet carrier_lab` shows the two `masquerade` rules |
| The phone's packets reach the server | `tcpdump -ni ogstun` while the phone opens a page |
| [GTP-U](../wiki/glossary.md#gtp-u) isn't blocked | `tcpdump -ni any udp port 2152` shows packets both ways |

## No VoLTE

| You see | Cause |
|---|---|
| No `ims` connection in `smf.log` | VoLTE is off on the phone, or the phone hides it for unknown carriers. See [Turn on VoLTE](3-volte.md#turn-on-volte). |
| After moving from Wi-Fi Calling to LTE, the phone loses [IMS](../wiki/glossary.md#ims) | Check `mtu: 1450` in `smf.yaml`, restart `open5gs@smf`, and reconnect the phone. See [why](3-volte.md#why-mtu-1450). |
| `the PCRF refused QoS` | The SIM has no rule for that [QCI](../wiki/glossary.md#qci): add it again with `o5gs-sub add`, and reconnect the phone. |
| `ims: 1001 isn't allowed VoLTE` | Turn it on: `easyims -c /etc/easyims/easyims.toml sim set 1001 volte=on` |

## Calls drop when moving

| You see | Cause |
|---|---|
| No `Handover` line in `smf.log` | Open5GS doesn't have the changes from [chapter 4](4-handover.md), or the phone didn't say it was a handover |
| `the SMF refused … (cause 126)` in easyims's log | The phone had no other connection on LTE. Check that its `internet` connection is up. |
| The call moves to LTE, but there's no sound | The call's bearer didn't follow. Check the [PCRF](../wiki/glossary.md#pcrf)'s log, and make sure you restarted Open5GS after installing the patched build. Then reconnect both phones. |
