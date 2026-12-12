# Wi-Fi with your SIM

Carriers run Wi-Fi networks that their customers' phones join on their own, with no password: the phone proves it has the SIM, with the same [SIM check](../wiki/sim/index.md) as on LTE. Part 2 builds one for your lab SIMs, with Wi-Fi Calling working on it from the start.

## How a phone logs in

The network is an ordinary **[WPA-Enterprise](../wiki/glossary.md#wpa2-enterprise)** Wi-Fi network, the kind offices use: WPA3 for phones that support it, WPA2 for the others. Instead of a user name and password, the phone answers with its SIM, using **[EAP-AKA′](../wiki/glossary.md#eap-aka-prime)** or **[EAP-AKA](../wiki/glossary.md#eap-aka)**, the same check as for a [Wi-Fi Calling tunnel](../vowifi/index.md#what-happens-when-the-phone-connects).

```mermaid
sequenceDiagram
    participant P as Phone
    participant A as Access point
    participant E as easyims (RADIUS)
    participant H as SIMs (easyims, or the HSS)
    P->>A: Join "Carrier Lab"
    A->>P: Who are you?
    P->>A: 6001010123456789@wlan.mnc001.mcc001.3gppnetwork.org
    A->>E: RADIUS: this phone wants in
    E->>H: Give me a challenge for this SIM
    H-->>E: Challenge and expected answer
    E->>P: Prove you have the SIM's key (through the access point)
    P-->>E: Correct answer
    E->>A: Let it in, and here is its Wi-Fi key
    Note over P,A: Connected, encrypted with a key from the SIM check
```

- **The access point** doesn't check SIMs. It passes the phone's messages to an authentication server, using **[RADIUS](../wiki/glossary.md#radius)**, and lets the phone in when the server says so.
- **easyims** is that server. It makes each challenge as it does for Wi-Fi Calling: from the SIMs it keeps, or with Open5GS, from the [HSS](../wiki/glossary.md#hss). Your SIMs need no new setup.
- **The Wi-Fi key** comes from the SIM check, so each phone gets its own, and there's no password to share.

The `6` before the [IMSI](../wiki/glossary.md#imsi) says the phone uses EAP-AKA′. A `0` means EAP-AKA, which iPhones use, since they don't support EAP-AKA′ for Wi-Fi, and a `1` the older [EAP-SIM](../wiki/glossary.md#eap-sim), which [easyims can also do](#eap-sim) for older phones and Wi-Fi profiles that ask for it.

The part after `@` is the **realm**: it names the home network, and says what the login is for. 3GPP [TS 23.003](https://www.3gpp.org/DynaReport/23003.htm) gives each kind of access its own:

| The phone is | Its login name ends in |
|---|---|
| Joining Wi-Fi with its SIM, as here | `@wlan.mnc001.mcc001.3gppnetwork.org` |
| Opening a Wi-Fi Calling tunnel to the ePDG, as in [Part 1](../vowifi/index.md) | `@nai.epc.mnc001.mcc001.3gppnetwork.org` |

So the same phone uses `wlan` when it joins this network, and `nai.epc` a moment later, when it opens its Wi-Fi Calling tunnel over it. easyims takes both.

!!! note "The IMSI is sent openly"
    The phone sends its IMSI before the SIM check, so anyone listening near the access point can see it. Commercial networks hide it, with temporary names or an encrypted IMSI that this lab doesn't set up. Use lab SIMs only.

## How the SIM check becomes a Wi-Fi key

The SIM check is the same [Milenage](../wiki/glossary.md#milenage) calculation as on LTE: the SIM turns a random challenge into an answer and two keys. EAP-AKA′ ([RFC 9048](https://www.rfc-editor.org/rfc/rfc9048)) carries it, and turns those keys into the key that encrypts the phone's Wi-Fi.

### The messages

```mermaid
sequenceDiagram
    participant P as Phone and SIM
    participant S as easyims
    P->>S: Identity: 6001010123456789@wlan…
    Note over S: Gets RAND and AUTN, and the<br>expected RES, CK and IK
    S->>P: AKA-Challenge: RAND, AUTN, network name "WLAN", MAC
    Note over P: SIM checks AUTN: the carrier is real.<br>SIM makes RES, CK, IK.<br>Phone derives the keys, checks the MAC
    P->>S: AKA-Challenge response: RES, MAC
    Note over S: RES and MAC match:<br>the SIM is real
    S->>P: EAP-Success
```

1. **The challenge.** easyims sends RAND and AUTN, the same as an LTE network would, plus the network's name, `WLAN`, and a **MAC**: a checksum over the message, made with a key only the real server can have.
2. **The SIM answers.** It checks AUTN, which proves the challenge comes from your network and isn't replayed. It then gives the phone RES, CK and IK. Ki and OPc never leave the SIM.
3. **Both sides prove themselves.** The phone derives the same keys as easyims, and checks the server's MAC. Then it sends RES with a MAC of its own. easyims compares RES with the expected one.

### From the SIM's keys to the Wi-Fi key

```mermaid
flowchart TD
    A["CK, IK<br>from the SIM"] -- "with the network name WLAN" --> B["CK′, IK′"]
    B -- "with the login name" --> C["MK: the master key"]
    C --> D["K_aut<br>signs EAP messages: the MAC"]
    C --> E["K_encr<br>encrypts parts of them"]
    C --> F["MSK<br>for the Wi-Fi"]
    F -- "RADIUS hands it to the access point" --> G["PMK: WPA2 or WPA3's key"]
    G -- "4-way handshake" --> H["The keys that encrypt<br>the phone's Wi-Fi"]
```

- **CK′ and IK′.** EAP-AKA′ first mixes the network's name into CK and IK. A key made for `WLAN` is useless on another kind of network, such as LTE or 5G. Plain EAP-AKA skips this step.
- **The master key, MK**, comes from CK′, IK′ and the login name, through HMAC-SHA-256 (EAP-AKA uses SHA-1). Every other key comes from it.
- **The MSK** (Master Session Key), 64 bytes, is the result the access point needs. easyims sends it to the access point in its RADIUS Access-Accept, encrypted with the RADIUS secret you set. The phone has calculated the same MSK itself: it never travels over the air.
- **WPA2 or WPA3** takes the first 32 bytes of the MSK as its **PMK** (Pairwise Master Key). The phone and the access point then run the usual 4-way handshake, which mixes in fresh random numbers from both, to make the keys for the phone's traffic.

So each phone gets its own Wi-Fi keys, new at every login, from its SIM: there's no shared password to leak.

## Wi-Fi Calling on it

Joining this network doesn't put a phone on your core network: its traffic goes to the internet as on any Wi-Fi. Calls still go through the [Wi-Fi Calling tunnel](../vowifi/index.md). The two work well together:

| | This Wi-Fi does |
|---|---|
| Joining | Automatically, with the SIM, wherever an access point uses this name |
| Finding the [ePDG](../wiki/glossary.md#epdg) | Its router answers the ePDG's name with your server, so phones need [no DNS setting](../vowifi/2-dns.md#or-answer-the-name-on-your-router) |
| Wi-Fi Calling | Starts on its own once the phone joins |

## What you need

- **Everything from [Part 1](../vowifi/index.md)**, with or without Open5GS, and a phone registered over Wi-Fi Calling.
- **An access point that supports WPA2- or WPA3-Enterprise with a RADIUS server.** This guide uses an **OpenWrt** router. Most business access points work too.
- **The access point and the server on the same network**, or at least able to reach each other over UDP ports 1812 (logins) and 1813 (accounting).

## EAP-SIM

Some older phones and Wi-Fi profiles use EAP-SIM, GSM's check, carried in EAP. It combines two or three GSM challenges, and does check the network, but it's weaker than EAP-AKA: each GSM session key (Kc) is only 64 bits, and with no counter, an attacker who cracks the session keys of recorded challenges can use them again to pretend to be the network. easyims answers it for Wi-Fi logins, using the same SIM keys. Where that matters, turn Wi-Fi login off for a SIM:

```sh
easyims -c /etc/easyims/easyims.toml sim set 1001 wifi=off
```

[Next: set it up](setup.md){ .md-button .md-button--primary }
