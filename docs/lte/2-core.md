# 2. Start the LTE core

**Goal:** the base station connects to your [MME](../wiki/glossary.md#mme), and a phone browses over LTE.

## If you started without Open5GS

LTE needs Open5GS. Add it now; your SIMs and eSIMs stay as they are.

1. Set up the core network: follow [Add Open5GS](../vowifi/open5gs.md) in Part 1, to the end of that page.
2. Copy each SIM into Open5GS, with the same keys. Use your own numbers in the `for` line:

    ```sh
    for n in 1001 1002; do
      easyims -c /etc/easyims/easyims.toml sim show $n --json | o5gs-sub add -
    done
    o5gs-sub list
    ```

3. Restart easyims: `systemctl restart easyims`. It now gets its SIM checks from Open5GS's [HSS](../wiki/glossary.md#hss), and keeps its numbers. Check that `journalctl -u easyims -n 20` shows `diameter: connected to` the HSS, the SMF and the PCRF. Then turn airplane mode on and off on each phone.

## Start the MME and the SGW

The **MME** takes base stations on your server's address, [SCTP](../wiki/glossary.md#sctp) port 36412. Its [PLMN](../wiki/glossary.md#plmn) and [TAC](../wiki/glossary.md#tac) must match the base station's, as set in [chapter 1](1-enb.md#point-it-at-your-network):

```sh
. /etc/carrier-lab.env
cat > /opt/open5gs/etc/open5gs/mme.yaml <<EOF
logger:
  file:
    path: /opt/open5gs/var/log/open5gs/mme.log

mme:
  freeDiameter: /opt/open5gs/etc/freeDiameter/mme.conf
  s1ap:
    server:
      - address: $SERVER_IP       # base stations connect here (SCTP 36412)
  gtpc:
    server:
      - address: 127.0.0.2
    client:
      sgwc:
        - address: 127.0.0.3
      smf:
        - address: 127.0.0.4
  gummei:
    - plmn_id:
        mcc: 001
        mnc: 01
      mme_gid: 2
      mme_code: 1
  tai:
    - plmn_id:
        mcc: 001
        mnc: 01
      tac: 1                       # the same Tracking Area Code as the base station
  security:
    integrity_order : [ EIA2, EIA1, EIA0 ]
    ciphering_order : [ EEA2, EEA1, EEA0 ]   # encryption: AES first; EEA0 is none
  network_name:
    full: Carrier Lab
    short: Carrier Lab
  mme_name: carrier-lab-mme
  time:
    t3412:
      value: 300   # phones check in every 5 minutes, so the MME notices when one is gone
EOF
```

The **[SGW-C](../wiki/glossary.md#sgw-c)** and **[SGW-U](../wiki/glossary.md#sgw-u)** carry the phones' data between the base station, on UDP port 2152, and the [UPF](../wiki/glossary.md#upf):

```sh
. /etc/carrier-lab.env
cat > /opt/open5gs/etc/open5gs/sgwc.yaml <<'EOF'
logger:
  file:
    path: /opt/open5gs/var/log/open5gs/sgwc.log

sgwc:
  gtpc:
    server:
      - address: 127.0.0.3
  pfcp:
    server:
      - address: 127.0.0.3
    client:
      sgwu:
        - address: 127.0.0.6
EOF
cat > /opt/open5gs/etc/open5gs/sgwu.yaml <<EOF
logger:
  file:
    path: /opt/open5gs/var/log/open5gs/sgwu.log

sgwu:
  pfcp:
    server:
      - address: 127.0.0.6
  gtpu:
    server:
      - address: $SERVER_IP       # base stations send the phones' data here (UDP 2152)
EOF
```

Start them:

```sh
systemctl enable --now open5gs@sgwc open5gs@sgwu open5gs@mme
systemctl is-active open5gs@{sgwc,sgwu,mme}
```

If the server has a firewall, allow **SCTP port 36412** and **UDP port 2152** from the base station.

Within a minute, the base station connects:

```sh
grep -E 'eNB-S1 accepted|Number of eNBs' /opt/open5gs/var/log/open5gs/mme.log | tail -3
```

```
[mme] INFO: eNB-S1 accepted[192.168.1.20]:3223 in s1_path module
[mme] INFO: [Added] Number of eNBs is now 1
```

Now the cell is on the air.

## Attach a phone

1. On the phone, make sure **LTE** is allowed for the lab line, and **data** is on for it. On a dual-SIM phone, you may have to make it the data line for this test.
2. Turn airplane mode on and off.
3. If the phone doesn't find the network on its own, choose it by hand: on iPhone, Settings → Cellular → *lab line* → Network Selection; on Android, the SIM's *Mobile network* settings → *Network operators*. It shows as `001 01` or your network name.

```mermaid
sequenceDiagram
    participant P as Phone
    participant M as MME
    participant H as HSS
    participant G as SGW, SMF, UPF
    P->>M: Attach request, with the IMSI
    M->>H: A challenge for this SIM
    H-->>M: RAND, AUTN, expected RES, keys
    M->>P: RAND, AUTN
    P-->>M: RES
    Note over P,M: The SIM is real: encryption on
    M->>G: A connection on the internet APN
    G-->>M: The phone's addresses
    M-->>P: Attach accept
```

Watch the MME:

```sh
tail -f /opt/open5gs/var/log/open5gs/mme.log | grep -E 'Attach|IMSI'
```

```
[emm] INFO: [001010123456789] Attach complete
```

The phone shows your network's name, `Carrier Lab`, from `network_name` in `mme.yaml`. Open a web page to check that data works.

!!! note "APN"
    Phones connect to the first [APN](../wiki/glossary.md#apn) of their subscription, `internet`, when they ask for none. If yours asks for another and is refused, set its APN to `internet`: on iPhone in Settings → Cellular → *lab line* → Cellular Data Network, on Android in the SIM's *Access Point Names*.

Nothing happens? See [If it doesn't work](troubleshooting.md).

[Next: call over LTE](3-volte.md){ .md-button .md-button--primary }
