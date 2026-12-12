# If it doesn't work

Connecting happens in stages. Watch `journalctl -u easyims -f`, and find the first one that fails:

| Stage | easyims shows | If it doesn't |
|---|---|---|
| 0. With Open5GS: easyims reaches it | `diameter: connected to` the [HSS](../wiki/glossary.md#hss), the [SMF](../wiki/glossary.md#smf) and the [PCRF](../wiki/glossary.md#pcrf) | [easyims doesn't connect to Open5GS](#easyims-doesnt-connect-to-open5gs) |
| 1. The phone finds the server | Anything about the phone | [Nothing in the log](#nothing-in-the-log) |
| 2. The SIM check passes, and the phone gets an address | `ike: tunnel up for …` | [No tunnel](#no-tunnel) |
| 3. The phone registers | `ims: 1001 registered` | [The phone doesn't register](#the-phone-doesnt-register) |
| 4. Calls connect | | [Calls fail](#calls-fail) |

After each change, turn airplane mode on, then turn Wi-Fi back on: the phone tries Wi-Fi Calling right away. After restarting easyims or Open5GS, do it on every phone.

```mermaid
flowchart TD
    A{"With Open5GS:<br>connected to the HSS,<br>SMF and PCRF?"} -- no --> A1["easyims doesn't<br>connect to Open5GS"]
    A -- "yes, or no Open5GS" --> B{"Anything about<br>the phone in the log?"}
    B -- no --> B1["Nothing in the log"]
    B -- yes --> C{"tunnel up?"}
    C -- no --> C1["No tunnel"]
    C -- yes --> D{"registered?"}
    D -- no --> D1["The phone doesn't register"]
    D -- yes --> E1["Calls fail"]
```

## easyims doesn't connect to Open5GS

Only with Open5GS.


| easyims shows | Cause |
|---|---|
| `refused us`, or no `connected to` line for a program | That program doesn't know easyims. Check that its `.conf` in `/opt/open5gs/etc/freeDiameter` ends with the `easyims.localdomain` line from [Add Open5GS](open5gs.md#configure-it), then restart it, for example `systemctl restart open5gs@hss`. |
| No line at all for a program | The program isn't running: `systemctl status open5gs@smf`, and its log in `/opt/open5gs/var/log/open5gs/` |

## Nothing in the log

First, find out whether the phone reaches the server at all:

```sh
apt install tcpdump
tcpdump -ni any 'udp port 500 or udp port 4500'
```

**If no packets appear**, the problem is on the phone or the network:

- Repeat the [`dig` check](2-dns.md#check-it).
- Make sure your DNS server is the phone's only one, and that VPNs and Private DNS are off.
- Make sure Wi-Fi Calling is on for the **lab** line. If the phone has no such setting, it may not support Wi-Fi Calling for unknown carriers.
- Make sure the Wi-Fi isn't a guest network that blocks access to other devices.
- For a cloud server, check that its firewall allows UDP 500 and 4500.
- iPhones wait several minutes before trying again after a failure. Turn airplane mode on, then Wi-Fi back on, to make them try now.

**If packets appear** but easyims logs nothing, check `listen` in `/etc/easyims/easyims.toml`. It must be the address shown by `ip -4 addr`, not the public one. Also check that no firewall on the server itself, such as `ufw` or `nftables`, blocks UDP ports 500 and 4500: `tcpdump` sees packets before the firewall does.

## No tunnel

| easyims shows | Cause |
|---|---|
| `unknown IMSI: is this SIM in easyims sim list?` | easyims has no record of this eSIM. Check `data_dir` in `/etc/easyims/easyims.toml`. If the record is lost, make a new SIM and a new eSIM for it, as in [chapter 1](1-esim.md#make-the-sims): adding the number again makes new keys, which the old eSIM doesn't have. |
| `the HSS refused …: unknown IMSI` | With Open5GS: the SIM isn't in Open5GS. Copy it with `o5gs-sub add`, as in [chapter 1](1-esim.md#make-the-sims). |
| `Ki or OPc doesn't match` | The eSIM's keys differ from the server's. Check that [OPc](../wiki/glossary.md#opc) wasn't entered as OP. |
| `offers nothing we support` | The phone's encryption isn't supported. Report the line to easyims. |
| `the SMF refused … (cause 100)` | With Open5GS: the SMF isn't connected to easyims or to the PCRF. Restart `open5gs@pcrf`, then `open5gs@smf`. |

## The phone doesn't register

| easyims shows | Cause |
|---|---|
| `tunnel up`, then nothing | Add `log_sip = true` near the top of `/etc/easyims/easyims.toml`, above any `[section]` line, restart easyims, and look for the last [SIP](../wiki/glossary.md#sip) message |
| `unknown subscriber "…"`, with an IMSI that isn't your SIM's | The eSIM came from a test profile whose [ISIM](../wiki/glossary.md#isim) kept its own identity. Make the profile without an ISIM ([why](../wiki/sim/card.md#do-you-need-an-isim)), or with an ISIM set from your IMSI, as freersp does in [Part 4](../esim/2-profile.md). |

## Calls fail

| Problem | Check |
|---|---|
| The call ends at once | Did you dial from the lab line? Is the other phone registered? |
| It worked before, but not after a server restart | On both phones, turn airplane mode on, then Wi-Fi back on |
| It connects, but there's no sound | The phones may share no codec: easyims doesn't convert |

To see inside the tunnels with Wireshark, add a `[capture]` section to `easyims.toml`: see easyims's [Wireshark guide](https://github.com/cyyself/easyims/blob/master/docs/wireshark.md). The files hold calls and texts, so keep them private.

## Asking for help

Include the stage that fails, your phone's model, and easyims's log from that stage. **Remove [Ki](../wiki/glossary.md#ki), OPc and your public IP address first.**
