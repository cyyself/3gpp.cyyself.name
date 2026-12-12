# SIM checks from GSM to 5G

[How a network recognizes your SIM](index.md) explains the SIM check that modern networks use. This page shows how it got that way, and what the Wi-Fi versions **[EAP-SIM](../glossary.md#eap-sim)**, **[EAP-AKA](../glossary.md#eap-aka)** and **[EAP-AKA′](../glossary.md#eap-aka-prime)** are.

## The short version

| | GSM (2G) | UMTS (3G) | LTE (4G) | NR (5G) |
|---|---|---|---|---|
| **Name of the check** | GSM authentication | UMTS AKA | EPS-AKA | 5G-AKA or EAP-AKA′ |
| **Network checks the phone** | ✅ | ✅ | ✅ | ✅ |
| **Phone checks the network** | ❌ | ✅ | ✅ | ✅ |
| **Old challenges rejected** | ❌ | ✅ | ✅ | ✅ |
| **Keys tied to one network** | ❌ | ❌ | ✅ | ✅ |
| **Home carrier confirms the answer, even when roaming** | ❌ | ❌ | ❌ | ✅ |
| **IMSI can be hidden** | ❌ | ❌ | ❌ | ✅ |
| **Keys come from** | Kc | CK, IK | K~ASME~ | K~AUSF~ |
| **SIM needed** | SIM or USIM | SIM or USIM | USIM | USIM |

The UMTS column is for a USIM. An old 2G SIM also works on 3G, but only with [GSM-level security](#why-a-2g-sim-cant-join-lte).

There were two big steps:

- **From GSM to UMTS, the SIM changed.** It learned to check the network too.
- **From UMTS to 5G, the SIM's calculation stayed the same.** It still turns RAND and [AUTN](../glossary.md#autn) into RES, CK and IK. What changed is how the phone and network use them.

That's why one SIM with one Ki and [OPc](../glossary.md#opc) can work on LTE, 5G and Wi-Fi.

!!! info "SIM and USIM"
    Strictly, a **SIM** is the 2G application on the card, and a **USIM** is the newer one. This guide says "SIM" for both. The eSIMs you make here have a USIM.

## The algorithms

The SIM check is a fixed calculation inside the SIM: challenge and key in, answer and session keys out. Which algorithm does it depends on the card, and on what the carrier chose:

| Algorithm | Used for | Built on | Key | Published |
|---|---|---|---|---|
| **COMP128-1** | GSM's A3 and A8 | Its own design | Ki, 128 bits; Kc came out with only 54 useful bits | ❌ Kept secret, rebuilt and broken in 1998 |
| **COMP128-2, COMP128-3** | GSM's A3 and A8, later | Its own design | Ki, 128 bits; COMP128-3 gives a full 64-bit Kc | ❌ Kept secret |
| **[Milenage](../glossary.md#milenage)** | UMTS, LTE, 5G and Wi-Fi: the usual choice, and this guide's | AES-128 | Ki and OPc, 128 bits each | ✅ 3GPP [TS 35.205](https://www.3gpp.org/DynaReport/35205.htm) to [35.208](https://www.3gpp.org/DynaReport/35208.htm) |
| **GSM-Milenage** | A USIM's answer when a 2G network asks | Milenage, with its outputs folded down to SRES and Kc | The same as Milenage | ✅ 3GPP [TS 55.205](https://www.3gpp.org/DynaReport/55205.htm) |
| **TUAK** | The same as Milenage, as an alternative | Keccak, the core of SHA-3 | Ki of 128 or **256** bits | ✅ 3GPP [TS 35.231](https://www.3gpp.org/DynaReport/35231.htm) |

### Milenage, as functions

Milenage is five functions, \(f_1\) to \(f_5\) (plus \(f_1^*\) and \(f_5^*\) for resynchronizing), all built from one block cipher: \(E_K\), AES-128 with Ki as its key (3GPP [TS 35.206](https://www.3gpp.org/DynaReport/35206.htm)). Below, \(\oplus\) is XOR, \(\|\) joins two values, \(\mathrm{rot}(X, r)\) rotates a 128-bit \(X\) left by \(r\) bits, and \(X[a..b]\) takes bits \(a\) to \(b\), numbered from \(0\) on the left, the most significant, to \(127\) on the right.

First, the carrier makes **OPc** from its operator key OP, once per SIM. This guide's SIMs store OPc directly:

\[
\mathrm{OPc} = \mathrm{OP} \oplus E_K(\mathrm{OP})
\]

**Why OPc can be any random number.** Look at the functions below: after this line, Milenage only ever uses OPc, never OP. Nothing checks that OPc really came from an OP. The SIM and the HSS just need the same 128-bit value. So a carrier can derive OPc from its OP, or simply pick a random OPc for each SIM, as easyims does. Random is at least as safe. With an OP, every SIM's OPc comes from one secret the whole carrier shares; storing OPc instead of OP on each SIM is what keeps that shared secret off the cards. With random OPcs, there's no shared secret at all: each SIM's Ki and OPc stand alone. Either way, what must stay secret is the pair, Ki and OPc, which only the SIM and the HSS have.

Then, for each challenge RAND:

\[
\begin{aligned}
\mathrm{TEMP} &= E_K(\mathrm{RAND} \oplus \mathrm{OPc}) \\
\mathrm{IN1} &= \mathrm{SQN} \,\|\, \mathrm{AMF} \,\|\, \mathrm{SQN} \,\|\, \mathrm{AMF} \\
\mathrm{OUT}_1 &= E_K\big(\mathrm{TEMP} \oplus \mathrm{rot}(\mathrm{IN1} \oplus \mathrm{OPc},\, r_1) \oplus c_1\big) \oplus \mathrm{OPc} \\
\mathrm{OUT}_i &= E_K\big(\mathrm{rot}(\mathrm{TEMP} \oplus \mathrm{OPc},\, r_i) \oplus c_i\big) \oplus \mathrm{OPc} \qquad i = 2, \dots, 5
\end{aligned}
\]

with rotations \((r_1, \dots, r_5) = (64, 0, 32, 64, 96)\) and constants \((c_1, \dots, c_5) = (0, 1, 2, 4, 8)\), as 128-bit numbers. SQN is 48 bits and AMF 16, so IN1 is 128 bits. Each output gives one value:

| Function | Value | Bits | What it's for |
|---|---|---|---|
| \(f_1\) | MAC-A | \(\mathrm{OUT}_1[0..63]\) | The network's proof |
| \(f_1^*\) | MAC-S | \(\mathrm{OUT}_1[64..127]\) | Resynchronizing SQN |
| \(f_2\) | RES | \(\mathrm{OUT}_2[64..127]\) | The SIM's answer |
| \(f_3\) | CK | \(\mathrm{OUT}_3\) | The encryption key |
| \(f_4\) | IK | \(\mathrm{OUT}_4\) | The integrity key |
| \(f_5\) | AK | \(\mathrm{OUT}_2[0..47]\) | Hides SQN |
| \(f_5^*\) | AK\* | \(\mathrm{OUT}_5[0..47]\) | Hides SQN when resynchronizing |

**What the network sends, and what the SIM checks.** The network sends RAND and

\[
\mathrm{AUTN} = (\mathrm{SQN} \oplus \mathrm{AK}) \,\|\, \mathrm{AMF} \,\|\, \mathrm{MAC\text{-}A}
\]

The SIM computes AK with \(f_5\), recovers \(\mathrm{SQN} = (\mathrm{SQN} \oplus \mathrm{AK}) \oplus \mathrm{AK}\), and computes its own MAC-A with \(f_1\), all with its own Ki and OPc. If that doesn't match the MAC-A in AUTN, the challenge didn't come from the carrier. If SQN isn't newer than the last one it saw, it's an old challenge. Either way, it refuses. Otherwise it returns RES, and gives the phone CK and IK.

### GSM, and a USIM on GSM

GSM names its SIM check's two jobs **A3** and **A8**. **A3** authenticates: it turns Ki and RAND into the answer, SRES. **A8** makes the key: from the same inputs, it makes Kc, which the phone's cipher, **A5**, uses to encrypt the call. The numbers are just GSM's names for its algorithms. A SIM usually does both in one function, often COMP128, with a 32-bit SRES and a 64-bit Kc:

\[
\mathrm{SRES} \,\|\, K_c = \mathrm{A3/A8}(K_i, \mathrm{RAND})
\]

When a 2G network asks a USIM, it runs Milenage and folds the results down to GSM's sizes (3GPP [TS 33.102](https://www.3gpp.org/DynaReport/33102.htm), functions \(c_2\) and \(c_3\)):

\[
\begin{aligned}
\mathrm{SRES} &= \mathrm{RES}[0..31] \oplus \mathrm{RES}[32..63] \\
K_c &= \mathrm{CK}[0..63] \oplus \mathrm{CK}[64..127] \oplus \mathrm{IK}[0..63] \oplus \mathrm{IK}[64..127]
\end{aligned}
\]

### What LTE, 5G and EAP-AKA′ add

None of them changes the SIM's calculation. They feed its CK and IK into one more key derivation function, keyed with \(\mathrm{CK} \,\|\, \mathrm{IK}\), over a string \(S\) that names the network (3GPP [TS 33.220](https://www.3gpp.org/DynaReport/33220.htm)):

\[
\mathrm{KDF}(Key, S) = \mathrm{HMAC\text{-}SHA\text{-}256}(Key, S), \qquad S = FC \,\|\, P_0 \,\|\, L_0 \,\|\, P_1 \,\|\, L_1 \cdots
\]

where \(FC\) says which key is made, each \(P_i\) is an input and \(L_i\) its length. The inputs that matter:

| | Key made | FC | Inputs | Standard |
|---|---|---|---|---|
| LTE | \(K_{\mathrm{ASME}}\) | `0x10` | The network's PLMN ID, \(\mathrm{SQN} \oplus \mathrm{AK}\) | [TS 33.401](https://www.3gpp.org/DynaReport/33401.htm) |
| 5G | \(K_{\mathrm{AUSF}}\) | `0x6A` | The serving network's name, \(\mathrm{SQN} \oplus \mathrm{AK}\) | [TS 33.501](https://www.3gpp.org/DynaReport/33501.htm) |
| 5G | RES\* (last 128 bits) | `0x6B` | The serving network's name, RAND, RES | TS 33.501 |
| EAP-AKA′ | \(\mathrm{CK}' \,\|\, \mathrm{IK}'\) | `0x20` | The access network's name, \(\mathrm{SQN} \oplus \mathrm{AK}\) | [RFC 9048](https://www.rfc-editor.org/rfc/rfc9048) |

Putting the network's name into \(S\) is what ties the keys to one network: the same CK and IK give different keys for `001/01` and for another network, or for LTE and for Wi-Fi. In 5G, the home network checks the phone's RES\* itself, which is why a visited network can't fake it.

5G also hides the IMSI with a public key. That isn't part of the SIM check, but it's the one asymmetric step:

\[
\mathrm{SUCI} = \mathrm{MCC} \,\|\, \mathrm{MNC} \,\|\, \text{routing and key IDs} \,\|\, \mathrm{ECIES}(PK_{\mathrm{home}},\ \text{subscriber number}) \qquad \text{with X25519 or P-256}
\]

## GSM (2G)

```mermaid
sequenceDiagram
    participant P as Phone and SIM
    participant N as Network
    N->>P: RAND
    P->>N: SRES
    Note over N: Is SRES what I expected?
    Note over P,N: Encrypt with Kc
```

The carrier prepares three values for each check, called a **triplet**:

| Value | What it is |
|---|---|
| **RAND** | The random challenge |
| **SRES** | The expected answer, only 32 bits |
| **Kc** | The encryption key, only 64 bits |

The SIM calculates SRES and Kc from RAND and Ki, with algorithms called **A3** and **A8**. There's no OPc.

**The problem:** the phone never checks the network. Anyone can set up a fake 2G base station, and phones will join it. The fake station can simply ask for no encryption. Some phones let you turn 2G off for this reason.

### Why GSM SIMs were easy to crack

GSM left the A3 and A8 algorithms to each carrier, and many used the GSM Association's example, **COMP128-1**. It was kept secret, which hid its flaws until 1998, when Marc Briceno, Ian Goldberg and David Wagner rebuilt it from a SIM and published it. Several weaknesses then added up:

| Weakness | What it allowed |
|---|---|
| **COMP128-1 leaks Ki.** Inside, it squeezes Ki and RAND through a step too narrow to keep them apart, so some pairs of challenges collide. | Anyone holding the SIM could send it about 150,000 chosen challenges, a few hours of work, and work out Ki from the collisions: a **cloned SIM**. Measuring the card's power use while it calculates (a side-channel attack, IBM, 2002) cut this to minutes. |
| **Short keys.** Kc is 64 bits, and COMP128-1 set its last 10 bits to zero. | The call cipher got at most 54 bits of secret key. |
| **Weak ciphers.** A5/2 was broken in 1999, and A5/1, the main one, with precomputed tables by 2009. | Recorded calls could be decrypted. |
| **No network check.** | A fake base station could ask the phone to use A5/2, or no encryption at all. |

UMTS fixed the design: a USIM checks the network, and Milenage, the algorithm in this guide's SIMs, is published and has held up to study. Cloning a SIM now means taking the keys from the carrier, not from the card.

## UMTS (3G)

UMTS introduced **AKA**, the check described in [How SIMs work](index.md#how-a-network-recognizes-your-sim):

```mermaid
sequenceDiagram
    participant P as Phone and SIM
    participant N as Network
    N->>P: RAND and AUTN
    Note over P: Check AUTN:<br>is this my carrier?<br>is it a new challenge?
    P->>N: RES
    Note over N: Is RES what I expected?
    Note over P,N: Protect with CK and IK
```

The triplet became a **quintet** of RAND, AUTN, the expected RES, CK and IK:

- **AUTN** proves that the challenge comes from the carrier. Its counter, **[SQN](../glossary.md#sqn)**, stops old challenges from being reused.
- **CK** encrypts, and **IK** detects tampering. Both are 128 bits.

**What's left:** CK and IK aren't tied to a particular network. If they leak from one, they could be used to pretend to be another.

## LTE (4G)

The SIM does exactly the same calculation, and the phone and [HSS](../glossary.md#hss) add one step:

```mermaid
flowchart LR
    CK --> KDF["key derivation"]
    IK --> KDF
    N["the network's code<br>MCC and MNC"] --> KDF
    KDF --> K["K<sub>ASME</sub>"]
```

The HSS gives the [MME](../glossary.md#mme) **K~ASME~** instead of CK and IK. A key made for network 001/01 is useless on any other.

So that CK and IK can't be taken from a 3G check instead, LTE challenges carry a mark: the first bit of the **AMF** value. That's why SIMs in this guide use AMF `8000`.

### Why a 2G SIM can't join LTE

A 2G SIM can only turn RAND into SRES and Kc. LTE needs three things it doesn't have:

| LTE needs | A 2G SIM has |
|---|---|
| A check of AUTN, to prove the network is real | No way to check it |
| CK and IK, 256 bits together | Kc, only 64 bits |
| A counter, to reject old challenges | None |

**3G allows it anyway.** When 3G was new, most people still had 2G SIMs, so phones stretch Kc into a CK and IK. They're longer but no stronger, and the phone still can't check the network. **LTE's designers didn't want that weakness, so the standard forbids it.**

## NR (5G)

5G offers two methods. The carrier picks one:

| | 5G-AKA | EAP-AKA′ |
|---|---|---|
| **Based on** | LTE's check | The Wi-Fi check, below |
| **Who checks the answer** | The visited network, then the home carrier | The home carrier |
| **Mostly used for** | Public networks | Networks that also use Wi-Fi or other access |

Both fix two remaining problems:

- **The home carrier confirms the answer.** In LTE, a visited network could claim your phone was there when it wasn't. In 5G-AKA, the answer also depends on the network's name. It's called **RES\*** to show the difference.
- **The IMSI can be hidden.** The phone encrypts its subscriber number with the home carrier's public key, and keeps the MCC and MNC readable, so a visited network knows where to send it. The result is the **[SUCI](../glossary.md#suci)**.

## EAP: the SIM check over Wi-Fi

2G to 5G each have their own messages for the SIM check. Wi-Fi doesn't, so it borrows a general login system called **[EAP](../glossary.md#eap)** (Extensible Authentication Protocol). EAP carries many kinds of login. Three of them use a SIM:

| | EAP-SIM | EAP-AKA | EAP-AKA′ |
|---|---|---|---|
| **Based on** | GSM | UMTS | UMTS, improved |
| **Challenge** | 2 or 3 triplets | RAND and AUTN | RAND and AUTN |
| **SIM needed** | SIM or USIM | USIM | USIM |
| **Phone checks the network** | ✅ but weakly | ✅ | ✅ |
| **Keys tied to the type of network** | ❌ | ❌ | ✅ |
| **Hash** | SHA-1 | SHA-1 | SHA-256 |
| **Login name starts with** | `1` | `0` | `6` |
| **Standard** | [RFC 4186](https://www.rfc-editor.org/rfc/rfc4186) | [RFC 4187](https://www.rfc-editor.org/rfc/rfc4187) | RFC 9048 |

### EAP-SIM

It lets old 2G SIMs log in to Wi-Fi. Because GSM keys are short, it combines two or three triplets into a stronger one. It also makes the network prove it knows those keys, which plain GSM doesn't.

It's still weaker than the others: with no counter, someone who steals a few triplets can keep using them to pretend to be the network. Avoid it unless you have 2G-only SIMs. easyims answers it only for Wi-Fi access points, in [Part 2](../../wifi/index.md#eap-sim), never for Wi-Fi Calling.

### EAP-AKA

It carries the UMTS check, with both sides proving themselves. This is what phones use to open a **Wi-Fi Calling** tunnel, and what you'll see in [Part 1](../../vowifi/3-easyims.md).

### EAP-AKA′

The **′** is pronounced "prime". The SIM does the same thing, but the phone and server mix the **name of the network** into the keys:

```mermaid
flowchart LR
    CK --> KDF["key derivation"]
    IK --> KDF
    N["the network's name"] --> KDF
    KDF --> K["CK′ and IK′"]
```

| Where it's used | Network name |
|---|---|
| A carrier's own Wi-Fi | `WLAN` |
| 5G | `5G:mnc001.mcc001.3gppnetwork.org` |

This does for EAP what K~ASME~ did for LTE: keys stolen in one place don't work in another. It also replaces the aging SHA-1 with SHA-256.

### Which one is the phone using?

Look at the first digit of its login name in the server's log:

<figure>
<svg viewBox="0 0 736 160" width="736" role="img" aria-label="A login name in parts: the first digit, 0 for EAP-AKA, 1 for EAP-SIM or 6 for EAP-AKA prime; then the IMSI; then the home network's realm." style="max-width:100%;height:auto;font-family:inherit">
  <rect x="10" y="20" width="110" height="44" rx="6" fill="#3f51b5" opacity=".85"/>
  <text x="65.0" y="48" fill="#fff" text-anchor="middle" font-family="ui-monospace,Menlo,monospace" font-size="15">0</text>
  <line x1="65.0" y1="66" x2="65.0" y2="84" stroke="currentColor" stroke-width="1.5"/>
  <text x="65.0" y="102" fill="currentColor" text-anchor="middle" font-size="14">0: EAP-AKA</text>
  <text x="65.0" y="120" fill="currentColor" text-anchor="middle" font-size="14">1: EAP-SIM</text>
  <text x="65.0" y="138" fill="currentColor" text-anchor="middle" font-size="14">6: EAP-AKA′</text>
  <rect x="128" y="20" width="190" height="44" rx="6" fill="#3f51b5" opacity=".85"/>
  <text x="223.0" y="48" fill="#fff" text-anchor="middle" font-family="ui-monospace,Menlo,monospace" font-size="15">001011234567890</text>
  <line x1="223.0" y1="66" x2="223.0" y2="84" stroke="currentColor" stroke-width="1.5"/>
  <text x="223.0" y="102" fill="currentColor" text-anchor="middle" font-size="14">the IMSI</text>
  <rect x="326" y="20" width="400" height="44" rx="6" fill="none" stroke="currentColor" stroke-width="1.5"/>
  <text x="526.0" y="48" fill="currentColor" text-anchor="middle" font-family="ui-monospace,Menlo,monospace" font-size="15">@wlan.mnc001.mcc001.3gppnetwork.org</text>
  <line x1="526.0" y1="66" x2="526.0" y2="84" stroke="currentColor" stroke-width="1.5"/>
  <text x="526.0" y="102" fill="currentColor" text-anchor="middle" font-size="14">the home network, for joining Wi-Fi</text>
</svg>
</figure>

In the log, `0001011234567890@wlan…` is a phone using EAP-AKA, `1001011234567890@wlan…` EAP-SIM, and `6001011234567890@wlan…` EAP-AKA′. iPhones only use EAP-AKA for Wi-Fi.

That's the form for joining Wi-Fi with a SIM, as in [Part 2](../../wifi/index.md#how-a-phone-logs-in). A Wi-Fi Calling tunnel uses EAP-AKA, `0…`, with the realm `@nai.epc.mnc001.mcc001.3gppnetwork.org`: each kind of access has its own realm.

This digit is for Wi-Fi; 5G doesn't add one. Other digits mean a temporary name, given out so the phone doesn't send its IMSI every time.

## Is it safe against quantum computers?

A large quantum computer, if one is ever built, would break some kinds of cryptography and only weaken others:

- **Public-key cryptography breaks.** Shor's algorithm solves the math behind RSA, Diffie-Hellman and elliptic curves. Anything that relies on them can be read or forged.
- **Symmetric cryptography holds.** Grover's algorithm can search keys faster, at best in about the square root of the number of tries: a 128-bit key then gives roughly the strength a 64-bit key has today. The usual answer is 256-bit keys.

The SIM check is **symmetric**: Ki and OPc are shared secrets, and Milenage is AES. So it isn't broken by a quantum computer, though 128-bit keys lose much of their margin. That's why TUAK, and 3GPP's newer work, offer 256-bit keys. The parts around it are another matter:

| Part | Cryptography | Quantum-safe? |
|---|---|---|
| The SIM check: Milenage or TUAK | AES-128, or Keccak | ✅ With 256-bit keys; weakened with 128-bit ones |
| LTE and 5G key derivation | HMAC-SHA-256 | ✅ |
| Radio encryption | AES, SNOW 3G, ZUC, 128-bit | ✅ Weakened; 256-bit versions are being added |
| Hiding the IMSI in 5G (SUCI) | Elliptic-curve Diffie-Hellman | ❌ A recording made today could reveal the IMSI later |
| eSIM downloads ([RSP](../esim/trust.md)) | Elliptic-curve certificates and key agreement | ❌ |
| Wi-Fi Calling's tunnel ([IKEv2](../glossary.md#ikev2)) | Diffie-Hellman | ❌ Unless both sides add a post-quantum key exchange |
| TLS to servers | Today's usual key exchanges | ❌ Unless they use a post-quantum one, as some already do |

The risk that matters first is **"harvest now, decrypt later"**: someone who records traffic today could decrypt it once a quantum computer exists. Standards bodies are moving: NIST published its first post-quantum standards, ML-KEM and ML-DSA, in 2024; IKEv2 can now add extra key exchanges ([RFC 9370](https://www.rfc-editor.org/rfc/rfc9370)), into which a post-quantum one fits; and 3GPP and the GSMA are studying the move for SUCI, RSP and the core. For a lab SIM, none of this matters: its keys are test values anyway.

## Where each one is used

| You're… | The check is |
|---|---|
| On 2G | GSM authentication |
| On 3G | UMTS AKA |
| On LTE, or non-standalone 5G | EPS-AKA |
| On standalone 5G | 5G-AKA or EAP-AKA′ |
| Opening a Wi-Fi Calling tunnel | **EAP-AKA** |
| Joining Wi-Fi with a SIM | EAP-SIM, EAP-AKA or EAP-AKA′ |
| Registering for calls (IMS) | IMS-AKA, which is UMTS AKA carried in [SIP](../glossary.md#sip) |
