# 4. Call and text

**Goal:** two phones talk through your own network.

1. Set up the second phone as you did the first: eSIM, DNS, Wi-Fi Calling.
2. Check that both are registered:

    ```sh
    journalctl -u easyims | grep registered
    ```

3. On the first phone, choose the **lab line** and dial `1002`.
4. Answer on the second phone, and check that you can hear each other **in both directions**.
5. Call back from `1002` to `1001`.
6. Send a text from one to the other. A text to a phone that's off arrives when it's back.

Congratulations: you're a carrier.

## How a phone finds the IMS

Before it can call, a phone needs two things: the address of the IMS's front door, the [P-CSCF](../wiki/glossary.md#p-cscf), and the name of its home IMS. Nobody types them in.

**The P-CSCF's address comes with the connection.**

| The phone is on | Who tells it | How |
|---|---|---|
| Wi-Fi Calling | The ePDG | When the tunnel comes up, in IKEv2's configuration answer, next to the phone's address and DNS server (attribute 21, `P_CSCF_IP6_ADDRESS`) |
| LTE, in [Part 3](../lte/index.md) | The SMF | When the `ims` connection opens, in its connection options (PCO), from `p-cscf` in `smf.yaml` |

easyims answers at `fd00:ea51:1e55::1` in both cases, so a phone finds it the same way over Wi-Fi and LTE.

**The home IMS's name comes from the SIM.** Without an [ISIM](../wiki/glossary.md#isim), the phone builds it from its IMSI, as [Inside the card](../wiki/sim/card.md#do-you-need-an-isim) shows:

```mermaid
flowchart LR
    I["IMSI<br>001010000000001"] --> D["Domain<br>ims.mnc001.mcc001.3gppnetwork.org"]
    I --> L["Login<br>001010000000001@ims.mnc001.mcc001.3gppnetwork.org"]
    I --> A["Address<br>sip:001010000000001@ims.mnc001.mcc001.3gppnetwork.org"]
```

The phone sends `REGISTER sip:ims.mnc001.mcc001.3gppnetwork.org` to the P-CSCF with that login. The IMS checks the SIM, then remembers where the phone is: when someone calls `1001`, it knows which tunnel or LTE connection to send the call down.

## What just happened

Here is a voice call from 1001 to 1002. Two kinds of traffic make it up: **SIP**, which sets the call up and ends it, and the **voice** itself, in **RTP** (Real-time Transport Protocol) packets. Both go through easyims: phones never send to each other directly.

```mermaid
sequenceDiagram
    participant A as Phone 1001
    participant I as easyims IMS
    participant B as Phone 1002
    A->>I: INVITE 1002, with its codecs
    I-->>A: 100 Trying
    Note over I: 1002 is registered: send it on
    I->>B: INVITE
    B-->>I: 180 Ringing
    I-->>A: 180 Ringing
    B-->>I: 200 OK: answered, with its codec
    I-->>A: 200 OK
    A->>I: ACK
    I->>B: ACK
    Note over A,B: The call is up
    A->>I: Voice (RTP)
    I->>B: Voice (RTP)
    B->>I: Voice (RTP)
    I->>A: Voice (RTP)
```

1. **1001 sends an INVITE** to its P-CSCF, easyims. It names `1002`, and lists the codecs 1001 can use, in a part called **SDP** (Session Description Protocol).
2. **easyims finds 1002.** It's registered, so easyims knows which tunnel or LTE connection reaches it, and sends the INVITE on.
3. **The answers come back the same way.** Every SIP answer from 1002, *180 Ringing* and *200 OK*, goes to easyims, which passes it to 1001. SIP answers always retrace the path of the request.
4. **1001 confirms with an ACK**, and the call is up.
5. **The voice** goes through easyims too, which relays it between the two phones. easyims doesn't convert codecs: both phones must share one, which phones that support VoLTE always do (AMR or AMR-WB).

Hanging up is one more pair of SIP messages, a *BYE* and its *200 OK*, through easyims in the same way.

## How a text gets there

A text doesn't go straight from one phone to the other. It goes to an **SMSC** (Short Message Service Center), which stores it and delivers it when it can. That's why a text to a phone that's off still arrives: the SMSC keeps it until the phone is back. easyims has one built in.

On Wi-Fi Calling and VoLTE, each text travels in a SIP **MESSAGE** request (**SMS over IP**, 3GPP [TS 24.341](https://www.3gpp.org/DynaReport/24341.htm)). Inside is the same SMS format used since 2G: the text itself, called the **TPDU**, wrapped in a short header for the SMSC, called **RP** (Relay Protocol).

```mermaid
sequenceDiagram
    participant A as Phone 1001
    participant C as SMSC (easyims)
    participant B as Phone 1002
    A->>C: MESSAGE: RP-DATA, "Hi" for 1002
    C->>A: MESSAGE: RP-ACK, stored
    Note over C: 1002 is registered: deliver now
    C->>B: MESSAGE: RP-DATA, "Hi" from 1001
    B->>C: MESSAGE: RP-ACK, received
    C->>A: Delivery report, if asked for
```

1. **The phone sends the text to the SMSC.** It's a SIP MESSAGE to the IMS, marked as a text (`application/vnd.3gpp.sms`). Phones also put an SMSC number in it, from the SIM or their settings, which a carrier's IMS uses to pick its SMSC. easyims has only one SMSC, so it takes every text whatever that number is, or if there's none: you don't need to set one.
2. **The SMSC acknowledges it** (RP-ACK), in a MESSAGE of its own, as soon as it has stored it. The sender's phone shows the text as sent: the SMSC has it, not yet the other phone.
3. **The SMSC delivers it** in a MESSAGE of its own, if the other phone is registered.
4. **The other phone acknowledges it** (RP-ACK). Only now does the SMSC delete it.
5. **A delivery report**, if the sender asked for one, goes back to the sender as a text of its own.

If the other phone isn't registered or doesn't answer, easyims keeps the text. It tries again every minute, and right away when the phone registers. After 7 days, or sooner if the sender set a shorter validity, it gives up, and sends the sender a failure report if they asked for delivery reports. Its log shows each step:

```
sms: 1001 to 1002
sms: delivered to 1002
```

To see what the phones did, calls and texts included, but never what a text says:

```sh
easyims -c /etc/easyims/easyims.toml log
easyims -c /etc/easyims/easyims.toml log 1001
```

## Add another phone

```sh
easyims -c /etc/easyims/easyims.toml sim add 1003
easyims -c /etc/easyims/easyims.toml sim show 1003 --json | o5gs-sub add -    # with Open5GS
```

Then make an eSIM from the values, as in [chapter 1](1-esim.md). easyims notices the new SIM without a restart.

To cut off a SIM, with Open5GS first find its IMSI with `o5gs-sub list` and run `o5gs-sub del IMSI`. Then remove it from easyims: `easyims -c /etc/easyims/easyims.toml sim remove 1003`.

## Or a phone on your computer

No second phone? **easyims-phone** is a Wi-Fi Calling phone for your computer: it opens the same IPsec tunnel to easyims as a real phone, with a SIM made in software, and makes and takes calls and texts in your browser. It works on any computer that can reach the server.

1. Make a SIM for it, as in [Add another phone](#add-another-phone), for example `1003`. It needs no eSIM.
2. Get easyims-phone from easyims's [releases](https://github.com/cyyself/easyims/releases/tag/v0.1.0): `easyims-phone-macos-universal.tar.gz` for macOS, or `easyims-phone-windows-x86_64.zip` for Windows. On Linux, it's already in the archive from [chapter 0](0-core.md#install-easyims), beside `easyims`.
3. Run `easyims-phone`. It opens a page in your browser.
4. In **Settings**, enter the SIM's IMSI, Ki and OPc, from `easyims -c /etc/easyims/easyims.toml sim show 1003`, and the server's address, such as `192.168.1.10`, as the **ePDG**. With the address set, it needs no DNS setting.

Then call `1001` from its keypad, or send it a text. The browser asks for the microphone at the first call.

<p>
<img src="../img/phone-keypad.webp" alt="easyims-phone: the keypad" width="32%">
<img src="../img/phone-messages.webp" alt="easyims-phone: messages" width="32%">
<img src="../img/phone-call.webp" alt="easyims-phone: in a call, with mute and keypad" width="32%">
</p>

It keeps running when you close the page, and it also works from the command line: `easyims-phone call 1001`, `easyims-phone text …`, `easyims-phone hangup`, `easyims-phone quit`. Several phones at once, video calls and more are in its [guide](https://github.com/cyyself/easyims/blob/master/docs/phone.md).

## What it can't do yet

- **Real phone numbers:** the network isn't connected to the outside world, so there are **no emergency calls**.
- **Other Wi-Fi networks:** the phone needs the DNS setting from chapter 2 on each one, and a server it can reach.
- **LTE:** see [Part 3](../lte/index.md). First, [Part 2](../wifi/index.md) makes a Wi-Fi network your phones join with their SIM, with Wi-Fi Calling working on it from the start.
