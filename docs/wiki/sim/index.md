# How a network recognizes your SIM

LTE, 5G and Wi-Fi Calling look very different, but they all ask the same question: **does this phone really have the SIM it claims to have?** They all answer it the same way, with three values:

| Value | Think of it as | Stored on | Sent over the network? |
|---|---|---|---|
| **[IMSI](../glossary.md#imsi)** | A username | SIM and carrier | ✅ |
| **[Ki](../glossary.md#ki)** | A password | SIM and carrier | ❌ Never |
| **[OPc](../glossary.md#opc)** | A second secret, mixed in with Ki | SIM and carrier | ❌ Never |

If you create these three values and put them in both places, you can run a carrier.

## IMSI: who you are

The IMSI is normally 15 digits. It names the carrier, then the subscriber:

```
001   01   1234567890
MCC   MNC  subscriber
```

- **[MCC](../glossary.md#mcc) and [MNC](../glossary.md#mnc)** identify the carrier. The phone uses them to decide which network to join.
- **The subscriber number** tells the carrier which record to look up.

An IMSI proves nothing on its own, because anyone could copy it. That's what Ki is for.

## Ki and OPc: proving it

A password sent over the air could be recorded. So the carrier never asks for Ki. It asks a question that only someone **with** Ki can answer. This is called **AKA**, for Authentication and Key Agreement:

```mermaid
sequenceDiagram
    participant S as SIM (Ki, OPc)
    participant N as Carrier (Ki, OPc)
    S->>N: My IMSI is 001011234567890
    Note over N: Look up Ki and OPc,<br>pick a random RAND
    N->>S: RAND and AUTN
    Note over S: Check AUTN:<br>is this really my carrier?
    S->>N: RES
    Note over N: Is RES what I expected?
    Note over S,N: Both now have the same new keys, CK and IK
```

1. **The carrier sends a challenge.** **RAND** is a random number. **[AUTN](../glossary.md#autn)** is proof that the carrier knows Ki too.
2. **The SIM checks the carrier.** If AUTN is wrong, it refuses. This is why a fake network can't complete the check.
3. **The SIM answers** with **RES**, calculated from RAND, Ki and OPc.
4. **The carrier compares** RES with its own calculation. If they match, the SIM is real.
5. **Both sides calculate CK and IK.** These are never sent either. All the encryption keys come from them.

The calculation happens inside the SIM chip. Even the phone never sees Ki.

### The calculation

SIMs in this guide use an algorithm called **[Milenage](../glossary.md#milenage)**, built on AES. From Ki, OPc and RAND it makes:

| Output | Used for |
|---|---|
| **MAC** | The part of AUTN that proves the carrier is real |
| **RES** | The SIM's answer |
| **CK, IK** | Encryption and integrity keys |
| **AK** | Hides the counter inside AUTN |

??? example "A real calculation"
    These are public test values from the 3GPP standard ([TS 35.208](https://www.3gpp.org/DynaReport/35208.htm)), so you can check any Milenage program with them:

    ```
    Ki    465b5ce8b199b49faa5f0a2ee238a6bc
    OPc   cd63cb71954a9f4e48a5994e37a02baf
    RAND  23553cbe9637a89d218ae64dae47bf35
    SQN   ff9bb4d0b607
    AMF   b9b9

    AUTN  55f328b43577 b9b9 4a9ffac354dfafb3
          SQN xor AK   AMF  MAC
    RES   a54211d5e3ba50bf
    CK    b40ba9a3c58b2a05bbf0d987b21bf8cb
    IK    f769bcd751044604127672711c6d3441
    ```

### Two more values you'll meet

- **[SQN](../glossary.md#sqn)** is a counter that stops old challenges from being replayed. The carrier increases it each time, and the SIM rejects values it has already used. If the two drift apart, the SIM reports its own count and the carrier catches up.
- **AMF** is a small setting inside AUTN. The usual value is `8000`, which marks the challenge as valid for LTE and 5G.

### Where OPc comes from

A carrier picks one secret for its whole network, the **OP**. Each SIM's **OPc** is calculated from OP and that SIM's Ki, so stealing one SIM's OPc doesn't reveal OP. You can also skip OP and give every SIM a random OPc, as this guide does.

## The same check, four ways

What changes is how the challenge travels, who compares the answer, and what the keys protect:

| | LTE | 5G (standalone) | Wi-Fi | Calls (IMS) |
|---|---|---|---|---|
| **Method** | EPS-AKA | 5G-AKA or [EAP-AKA′](../glossary.md#eap-aka-prime) | [EAP-AKA](../glossary.md#eap-aka) or EAP-AKA′ | IMS-AKA |
| **Travels over** | LTE radio | 5G radio | Wi-Fi login or [IKEv2](../glossary.md#ikev2) | [SIP](../glossary.md#sip) |
| **Subscriber database** | [HSS](../glossary.md#hss) | UDM | HSS | HSS |
| **Answer checked by** | [MME](../glossary.md#mme) | AMF and AUSF | AAA server | [S-CSCF](../glossary.md#s-cscf) |
| **Keys protect** | The radio link | The radio link | The Wi-Fi link or tunnel | Call signaling |

In 5G, the **AMF** and **AUSF** are core network programs (see [Core network from 4G to 5G](../core/index.md)): this AMF is unrelated to the AMF field inside AUTN, above. The **UDM** is 5G's subscriber database, and an **AAA server** checks SIMs for Wi-Fi.

For how these differ from older networks, and what [EAP-SIM](../glossary.md#eap-sim), EAP-AKA and EAP-AKA′ are, see [SIM checks from GSM to 5G](generations.md#sim-checks-from-gsm-to-5g).

### LTE

1. The phone sends an attach request with its IMSI to the **MME**, the part of the network that handles logins.
2. The MME asks the **HSS** for a challenge. The HSS keeps Ki to itself. It returns RAND, AUTN, the expected answer, and **K~ASME~**, a key made from CK, IK and the network's code.
3. The MME sends RAND and AUTN to the phone, and compares the RES that comes back.
4. The radio encryption keys come from K~ASME~.

After the first login, the network gives the phone a temporary name (**[GUTI](../glossary.md#guti)**) to use, so the IMSI is rarely sent again. But the first time, LTE sends it **unencrypted**. Devices called IMSI catchers take advantage of this.

### 5G

The idea is the same, with two improvements:

- **The IMSI can be hidden.** 5G calls it the **SUPI**. With the carrier's public key on the SIM, the phone encrypts the subscriber part and sends the result, called a **[SUCI](../glossary.md#suci)**. Without that key, it's still sent readable.
- **The home carrier checks too.** In LTE, a roaming phone's answer is checked only by the network it's visiting. In 5G, the home carrier's **AUSF** also checks it.

This is 5G **standalone**. With the more common non-standalone kind, the phone logs in through LTE.

### Wi-Fi

**[EAP](../glossary.md#eap)** is a standard way to carry a login over other protocols. **EAP-AKA** carries the SIM check, with the IMSI written like an email address:

<figure>
<svg viewBox="0 0 736 150" width="736" role="img" aria-label="A login name in parts: the first digit, 0 for EAP-AKA or 6 for EAP-AKA prime; then the IMSI; then the home network's realm: wlan to join Wi-Fi, or nai.epc for a Wi-Fi Calling tunnel." style="max-width:100%;height:auto;font-family:inherit">
  <rect x="10" y="20" width="110" height="44" rx="6" fill="#3f51b5" opacity=".85"/>
  <text x="65.0" y="48" fill="#fff" text-anchor="middle" font-family="ui-monospace,Menlo,monospace" font-size="15">0</text>
  <line x1="65.0" y1="66" x2="65.0" y2="84" stroke="currentColor" stroke-width="1.5"/>
  <text x="65.0" y="102" fill="currentColor" text-anchor="middle" font-size="14">0: EAP-AKA</text>
  <text x="65.0" y="120" fill="currentColor" text-anchor="middle" font-size="14">6: EAP-AKA′</text>
  <rect x="128" y="20" width="190" height="44" rx="6" fill="#3f51b5" opacity=".85"/>
  <text x="223.0" y="48" fill="#fff" text-anchor="middle" font-family="ui-monospace,Menlo,monospace" font-size="15">001011234567890</text>
  <line x1="223.0" y1="66" x2="223.0" y2="84" stroke="currentColor" stroke-width="1.5"/>
  <text x="223.0" y="102" fill="currentColor" text-anchor="middle" font-size="14">the IMSI</text>
  <rect x="326" y="20" width="400" height="44" rx="6" fill="none" stroke="currentColor" stroke-width="1.5"/>
  <text x="526.0" y="48" fill="currentColor" text-anchor="middle" font-family="ui-monospace,Menlo,monospace" font-size="15">@wlan.mnc001.mcc001.3gppnetwork.org</text>
  <line x1="526.0" y1="66" x2="526.0" y2="84" stroke="currentColor" stroke-width="1.5"/>
  <text x="526.0" y="102" fill="currentColor" text-anchor="middle" font-size="14">the home network: wlan… to join Wi-Fi,</text>
  <text x="526.0" y="120" fill="currentColor" text-anchor="middle" font-size="14">nai.epc… for a Wi-Fi Calling tunnel</text>
</svg>
</figure>

In these names, the MNC comes before the MCC, and a two-digit MNC gets a leading zero: `01` becomes `mnc001`.

It's used in two places:

- **Joining a Wi-Fi network** without a password, with a login name ending in `@wlan.mnc001.mcc001.3gppnetwork.org`. Carrier hotspots do this, and CK and IK lead to the Wi-Fi encryption keys.
- **Opening a Wi-Fi Calling tunnel.** The Wi-Fi itself can be anyone's. The phone runs EAP-AKA inside IKEv2 with the carrier's **[ePDG](../glossary.md#epdg)**, with a login name ending in `@nai.epc.mnc001.mcc001.3gppnetwork.org`.

In both, a server called the **AAA** checks the answer. **EAP-AKA′** is a newer version that also ties the keys to the type of network.

!!! warning "Can the Wi-Fi steal your IMSI?"
    **Yes, unless the phone hides it.**

    - **Joining Wi-Fi with the SIM:** the phone sends its login name, with the IMSI, before any check, and in the clear. Any access point, including a fake one using a carrier's network name, can collect it.
    - **Wi-Fi Calling:** the identity is encrypted, but before the ePDG has proven who it is. A Wi-Fi network that answers the phone's DNS lookup for the ePDG, and pretends to be it, can read the IMSI, then hang up.

    Neither gives away Ki or the calls: the IMSI lets someone track a phone, not use its SIM. Phones and carriers hide it with temporary names and an encrypted IMSI; this guide's lab doesn't. [VoWiFi security](../vowifi/security.md#an-attacker-on-the-wi-fi-can-learn-the-imsi) has the research.

### Calls

Getting onto the network isn't the end. To make calls over LTE, 5G or Wi-Fi, the phone also registers with the **[IMS](../glossary.md#ims)**, which runs its own SIM check. So turning on Wi-Fi Calling checks your SIM **twice**: once for the tunnel, and once for calls.

## Why your own network works

The phone never asks whether a carrier is "official". It checks only that the carrier knows the SIM's Ki and OPc. Put your own values on an eSIM and in your own database, and the check passes, over any of these networks.

It's also why **Ki and OPc must stay secret**: anyone who has them can pretend to be your SIM, or your network.
