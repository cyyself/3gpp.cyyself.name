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

### Calculator

Pick a band, and type the lowest frequency of your cell and its bandwidth. It works out the center and the EARFCN, from the band table in TS 36.101. For FDD bands, the frequency is the downlink's, and the uplink's follows at the band's usual spacing.

<div class="wifi-profile earfcn-calc">
  <label>Band
    <select id="ec-band"></select>
  </label>
  <label>Lowest frequency of the cell, in MHz
    <input id="ec-start" type="number" step="0.1" value="2395">
  </label>
  <label>Bandwidth
    <select id="ec-bw">
      <option value="14">1.4 MHz</option><option value="30">3 MHz</option>
      <option value="50" selected>5 MHz</option><option value="100">10 MHz</option>
      <option value="150">15 MHz</option><option value="200">20 MHz</option>
    </select>
  </label>
  <div class="ec-out" id="ec-out" aria-live="polite"></div>
</div>

<script>
(() => {
  // band: [duplex, DL low, DL high, N_Offs-DL, UL low, UL high, N_Offs-UL], in MHz (3GPP TS 36.101, table 5.7.3-1)
  const B = {
    1: ["FDD", 2110, 2170, 0, 1920, 1980, 18000],
    2: ["FDD", 1930, 1990, 600, 1850, 1910, 18600],
    3: ["FDD", 1805, 1880, 1200, 1710, 1785, 19200],
    4: ["FDD", 2110, 2155, 1950, 1710, 1755, 19950],
    5: ["FDD", 869, 894, 2400, 824, 849, 20400],
    7: ["FDD", 2620, 2690, 2750, 2500, 2570, 20750],
    8: ["FDD", 925, 960, 3450, 880, 915, 21450],
    11: ["FDD", 1475.9, 1495.9, 4750, 1427.9, 1447.9, 21750],
    12: ["FDD", 729, 746, 5010, 699, 716, 23010],
    13: ["FDD", 746, 756, 5180, 777, 787, 23180],
    14: ["FDD", 758, 768, 5280, 788, 798, 23280],
    17: ["FDD", 734, 746, 5730, 704, 716, 23730],
    18: ["FDD", 860, 875, 5850, 815, 830, 23850],
    19: ["FDD", 875, 890, 6000, 830, 845, 24000],
    20: ["FDD", 791, 821, 6150, 832, 862, 24150],
    21: ["FDD", 1495.9, 1510.9, 6450, 1447.9, 1462.9, 24450],
    25: ["FDD", 1930, 1995, 8040, 1850, 1915, 26040],
    26: ["FDD", 859, 894, 8690, 814, 849, 26690],
    28: ["FDD", 758, 803, 9210, 703, 748, 27210],
    29: ["SDL", 717, 728, 9660],
    30: ["FDD", 2350, 2360, 9770, 2305, 2315, 27660],
    32: ["SDL", 1452, 1496, 9920],
    33: ["TDD", 1900, 1920, 36000],
    34: ["TDD", 2010, 2025, 36200],
    35: ["TDD", 1850, 1910, 36350],
    36: ["TDD", 1930, 1990, 36950],
    37: ["TDD", 1910, 1930, 37550],
    38: ["TDD", 2570, 2620, 37750],
    39: ["TDD", 1880, 1920, 38250],
    40: ["TDD", 2300, 2400, 38650],
    41: ["TDD", 2496, 2690, 39650],
    42: ["TDD", 3400, 3600, 41590],
    43: ["TDD", 3600, 3800, 43590],
    44: ["TDD", 703, 803, 45590],
    45: ["TDD", 1447, 1467, 46590],
    46: ["TDD", 5150, 5925, 46790],
    48: ["TDD", 3550, 3700, 55240],
    66: ["FDD", 2110, 2200, 66436, 1710, 1780, 131972],
    71: ["FDD", 617, 652, 68586, 663, 698, 133122],
  };
  const $ = (id) => document.getElementById(id);
  const band = $("ec-band");
  for (const n of Object.keys(B).sort((a, b) => a - b)) {
    const [d, lo, hi] = B[n];
    band.add(new Option(`${n}: ${lo}–${hi} MHz, ${d}`, n, n === "40", n === "40"));
  }
  const t = (x) => Math.round(x * 10);              // MHz -> units of 100 kHz
  const mhz = (u) => (u / 10).toFixed(1) + " MHz";
  function show() {
    const b = B[band.value], bw = +$("ec-bw").value, out = $("ec-out");
    const start = parseFloat($("ec-start").value);
    if (isNaN(start)) { out.textContent = "Type the lowest frequency."; return; }
    if (Math.abs(start * 10 - t(start)) > 1e-6) { out.textContent = "Use steps of 0.1 MHz."; return; }
    const lo = t(b[1]), hi = t(b[2]), s = t(start);
    const c = s + bw / 2;
    if (s < lo || s + bw > hi) {
      out.textContent = `The cell, ${mhz(s)} to ${mhz(s + bw)}, must fit in the band, ${mhz(lo)} to ${mhz(hi)}.`;
      return;
    }
    const dl = b[3] + (c - lo);
    let rows = [["Center", mhz(c)], [b[0] === "FDD" ? "Downlink EARFCN" : "EARFCN", String(dl)]];
    if (b[0] === "FDD") {
      const cu = c + t(b[4]) - lo;
      if (cu - bw / 2 < t(b[4]) || cu + bw / 2 > t(b[5]))
        rows.push(["Uplink", `none: this part of the band is downlink only (uplink ${b[4]}–${b[5]} MHz)`]);
      else
        rows.push(["Uplink center", mhz(cu)], ["Uplink EARFCN", String(b[6] + (cu - t(b[4])))]);
    }
    if (b[0] === "SDL") rows.push(["Note", "Downlink only: it can't be a cell on its own."]);
    out.innerHTML = "<table><tbody></tbody></table>";
    const tb = out.querySelector("tbody");
    for (const [k, v] of rows) {
      const tr = tb.insertRow(); tr.insertCell().textContent = k; tr.insertCell().textContent = v;
    }
  }
  for (const id of ["ec-band", "ec-start", "ec-bw"]) $(id).addEventListener("input", show);
  band.addEventListener("change", show);
  show();
})();
</script>

[Next: start the LTE core](2-core.md){ .md-button .md-button--primary }
