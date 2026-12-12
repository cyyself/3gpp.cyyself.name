# 1. Set up the base station

**Goal:** a pBS4100A that broadcasts your network, and connects to your [MME](../wiki/glossary.md#mme).

The examples use a server at `192.168.1.10` and a base station at `192.168.1.20`.

```mermaid
flowchart LR
    subgraph cage["Faraday cage"]
        E["pBS4100A<br>192.168.1.20"]
        P1[Phone]
        P2[Phone]
        AP["Wi-Fi access point<br>for chapter 4"]
        SW[Switch]
    end
    E -. radio .- P1
    E -. radio .- P2
    E --> SW
    AP --> SW
    SW -- "one Ethernet cable, through<br>a shielded feedthrough" --> R["Your router<br>192.168.1.1"]
    R --- S["Server<br>192.168.1.10"]
```

## Connect it

1. Put the pBS4100A in your [Faraday cage](index.md#what-you-need), with its **WAN** port cabled through the feedthrough to the same network as the server, and power it on.
2. Find its address in your router's list of DHCP clients. Reserve it, so it doesn't change.
3. Open `https://192.168.1.20` in a browser, and accept the certificate warning.

Second-hand units often need help here. Get the [Baicells Toolkit](https://github.com/cyyself/baicells-toolkit), whose `proxy.py` fixes both common problems. Run it on the computer with your browser, not on the server:

```sh
git clone https://github.com/cyyself/baicells-toolkit
cd baicells-toolkit
```

| Problem | Cause | Fix |
|---|---|---|
| The page loads without its styles or scripts | The web interface sends wrong content types | `python3 proxy.py --target 192.168.1.20`, then open `http://127.0.0.1:8080/` |
| The connection times out | The unit still has its old carrier's [IPsec](../wiki/glossary.md#ipsec) tunnel, and only answers its gateway, your router | Reach it through the router, if it runs SSH, as OpenWrt does: `ssh -f -N -D 1080 root@192.168.1.1`, then `python3 proxy.py --proxy-type socks5 --proxy-host 127.0.0.1 --proxy-port 1080 --target 192.168.1.20` |

## Log in

The user name is `admin`. The password is `admin`, or `eNB@1234` with `1234` replaced by the **last 4 digits of the serial number**, which is on the label and in the unit's DHCP host name.

If the firmware is old, upgrade it to [2.17.5.18](https://archive.org/details/bai-bs-qafa-2.17.5.18) in the web interface. The upgrade resets the password to `eNB@` and the last 4 digits.

## Point it at your network

Change these, and leave the rest:

<!-- REVIEW: add the web interface's menu names for each setting, with screenshots. -->

| Setting | Value | Why |
|---|---|---|
| **[PLMN](../wiki/glossary.md#plmn)** ([MCC](../wiki/glossary.md#mcc), [MNC](../wiki/glossary.md#mnc)) | `001` `01`, and remove every other PLMN | Phones with lab SIMs look for this network code |
| **[TAC](../wiki/glossary.md#tac)** (Tracking Area Code) | `1` | Must match `tac` in `mme.yaml` |
| **MME IP** | `192.168.1.10` (your `SERVER_IP`), and remove the old ones | Where the [eNodeB](../wiki/glossary.md#enb) connects, on [SCTP](../wiki/glossary.md#sctp) port 36412 |
| **IPsec** | Off | The old carrier's tunnel isn't needed on your own network |
| **Band, [EARFCN](../wiki/glossary.md#earfcn)** | 40, `39625` | 2397.5 MHz, at the top of the band. [Multiple cells](#working-out-an-earfcn) shows how to work out others. |
| **Bandwidth** | 5 MHz | Enough for a lab |
| **Transmit power** | The lowest, such as 0 dBm (1 milliwatt) | Enough inside a Faraday cage. Never run it outside one without a license |
| **[PCI](../wiki/glossary.md#pci)** (Physical Cell ID) | `1`, or any of 0 to 503 | Different on each cell, if you have more than one |
| **Cell ID** | `1`, or any number | Different on each cell |

Save, and reboot the unit if it asks. The cell only goes on the air once it's connected to an MME, which you start in the next chapter.

## Multiple cells

With more than one base station, give each one:

- **its own frequency**, a different EARFCN, so the cells don't interfere with each other;
- a different **PCI** and **cell ID**;
- the others as **neighbors**, each with its EARFCN and PCI, so phones know where to look, and can move between the cells.

### Working out an EARFCN

An EARFCN is a channel number: it gives the center frequency of the cell. For LTE, 3GPP [TS 36.101](https://www.3gpp.org/DynaReport/36101.htm) defines it per band as

\[
F = F_{\mathrm{low}} + 0.1 \times (N - N_{\mathrm{offset}}) \quad \text{MHz}
\]

For **band 40** (2300 to 2400 MHz, TDD, so up- and downlink share it), \(F_{\mathrm{low}} = 2300\) and \(N_{\mathrm{offset}} = 38650\), and EARFCNs run from 38650 to 39649. Each step is 0.1 MHz. So:

\[
N = 38650 + 10 \times (F - 2300)
\]

The whole cell must fit in the band: a 5 MHz cell reaches 2.5 MHz either side of its center, so its center goes from 2302.5 to 2397.5 MHz, EARFCN 38675 to 39625. For cells that don't overlap, put their centers at least the bandwidth apart, 5 MHz or 50 steps:

| Cell | Center | EARFCN |
|---|---|---|
| First | 2397.5 MHz | \(38650 + 10 \times 97.5 = 39625\) |
| Second | 2392.5 MHz | \(38650 + 10 \times 92.5 = 39575\) |
| Third | 2387.5 MHz | 39525 |

With a license, use only the frequencies it allows. Inside a Faraday cage, any of these works.

[Next: start the LTE core](2-core.md){ .md-button .md-button--primary }
