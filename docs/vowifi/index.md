# How Wi-Fi Calling works

At the end of Part 1, two phones will call and text each other by dialing `1001` and `1002`, through a network you run.

## Two servers

Wi-Fi Calling needs two servers at the carrier:

- **[ePDG](../wiki/glossary.md#epdg)** (Evolved Packet Data Gateway): the carrier's door for phones on Wi-Fi. A phone can be on anyone's Wi-Fi, so it opens an encrypted tunnel across the internet to the ePDG, which checks its SIM and connects it to the carrier's network. On LTE, the base station and the core network share this job.
- **[IMS](../wiki/glossary.md#ims)** (IP Multimedia Subsystem): the carrier's phone system. It registers phones and connects calls and texts. Phones reach it through the ePDG's tunnel, or over LTE. Inside it, an **SMSC** (Short Message Service Center) stores each text and delivers it when the other phone can take it: see [How a text gets there](4-call.md#how-a-text-gets-there).

The IMS speaks **[SIP](../wiki/glossary.md#sip)** (Session Initiation Protocol), the protocol office phones use to register and set up calls. It's made of several SIP servers, called **CSCFs** (Call Session Control Functions):

| Server | Job |
|---|---|
| **[P-CSCF](../wiki/glossary.md#p-cscf)** (Proxy) | The IMS's front door: the only one phones talk to |
| **[I-CSCF](../wiki/glossary.md#i-cscf)** (Interrogating) | Finds which [S-CSCF](../wiki/glossary.md#s-cscf) serves a phone number |
| **S-CSCF** (Serving) | Checks the SIM when a phone registers, and routes its calls and texts |

The [Wiki](../wiki/vowifi/index.md#what-vowifi-is) compares Wi-Fi Calling with calls over LTE.

## What happens when the phone connects

```mermaid
sequenceDiagram
    participant D as DNS
    participant P as Phone
    participant E as ePDG
    participant I as IMS
    P->>D: Where is my carrier's ePDG?
    D-->>P: At your server
    P->>E: Open an IPsec tunnel (IKEv2)
    E->>P: Prove you have the SIM's key
    P-->>E: Correct answer
    E-->>P: Your address
    Note over P,E: Tunnel is up
    P->>I: Register me for calls
    I->>P: Prove it again
    P-->>I: Correct answer
    Note over P,I: Wi-Fi Calling is on
```

1. **The phone looks for its carrier.** It builds a name from the SIM's network code, with a two-digit MNC padded to three. For 001/01 it's always `epdg.epc.mnc001.mcc001.pub.3gppnetwork.org`.
2. **It opens an encrypted tunnel** to that address, the ePDG. The ePDG checks the SIM, and gives the phone an address inside the tunnel.
3. **It registers for calls** with the IMS, through the tunnel.

## Two layers of IPsec

**[IPsec](../wiki/glossary.md#ipsec)** encrypts IP packets between two machines, and detects any that were changed on the way. The two sides agree on its keys first; for the tunnel, they do that with **[IKEv2](../wiki/glossary.md#ikev2)** (Internet Key Exchange). In this lab, the phone wraps its call signaling in IPsec twice: once in the tunnel to the ePDG, and again inside it, to the P-CSCF.

<figure>
<svg viewBox="0 0 640 250" width="640" role="img" aria-label="Two layers of IPsec: the outer tunnel to the ePDG holds everything; inside it, a second IPsec layer to the P-CSCF holds the SIP signaling; the voice travels in the outer tunnel only." style="max-width:100%;height:auto;font-family:inherit">
  <rect x="10" y="10" width="620" height="230" rx="14" fill="#3f51b5" fill-opacity=".08" stroke="#3f51b5" stroke-width="2.5"/>
  <text x="30" y="38" fill="currentColor" font-size="16" font-weight="600">Outer layer: the tunnel to the ePDG</text>
  <text x="30" y="58" fill="currentColor" font-size="13" opacity=".75">protects everything, across untrusted Wi-Fi</text>
  <rect x="40" y="76" width="560" height="96" rx="10" fill="#3f51b5" fill-opacity=".14" stroke="#3f51b5" stroke-width="2" stroke-dasharray="7 4"/>
  <text x="60" y="102" fill="currentColor" font-size="15" font-weight="600">Inner layer: IPsec to the P-CSCF</text>
  <text x="60" y="121" fill="currentColor" font-size="13" opacity=".75">protects SIP signaling only</text>
  <rect x="380" y="92" width="200" height="60" rx="8" fill="#3f51b5" opacity=".9"/>
  <text x="480" y="128" fill="#fff" text-anchor="middle" font-size="15">SIP: "call 1002"</text>
  <rect x="40" y="186" width="200" height="40" rx="8" fill="#3f51b5" opacity=".9"/>
  <text x="140" y="211" fill="#fff" text-anchor="middle" font-size="15">Voice</text>
  <text x="260" y="211" fill="currentColor" font-size="13" opacity=".75">only in the outer layer</text>
</svg>
</figure>

| | Outer layer | Inner layer |
|---|---|---|
| Between | Phone and **ePDG** | Phone and **P-CSCF**, the IMS's front door |
| Protects | Everything, across untrusted Wi-Fi | SIP signaling only: always checks it, may also encrypt it |
| Keys come from | IKEv2, with the SIM check carried in **[EAP-AKA](../wiki/glossary.md#eap-aka)** | The SIM check during IMS registration, carried in SIP |

Both are the [same SIM check](../wiki/sim/index.md), using the [Ki](../wiki/glossary.md#ki) and [OPc](../wiki/glossary.md#opc) on the eSIM and in your database.

**Why two?** They protect different stretches, and come from different parts of the standards:

- **The tunnel** is for getting into the carrier's network. It protects the part the carrier doesn't control, someone's Wi-Fi and the internet, and ends at the ePDG.
- **The inner IPsec** is the IMS's own, the same on LTE, where there's no ePDG at all. The IMS can't know or trust how the phone reached it, so it protects SIP all the way to the P-CSCF itself. Its keys come from the IMS registration, so every SIP message on it is tied to the subscriber who registered: another device on the same network can't send SIP in someone else's name. The Wiki's [Links, encryption and roaming](../wiki/core/links.md#why-volte-has-ipsec-of-its-own) shows the rest.

Over Wi-Fi, the two overlap on the first stretch. So the inner layer is agreed during registration: a phone or network can leave it out, and it may only check SIP without encrypting it.

## Ways to run it

A carrier runs the ePDG and the IMS as many separate servers. [easyims](https://github.com/cyyself/easyims) is all of them in one program, written for labs like this one. It can be the ePDG itself, or leave that to [strongSwan](https://strongswan.org/); and it can keep the SIMs itself, or use a core network, Open5GS. That makes four ways:

=== "easyims alone"

    ```mermaid
    flowchart LR
        P[Phone] -- "Wi-Fi: IPsec tunnel" --> E
        subgraph easyims
            E[ePDG] --> I[IMS]
            E --> D[(SIMs<br>IMSI, Ki, OPc)]
            I --> D
        end
    ```

    easyims keeps the SIMs itself, and does everything else in one program: one download, one command to start.

=== "easyims and Open5GS"

    ```mermaid
    flowchart TD
        P[Phone] -- "IPsec tunnel, over Wi-Fi" --> E["easyims<br>the ePDG"]
        E -- "SIM check" --> H[HSS]
        E -- "address" --> S[SMF]
        E -- "the phone's packets" --> U[UPF]
        H --> M[("MongoDB<br>IMSI, Ki, OPc")]
        S -. "controls" .-> U
        U -- "ims network" --> I["easyims<br>the IMS"]
        I -- "calls" --> PC[PCRF]
    ```

    [Open5GS](https://open5gs.org/), a core network for LTE and 5G, keeps the SIMs. easyims gets every SIM check from its [HSS](../wiki/glossary.md#hss), and every phone's address from its [SMF](../wiki/glossary.md#smf), as a carrier's ePDG would:

    | Open5GS program | Job |
    |---|---|
    | **HSS** (Home Subscriber Server) | The subscriber database: each SIM's [IMSI](../wiki/glossary.md#imsi), Ki and OPc, kept in MongoDB |
    | **SMF** (Session Management Function) | Gives each phone its address |
    | **[UPF](../wiki/glossary.md#upf)** (User Plane Function) | Carries the phones' data |
    | **[PCRF](../wiki/glossary.md#pcrf)** (Policy and Charging Rules Function) | Reserves capacity for calls on LTE |

    [Add Open5GS](open5gs.md) says more about each.

=== "strongSwan and easyims"

    ```mermaid
    flowchart TD
        P[Phone] -- "Wi-Fi: IPsec tunnel" --> SW["strongSwan<br>the ePDG"]
        SW -- "RADIUS: EAP-AKA" --> R
        subgraph easyims
            R[RADIUS server] --> D[(SIMs<br>IMSI, Ki, OPc)]
            I[IMS] --> D
        end
        SW -- "the phone's packets" --> I
    ```

    [strongSwan](https://strongswan.org/), the usual open-source IPsec server, ends the phones' tunnels. It doesn't know SIMs, so it asks easyims to check each one over [RADIUS](../wiki/glossary.md#radius), and gives the phone the address easyims chose. easyims keeps the SIMs and runs the IMS.

=== "strongSwan, easyims and Open5GS"

    ```mermaid
    flowchart TD
        P[Phone] -- "IPsec tunnel, over Wi-Fi" --> SW["strongSwan<br>the ePDG, in its own<br>network namespace"]
        SW -- "RADIUS: SIM check" --> X["easyims"]
        SW -- "the phone's packets" --> X
        X -- "SWx: SIM check" --> H[HSS]
        X -- "S2b: address" --> S[SMF]
        X -- "S2b: packets" --> U[UPF]
        H --> M[("MongoDB<br>IMSI, Ki, OPc")]
        S -. "controls" .-> U
        U -- "ims network" --> I["easyims<br>the IMS"]
        I -- "Rx: calls" --> PC[PCRF]
    ```

    As above, but easyims gets each SIM check from the HSS and each address from the SMF, and carries the phone's packets from strongSwan to the UPF over S2b. strongSwan runs in a network namespace of its own: when a phone moves to LTE, its leftover IPsec rules would otherwise block the phone's LTE traffic.

**This guide builds the first two**, with easyims as the ePDG: one program fewer to set up. If you already run strongSwan, or want to, easyims's [strongSwan guide](https://github.com/cyyself/easyims/blob/master/docs/strongswan.md) shows its settings for both. That mode has only been tested with a simulated RADIUS client.

| | Without Open5GS | With Open5GS |
|---|---|---|
| Wi-Fi Calling, calls and texts (Part 1) | ✅ | ✅ |
| [Wi-Fi with your SIM](../wifi/index.md) (Part 2) | ✅ | ✅ |
| [LTE, VoLTE, and moving between LTE and Wi-Fi](../lte/index.md) (Part 3) | ❌ | ✅ |
| Setup | Minutes | About an hour, mostly building Open5GS |

If you're not sure, start **without Open5GS**: you can add it later, keeping your SIMs, as [Part 3](../lte/2-core.md#if-you-started-without-open5gs) shows. The chapters show both ways where they differ.

## What you need

- **A server** running Debian or Ubuntu, 64-bit, with root access. With Open5GS, use a dedicated machine or VM, because the guide changes its network settings.
- **Two phones** with eSIM support, unlocked. These have worked on our lab network:

    | Phone | Result |
    |---|---|
    | iPhone (tested on iOS 27) | Works |
    | Xiaomi | Works, after a dialer code in [chapter 3](3-easyims.md#connect-a-phone) |
    | Other Android phones | May vary: some hide Wi-Fi Calling for carriers they don't know |

- **Wi-Fi with IPv6**, for the DNS service in chapter 2, or a router whose DNS you can change.

Where you put the server decides who can connect:

| Server location | Phones can connect from |
|---|---|
| Your home network | That network only |
| A cloud server with a public IPv4 address | Any Wi-Fi with IPv6, setting DNS on the phone; or any Wi-Fi whose router's DNS you control |

[Part 3](../lte/index.md) needs the server on the same network as the base station, so a home server is the better choice if you plan to add LTE.

[Next: set up the server](0-core.md){ .md-button .md-button--primary }
