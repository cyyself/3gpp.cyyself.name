# Glossary

For more on the parts of a core network, see [Core network from 4G to 5G](core/index.md).

| Term | Meaning |
|---|---|
| <span id="activation-code"></span>**Activation code** | What an eSIM QR code holds: `LPA:1$`, the SM-DP+'s address, `$`, and a matching ID for one profile |
| <span id="aid"></span>**AID** | Application ID: the number a phone uses to open an application on a SIM, such as the USIM |
| <span id="aka"></span>**AKA** | Authentication and Key Agreement: the [SIM check](sim/index.md) |
| <span id="apdu"></span>**APDU** | Application Protocol Data Unit: a command the phone sends to the SIM, such as `READ BINARY` or `AUTHENTICATE` |
| <span id="apn"></span>**APN** | Access Point Name: the name of one of a phone's data connections, such as `internet` or `ims` |
| <span id="atr"></span>**ATR** | Answer To Reset: the bytes a SIM sends first, saying how it wants to talk. [More](sim/physical.md#reset-and-the-atr) |
| <span id="autn"></span><span id="rand"></span><span id="res"></span>**AUTN, RAND, RES** | The carrier's proof, its random challenge, and the SIM's answer |
| <span id="bearer"></span>**Bearer** | A channel for a phone's data between it and the core, with its own QCI. A VoLTE call gets one for its sound. |
| <span id="ck"></span><span id="ik"></span>**CK, IK** | Cipher Key and Integrity Key: the keys both sides get from a SIM check |
| <span id="cscf"></span>**CSCF** | Call Session Control Function: a SIP server in the IMS: see P-CSCF, I-CSCF, S-CSCF. easyims plays all three |
| <span id="cx"></span>**Cx** | How the IMS talks to the HSS, using the Diameter protocol |
| <span id="diameter"></span>**Diameter** | The protocol the core network's parts use to ask each other about subscribers and policy, such as the HSS, the PCRF and easyims |
| <span id="eap"></span>**EAP** | Extensible Authentication Protocol: a general way to carry a login. EAP-SIM, EAP-AKA and EAP-AKA′ carry the SIM check. [More](sim/generations.md#eap-the-sim-check-over-wi-fi) |
| <span id="eap-aka"></span><span id="eap-aka-prime"></span>**EAP-AKA, EAP-AKA′** | The SIM check used when opening a Wi-Fi Calling tunnel, and when joining Wi-Fi with a SIM. EAP-AKA′ is a newer version, and EAP-SIM an older one. [See how they differ](sim/generations.md#eap-the-sim-check-over-wi-fi). |
| <span id="eap-sim"></span>**EAP-SIM** | GSM's SIM check, carried in EAP. Weaker than EAP-AKA |
| <span id="earfcn"></span>**EARFCN** | The number that sets an LTE cell's frequency |
| <span id="eid"></span>**EID** | An eUICC's serial number, 32 digits |
| <span id="enb"></span><span id="gnb"></span>**eNodeB, gNodeB** | An LTE base station, often shortened to eNB. **e** is for *evolved*: LTE's radio is called Evolved UTRA, the next step after 3G's UTRA. **NodeB** is 3G's name for a base station: a working name in the 3G standards that stuck, the **B** usually read as *base station*. 5G's is a **gNodeB** (gNB), **g** for *next generation* |
| <span id="epdg"></span>**ePDG** | Evolved Packet Data Gateway: the server that ends a phone's Wi-Fi Calling tunnel |
| <span id="e-rab"></span>**E-RAB** | A bearer's part between the phone and the core, through the eNodeB |
| <span id="euicc"></span>**eUICC** | Embedded UICC: the chip that holds eSIM profiles |
| <span id="gtp"></span><span id="gtp-u"></span><span id="gtp-c"></span>**GTP, GTP-C, GTP-U** | GPRS Tunnelling Protocol: GTP-C sets up the core's sessions, GTP-U carries the phones' data. GTP-U runs on UDP port 2152 |
| <span id="guti"></span>**GUTI** | A temporary name an LTE network gives a phone, so it can avoid sending its IMSI |
| <span id="gx"></span><span id="rx"></span>**Gx, Rx** | Diameter interfaces of the PCRF: Gx to the PGW (the SMF in Open5GS), which applies its rules; Rx to the IMS, which asks for capacity for calls |
| <span id="handover-indication"></span>**Handover Indication** | A flag in a GTP request that says a connection is moving from another access, such as from Wi-Fi to LTE, and should keep its address |
| <span id="hplmn"></span>**HPLMN** | The SIM's home network, written as its MCC and MNC |
| <span id="hss"></span>**HSS** | Home Subscriber Server: the carrier's database of SIMs |
| <span id="iccid"></span>**ICCID** | A SIM's serial number |
| <span id="ikev2"></span>**IKEv2** | The protocol that sets up an IPsec tunnel |
| <span id="ims"></span>**IMS** | IP Multimedia Subsystem: the carrier's phone system for calls over IP |
| <span id="imsi"></span>**IMSI** | The subscriber's identity: MCC, MNC and a subscriber number |
| <span id="ipsec"></span>**IPsec** | Encryption and tamper detection for IP packets between two machines. Wi-Fi Calling uses it for the tunnel to the ePDG, and again for SIP to the P-CSCF |
| <span id="isd-p"></span><span id="isd-r"></span>**ISD-P, ISD-R** | On an eUICC, the sealed slot that holds one profile, and the master slot that manages them |
| <span id="isim"></span>**ISIM** | An optional SIM application with a separate identity for calls. [Not needed here](sim/card.md#do-you-need-an-isim). |
| <span id="ki"></span>**Ki** | A SIM's secret key, also called K |
| <span id="lpa"></span>**LPA** | Local Profile Assistant: the part of a phone that downloads eSIM profiles |
| <span id="mcc"></span><span id="mnc"></span><span id="plmn"></span>**MCC, MNC, PLMN** | The country and network codes that identify a carrier. Together they're the **PLMN**. 001/01 is for testing. |
| <span id="milenage"></span>**Milenage** | The standard algorithm SIMs use to answer a challenge |
| <span id="mme"></span>**MME** | Mobility Management Entity: logs phones in over LTE and tracks where they are. [More](core/epc.md#lte-core-epc) |
| <span id="msisdn"></span>**MSISDN** | A phone number |
| <span id="mtu"></span>**MTU** | Maximum Transmission Unit: the largest packet a link carries without splitting it |
| <span id="nai"></span><span id="realm"></span>**NAI, realm** | Network Access Identifier: the login name a phone sends in IKEv2 or EAP, such as `0001010123456789@nai.epc.mnc001.mcc001.3gppnetwork.org`: a `0` for EAP-AKA, then the 15-digit IMSI. The part after `@` is the realm, the home network: `nai.epc…` for a Wi-Fi Calling tunnel, `wlan…` for joining Wi-Fi with the SIM |
| <span id="nat"></span>**NAT** | Network Address Translation: lets many devices share one address to reach the internet |
| <span id="op"></span><span id="opc"></span>**OP, OPc** | A carrier-wide secret (OP), and the per-SIM value made from it and Ki (OPc). This guide makes a random OPc for each SIM, with no OP. |
| <span id="pcc-rule"></span><span id="pcc"></span>**PCC rule** | A PCRF rule for a kind of traffic, such as QCI 1 for call sound |
| <span id="pci"></span>**PCI** | Physical Cell ID: a number from 0 to 503 that phones use to tell nearby cells apart |
| <span id="pcrf"></span>**PCRF** | Policy and Charging Rules Function: decides which traffic gets priority, and sets up bearers for calls. [More](core/epc.md#lte-core-epc) |
| <span id="p-cscf"></span><span id="i-cscf"></span><span id="s-cscf"></span>**P-CSCF, I-CSCF, S-CSCF** | The IMS's SIP servers: the P-CSCF (Proxy) is the front door phones talk to, the I-CSCF (Interrogating) finds which S-CSCF serves a number, and the S-CSCF (Serving) registers phones and routes calls |
| <span id="pdn-connection"></span><span id="pdn"></span>**PDN connection** | An LTE data connection to one APN, with its own address. 5G calls it a PDU session |
| <span id="pfcp"></span>**PFCP** | Packet Forwarding Control Protocol: how the SMF (or PGW-C) controls the UPF (or PGW-U), and how the SGW-C controls the SGW-U |
| <span id="pgw"></span><span id="pgw-c"></span><span id="pgw-u"></span>**PGW, PGW-C, PGW-U** | Packet Data Network Gateway: gives each LTE phone its address, and connects its data to the internet or the IMS. Split into PGW-C (control) and PGW-U (user plane); in Open5GS, the SMF and the UPF do its job |
| <span id="pin"></span><span id="puk"></span>**PIN, PUK** | The code that unlocks a SIM, and the code that unblocks it after 3 wrong PINs. [See more](sim/card.md#pin-and-puk). |
| <span id="pps"></span>**PPS** | Protocol and Parameter Selection: how a phone and a SIM agree to talk faster after the ATR |
| <span id="profile"></span>**Profile** | One eSIM: a file of SIM files and keys, downloaded onto an eUICC |
| <span id="qci"></span>**QCI** | QoS Class Identifier: a bearer's class. 1 is call sound, 2 call video, 5 IMS signaling, 9 everything else. |
| <span id="radius"></span>**RADIUS** | The protocol an access point uses to ask a server whether to let a device in |
| <span id="rsp"></span>**RSP** | Remote SIM Provisioning: how an eUICC downloads profiles from an SM-DP+, set out by the GSMA in [SGP.22](https://www.gsma.com/esim/wp-content/uploads/2023/12/SGP.22-v3.1.pdf) |
| <span id="s1"></span><span id="s1-mme"></span><span id="s1-u"></span>**S1, S1-MME, S1-U** | The link between an eNodeB and the core: S1-MME (SCTP port 36412) for control, S1-U (GTP-U) for data |
| <span id="s2b"></span>**S2b** | The link between an ePDG and the core's gateway (the SMF, as PGW), over GTP: how a Wi-Fi Calling phone gets its address |
| <span id="sctp"></span>**SCTP** | Stream Control Transmission Protocol: a transport like TCP, used between the eNodeB and the MME |
| <span id="sgp26"></span>**[SGP.26](https://www.gsma.com/solutions-and-impact/technologies/esim/wp-content/uploads/2025/01/SGP.26-3.0.2.pdf)** | The GSMA's test certificates for RSP. Their keys are public, so test eUICCs that trust them accept any SM-DP+ that uses them. |
| <span id="sgw"></span><span id="sgw-c"></span><span id="sgw-u"></span>**SGW, SGW-C, SGW-U** | Serving Gateway: carries the phones' data between the eNodeB and the PGW (the UPF in Open5GS). Split into SGW-C (control) and SGW-U (user plane) |
| <span id="sip"></span>**SIP** | The protocol for setting up calls |
| <span id="sm-dp"></span>**SM-DP+** | Subscription Manager Data Preparation: the server a phone downloads its eSIM from |
| <span id="sm-ds"></span>**SM-DS** | Subscription Manager Discovery Server: tells an eUICC that an SM-DP+ has a profile for it, for push. [More](esim/download.md#how-push-works) |
| <span id="smf"></span>**SMF** | Session Management Function: gives each phone its address and sets up its data connections. In Open5GS, it's also LTE's PGW-C |
| <span id="sqn"></span>**SQN** | The counter that stops old challenges from being replayed |
| <span id="supi"></span><span id="suci"></span>**SUPI, SUCI** | Subscription Permanent Identifier and Subscription Concealed Identifier: 5G's subscriber identity, usually an IMSI, and its hidden form. The SUCI encrypts the subscriber number with the home carrier's public key, and leaves the MCC and MNC readable, for routing |
| <span id="swx"></span>**SWx** | The Diameter interface between a carrier's AAA server and the HSS, for SIM challenges. easyims is both an ePDG and an AAA server, so it speaks SWx itself |
| <span id="t0"></span>**T=0** | The byte-by-byte protocol a phone and a SIM use. [More](sim/physical.md#t0-how-a-command-travels) |
| <span id="tac"></span>**TAC** | Tracking Area Code: a group of cells. The eNodeB and the MME must agree on it. |
| <span id="uicc"></span>**UICC** | Universal Integrated Circuit Card: the smart card itself, which holds the SIM applications. An eUICC is one that takes downloaded profiles |
| <span id="upf"></span>**UPF** | User Plane Function: carries the phones' data to the internet or the IMS. In Open5GS, it's also LTE's PGW-U |
| <span id="usim"></span>**USIM** | The SIM application for 3G, LTE, 5G and Wi-Fi. [See more](sim/card.md#files-and-applications). |
| <span id="volte"></span>**VoLTE** | Voice over LTE: calls through the IMS over LTE |
| <span id="vowifi"></span>**VoWiFi** | Voice over Wi-Fi: the technical name for Wi-Fi Calling |
| <span id="wpa2-enterprise"></span>**WPA2-Enterprise, WPA3-Enterprise** | Wi-Fi where each device logs in with its own identity, checked by a RADIUS server, instead of a shared password. WPA3 adds protected management frames and stronger key derivation |
