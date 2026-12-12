# 1. Make an eSIM

**Goal:** your carrier's first subscribers, each with an eSIM on a phone.

## What you need

You need [the IMSI, Ki and OPc](../wiki/sim/index.md), plus two more values:

- **[ICCID](../wiki/glossary.md#iccid):** the SIM's serial number, 19 digits here
- **[MSISDN](../wiki/glossary.md#msisdn):** the phone number, such as `1001`

```mermaid
flowchart LR
    A["easyims sim add<br>ICCID, IMSI, Ki, OPc"] -. "with Open5GS" .-> O["o5gs-sub add<br>into Open5GS"]
    A --> C["Simlessly<br>Generate AC"]
    C --> Q["QR code<br>LPA:1$…"]
    Q --> F["Phone<br>scans it"]
```

## Make the SIMs

The [SIM check](../wiki/sim/index.md) only works if both sides have the same values. easyims makes them, and keeps them:

```sh
easyims -c /etc/easyims/easyims.toml sim add 1001
easyims -c /etc/easyims/easyims.toml sim add 1002
easyims -c /etc/easyims/easyims.toml sim list
```

Each `sim add` prints a SIM's ICCID, [IMSI](../wiki/glossary.md#imsi), [Ki](../wiki/glossary.md#ki) and [OPc](../wiki/glossary.md#opc), with `1001` as its phone number. To see them again later: `easyims -c /etc/easyims/easyims.toml sim show 1001`.

**With Open5GS,** also copy each SIM into Open5GS's database, with [`o5gs-sub`](open5gs.md#a-tool-for-subscribers):

```sh
for n in 1001 1002; do
  easyims -c /etc/easyims/easyims.toml sim show $n --json | o5gs-sub add -
done
o5gs-sub list
```

Open5GS then makes the SIM checks, and easyims keeps the numbers, which its [IMS](../wiki/glossary.md#ims) uses to route calls. `o5gs-sub` gives each SIM two APNs: `internet` and `ims`. On `ims`, it adds the rules for a call's sound and video on LTE, which [Part 3](../lte/3-volte.md) explains.

!!! warning "Keep Ki and OPc secret"
    Anyone who has both can clone the SIM. Don't post them in screenshots, chats or bug reports. easyims keeps them in `/var/lib/easyims`, readable only by root.

## Put them on an eSIM

Now the phone's side. A phone downloads its eSIM from a server called an **[SM-DP+](../wiki/glossary.md#sm-dp)**. Ordinary phones only accept servers with a certificate from the mobile industry body, the GSMA, so here you use a provider that has one: [Simlessly](https://rsp.simlessly.com/). [Part 4](../esim/index.md) shows other ways, including an eSIM chip you build yourself.

First, once, make a **profile configuration**: the settings every lab SIM shares.

1. Sign in to Simlessly, and choose **Create a Profile configuration**.
2. Give it a **name**, such as `Carrier Lab`.
3. Set its **HPLMN** (home network) to `00101`: MCC `001`, MNC `01`, the lab's network code.
4. Leave the **HPLMN RAT** at `4000`. RAT is the Radio Access Technology: the radio types the phone may use on its home network, and `4000` means LTE (E-UTRAN), which [Part 3](../lte/index.md) uses. Wi-Fi Calling doesn't depend on it.
5. Save it.

Then, for each SIM, make its activation code:

1. Open **Generate AC** (AC: activation code).
2. Enter the values that `sim add` printed:

    | Field | Enter |
    |---|---|
    | ICCID | The SIM's ICCID |
    | IMSI | The SIM's IMSI |
    | KI | The SIM's Ki |
    | OPC | The SIM's OPc |
    | Configuration | The profile configuration you just made |
    | AC format | String and Picture, for a QR code |

3. Click **Generate**.

<!-- REVIEW: add Simlessly's sign-up steps and free limits. -->

Simlessly builds the profile on its servers, so it sees the SIM's keys while it does. That's fine for a lab SIM, but never enter the keys of a SIM you care about. To keep the keys to yourself, use your own SM-DP+, as in [Part 4](../esim/3-smdp.md).

!!! warning "OP and OPc are different"
    **OP** is one secret for a whole carrier; **OPc** is made from OP and one SIM's Ki. easyims gives you an **OPc**: put it in the **OPc** field, not **OP**, or every SIM check fails.

You'll get a QR code, and the same activation code as text, starting with `LPA:1$`. Show the QR code on another screen to scan it, or, on the phone itself, choose to enter the details manually and paste the `LPA:1$…` text. Repeat this for `1002`.

## Install it

=== "iPhone"

    1. Open the **Camera** app and point it at the QR code, then tap the **Cellular Plan** button that appears.
    2. Follow the steps, and keep your normal line as the default for calls and data.

    The Camera is the fastest way. **Settings → Cellular → Add eSIM → Use QR Code** works too, but first spends 10 to 20 seconds looking for an eSIM to transfer from another iPhone.

=== "Android"

    1. Open the SIM settings, usually **Settings → Network & internet → SIMs → Add SIM**, and scan the code.
    2. Keep your normal SIM as the default for calls and data.

The new line shows **No Service**. That's expected, because there's no way to reach your carrier yet.

!!! tip "Don't delete the eSIM to fix problems"
    Most activation codes work only once. Almost every problem later in this guide is on the server.

[Next: redirect the phone](2-dns.md){ .md-button .md-button--primary }
