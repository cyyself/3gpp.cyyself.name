# Certificates and authentication

This page shows how an eUICC and an SM-DP+ come to trust each other: the certificates behind both, and the exchange in which each proves itself.

## The certificates

Everything rests on one **certificate issuer** (CI), the root that both sides trust:

```mermaid
flowchart TD
    CI[CI: the root] --> EUM[EUM: the chip maker]
    EUM --> EU["eUICC certificate<br>names the EID"]
    CI --> DPa["SM-DP+: DPauth<br>proves who it is"]
    CI --> DPb["SM-DP+: DPpb<br>signs profile packages"]
    CI --> TLS["SM-DP+: TLS<br>for HTTPS"]
    CI --> DS["SM-DS: DSauth, TLS"]
```

- The chip maker (**EUM**, eUICC Manufacturer) gets a certificate from the CI, and signs a certificate for each eUICC it makes. The eUICC keeps that certificate and its private key, which never leaves the chip.
- The SM-DP+ has one key for **authentication** (DPauth), one for **profile binding** (DPpb), and one for **TLS**.
- The eUICC knows the CI's public key, so it can check any SM-DP+. The SM-DP+ knows it too, so it can check any eUICC.

For real phones, the CI is the GSMA's, and certificates cost money and an audit. For tests, the GSMA publishes the **[SGP.26](../glossary.md#sgp26)** test CI, keys included, which is why [test eUICCs](../../esim/index.md#why-you-cant-just-run-an-sm-dp-for-your-phone) accept anyone's SM-DP+.

### More than one CI: China

The GSMA's CI isn't the only one. An eUICC can trust several CIs, and eUICCs in phones sold in China trust two: the GSMA's, and one run by **CAICT** (China Academy of Information and Communications Technology), through its lab CTTL. Chinese carriers' SM-DP+ servers have certificates from CAICT's CI. You can see one:

```sh
curl -vk https://ESIM.YHDZD.CHINAMOBILE.COM:8002 2>&1 | grep -E 'subject:|issuer:'
```

```
*  subject: C=CN; OU=eSIM Project Department; O=CMCC; CN=esim.yhdzd.chinamobile.com
*  issuer: C=CN; ST=BEIJING; L=BEIJING; OU=CTTL; O=CAICT; CN=Taier eSIM Root CA - NISTP256
```

That's China Mobile's SM-DP+, with a certificate from CAICT's **Taier eSIM Root CA**. Only eUICCs that trust that CI accept it. The certificate still follows the GSMA's rules: it carries the GSMA's policy for an SM-DP+'s TLS certificate (`2.23.146.1.2.1.3`). To see the whole certificate:

```sh
echo | openssl s_client -connect esim.yhdzd.chinamobile.com:8002 2>/dev/null | openssl x509 -noout -text
```

So which SM-DP+ an eUICC accepts depends on which CIs it was made to trust: GSMA, CAICT, [SGP.26](https://www.gsma.com/solutions-and-impact/technologies/esim/wp-content/uploads/2025/01/SGP.26-3.0.2.pdf) test, or any other a chip maker added.

## Mutual authentication

Each side sends a fresh random **challenge**, and the other signs it. A recorded answer is useless later.

```mermaid
sequenceDiagram
    participant E as eUICC
    participant L as LPA
    participant D as SM-DP+
    L->>E: GetEUICCChallenge
    E-->>L: euiccChallenge
    L->>D: InitiateAuthentication
    D-->>L: serverSigned1, CERT.DPauth
    L->>E: AuthenticateServer
    Note over E: The SM-DP+ is genuine
    E-->>L: euiccSigned1, CERT.EUICC, CERT.EUM
    L->>D: AuthenticateClient
    Note over D: The eUICC is genuine.<br>Find its profile
    D-->>L: smdpSigned2, CERT.DPpb
```

| Step | What's in it | Who checks what |
|---|---|---|
| **euiccChallenge** | 16 random bytes from the eUICC | |
| **InitiateAuthentication** | The challenge, and which CIs the eUICC trusts. Sent over HTTPS: the LPA checks the SM-DP+'s TLS certificate | |
| **serverSigned1** | The eUICC's challenge, the SM-DP+'s own challenge (serverChallenge) and its address, signed with its DPauth key | |
| **AuthenticateServer** | serverSigned1, its signature, CERT.DPauth, and the matching ID: the code in the activation code that names which profile to fetch | The eUICC checks CERT.DPauth up to the CI, the signature, and that its own challenge is inside: the server is genuine, and answering now |
| **euiccSigned1** | The serverChallenge, the eUICC's details (EUICCInfo2) and the matching ID, signed with the eUICC's private key | |
| **AuthenticateClient** | euiccSigned1, its signature, CERT.EUICC and CERT.EUM | The SM-DP+ checks CERT.EUICC through the EUM up to the CI, the signature, and its own challenge: the eUICC is genuine, and answering now. It finds the profile by its matching ID, or by the EID for a default SM-DP+, and checks the EID if the order named one |
| **smdpSigned2** | The go-ahead for the download, signed with the DPpb key | The eUICC checks it in the next step |

After this, each knows the other is genuine, and the SM-DP+ knows the **EID** it's talking to: the profile can be made for that chip only.
