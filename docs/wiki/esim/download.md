# Download and push

This page shows how a profile reaches the chip without anyone in between reading it, and how a carrier can push one to a phone with no QR code.

## Binding the profile to the chip

The profile must reach the eUICC so that nobody else, the LPA included, can read or change it. The two sides agree on a fresh key that only they know:

```mermaid
sequenceDiagram
    participant E as eUICC
    participant L as LPA
    participant D as SM-DP+
    L->>E: PrepareDownload
    Note over E: One-time key pair
    E-->>L: euiccSigned2: its public key
    L->>D: GetBoundProfilePackage
    Note over D: Its own one-time key pair.<br>Shared secret, session keys.<br>Encrypt the profile
    D-->>L: Bound Profile Package
    L->>E: LoadBoundProfilePackage
    Note over E: Same keys: decrypt,<br>install in a new ISD-P
    E-->>L: Installation Result, signed
    L->>D: HandleNotification
```

| Step | What happens |
|---|---|
| **PrepareDownload** | The eUICC checks CERT.DPpb and the signature on smdpSigned2, then makes a one-time key pair |
| **euiccSigned2** | The eUICC's one-time public key, signed |
| **GetBoundProfilePackage** | The SM-DP+ makes its own one-time key pair. With the eUICC's public key, it calculates a shared secret (Elliptic-Curve Diffie-Hellman, ECDH), and from it session keys. It encrypts the profile with them, and adds a tag that shows any change (the SCP03t protocol) |
| **LoadBoundProfilePackage** | The LPA passes the package in pieces. The eUICC makes the same shared secret and keys, decrypts, checks, and installs the profile in a new ISD-P |
| **HandleNotification** | The LPA hands the eUICC's signed result to the SM-DP+ |

- **The Bound Profile Package** starts with the SM-DP+'s one-time public key, signed with its DPpb key. The eUICC checks that signature, so only the SM-DP+ it authenticated can have made the package.
- **The key agreement** uses one-time keys on both sides: a later leak of either side's long-term key doesn't expose this profile.
- **The installation result** is signed by the eUICC, so the SM-DP+ knows the profile really is on that chip. Later notifications (enabled, disabled, deleted) go to the SM-DP+ the same way.

A **confirmation code**, when the carrier sets one, goes into PrepareDownload as a hash, which the eUICC signs inside euiccSigned2. The SM-DP+ checks it before sending the profile, so someone who only has the QR code can't download it.

## Three ways to start a download

| Way | What the LPA has | Used for |
|---|---|---|
| **Activation code** | `LPA:1$<SM-DP+ address>$<matching ID>`, usually as a QR code | Most eSIMs, such as in Part 1 and Part 4 |
| **Default SM-DP+** | An SM-DP+ address stored on the eUICC or given by the device maker | Profiles that a carrier prepared for that EID |
| **SM-DS** | Nothing: it asks the SM-DS | Push, below |

## How push works

With push, the carrier only needs the phone's **EID**: there's no QR code to send or scan.

```mermaid
sequenceDiagram
    participant D as SM-DP+
    participant S as SM-DS
    participant P as Phone: LPA, eUICC
    Note over D: The carrier ordered<br>a profile for an EID
    D->>S: RegisterEvent: EID, its address, event ID
    P->>S: Mutual authentication
    S-->>P: Events for this EID
    P->>D: Download: matching ID = event ID
    D-->>P: The profile, as above
```

1. The **SM-DP+** registers an **event** at the SM-DS: the EID, its own address, and an event ID.
2. The **LPA** asks the SM-DS: at start-up, now and then, or when you tap "check for eSIM". It finds the SM-DS's address on the eUICC: every eUICC knows a **root SM-DS**, such as the GSMA's `lpa.ds.gsma.com`.
3. The eUICC and the SM-DS authenticate each other, as in a download: the eUICC checks the SM-DS before it shows its EID, and the SM-DS checks the eUICC before it gives the LPA that EID's events, over HTTPS.
4. The LPA downloads from the SM-DP+ in the event, as with an activation code. The user still confirms it.

Carriers use push when you add a line in their app, or move an eSIM to a new phone. [freersp](https://github.com/cyyself/freersp) has a built-in SM-DS: `freersp order push` announces a profile to an EID, and `lpac profile discovery` finds it.

## After installation

The LPA manages profiles on the eUICC directly, over ES10 (its ES10c part): list, enable, disable, delete, and change a profile's nickname. These steps happen on the chip without asking a server first; after enabling, disabling or deleting, the LPA sends the SM-DP+ a signed notification. Usually only one profile is enabled at a time, and the phone sees whichever is.

## See also

- [SIMs](../sim/index.md): what the card itself does
- [Part 4](../../esim/index.md): your own eUICC and SM-DP+
