# Security

Wi-Fi Calling encrypts everything between the phone and the ePDG, and checks the SIM with the same [SIM check](../sim/index.md) as LTE. But researchers have found real weaknesses, in the standards and in carriers' networks.

## An attacker on the Wi-Fi can learn the IMSI

The IMSI identifies a subscriber for life, so whoever learns it can track the phone. Two steps can give it away:

- **Opening the tunnel.** In [IKEv2](../glossary.md#ikev2), the phone sends its identity, built from the IMSI, in its second message. That message is encrypted, but with a key it has just agreed with whoever answered, before that server has proven it's the carrier's ePDG: its certificate, and the [EAP-AKA](../glossary.md#eap-aka) check, only come in the reply. An attacker who controls the Wi-Fi can answer the ePDG's name in DNS, play the ePDG for one exchange, read the IMSI, and hang up.
- **Joining Wi-Fi with the SIM.** With EAP-SIM or EAP-AKA, as in [Part 2](../../wifi/index.md), the phone sends its identity in the clear, before any check. A fake access point with the carrier's network name collects it.

```mermaid
sequenceDiagram
    participant P as Phone
    participant A as Attacker's Wi-Fi
    P->>A: DNS: where is the ePDG?
    A-->>P: Here: the attacker
    P->>A: IKE_SA_INIT: agree on a key
    A-->>P: Agreed
    P->>A: IKE_AUTH: my identity, 0001010123456789@nai.epc…
    Note over A: Decrypts it with the key<br>it just agreed: the IMSI
    A--xP: Hangs up
```

Piers O'Hanlon, Ravishankar Borgaonkar and Lucca Hirschi showed both, with phones of the day, in [*Mobile subscriber WiFi privacy*](https://www.ieee-security.org/TC/SPW2017/MoST/proceedings/OHanlon_MoST17.pdf) (IEEE Security and Privacy Workshops, MoST 2017), after their talk [*WiFi-Based IMSI Catcher*](https://www.blackhat.com/docs/eu-16/materials/eu-16-OHanlon-WiFi-IMSI-Catcher.pdf) at Black Hat Europe 2016. It tracks phones; it doesn't let the attacker listen to calls.

**What protects against it:**

- **Temporary identities:** after a first check, the server gives the phone a pseudonym to use next time, instead of the IMSI. Phone makers added support after the research; Apple, for example, in iOS 10.
- **An encrypted IMSI:** the phone encrypts its IMSI with a public key the carrier gave it. Phones added this later for Wi-Fi logins, and 5G made it standard, as the SUCI.
- **An anonymous identity first:** the phone sends a name without its IMSI in IKEv2, checks the ePDG's certificate in the reply, and only then sends its IMSI, inside EAP-AKA.

**This lab uses none of them**: your phones send their lab IMSIs as they are. That's one more reason to use lab SIMs only.

## The key exchange is only as strong as its settings

The tunnel's keys come from a Diffie-Hellman exchange. Gabriel Gegenhuber and others measured real carriers and phones in [*Diffie-Hellman Picture Show: Key Exchange Stories from Commercial VoWiFi Deployments*](https://www.usenix.org/conference/usenixsecurity24/presentation/gegenhuber) (USENIX Security 2024). They found ePDGs still accepting weak 768-bit groups, a phone chipset that could be pushed into weaker settings, and 13 carriers, with about 140 million subscribers, sharing one fixed pool of ten Diffie-Hellman private keys instead of making fresh ones: anyone with those keys could decrypt their tunnels.

## Inside the phone

Sreepriya Chalakkal's [*Practical Attacks on VoLTE and VoWiFi*](https://static.ernw.de/whitepaper/ERNW_Whitepaper_60_Practical_Attacks_On_VoLTE_And_VoWiFi_v1.0.pdf) (ERNW whitepaper 60, 2017) looked from a rooted phone. It read the IMSI, IMEI, location and IMS address from the phone's own traffic, captured the inner IPsec keys, CK and IK, as the SIM handed them to the phone, with a [SIMtrace](https://osmocom.org/projects/simtrace2) sniffer between the two, and sent SIP with forged headers that carriers' IMS accepted.

## More reading

- [*The Untold Secrets of Operational Wi-Fi Calling Services: Vulnerabilities, Attacks, and Countermeasures*](https://arxiv.org/abs/1811.11274): weaknesses in carriers' Wi-Fi Calling services.
- [*Call Me Maybe: Eavesdropping Encrypted LTE Calls With ReVoLTE*](https://www.usenix.org/conference/usenixsecurity20/presentation/rupprecht) (USENIX Security 2020): the VoLTE side. Some base stations reused the radio encryption's keystream, so a recorded call could be decrypted.

## See also

- [Part 3: LTE and VoLTE](../../lte/index.md)
- [Core network functions](../core/index.md)
