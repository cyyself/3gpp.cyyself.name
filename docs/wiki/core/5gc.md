# 5G core (5GC)

Standalone 5G's core network is called the **5GC** (5G Core). The [overview](index.md) compares it with LTE's.

```mermaid
flowchart TD
    P[Phone] --- G[gNB]
    G -- control --> AMF
    G == data ==> UPF
    UPF ==> I((Internet<br>or IMS))
    subgraph CP["Control functions: HTTP/2, found through the NRF"]
        AMF --- SMF
        AMF --- AUSF
        AUSF --- UDM
        SMF --- UDM
        UDM --- UDR[(UDR)]
        SMF --- PCF
        PCF --- UDR
        NRF["NRF: directory<br>for all of them"]
    end
    SMF -. controls .- UPF
```

## Main functions

| Name | Full name | What it does | In Open5GS |
|---|---|---|---|
| **AMF** | Access and Mobility Management Function | Logs phones in and tracks where they are, like the MME | `open5gs-amfd` |
| **SMF** | Session Management Function | Gives each phone its IP address, sets up its data connections, and tells the UPF where to send data | `open5gs-smfd` |
| **UPF** | User Plane Function | Carries phones' data to the internet or the IMS | `open5gs-upfd` |
| **AUSF** | Authentication Server Function | Runs the home carrier's side of the SIM check | `open5gs-ausfd` |
| **UDM** | Unified Data Management | Makes the SIM challenges, reveals hidden IMSIs, and manages subscriber data | `open5gs-udmd` |
| **UDR** | Unified Data Repository | The database behind the UDM and PCF | `open5gs-udrd` |
| **PCF** | Policy Control Function | Decides which traffic gets priority, like the PCRF | `open5gs-pcfd` |
| **NRF** | Network Repository Function | A directory the other functions use to find each other | `open5gs-nrfd` |
| **NSSF** | Network Slice Selection Function | Picks a **slice**, a virtual network with its own rules, for each phone | `open5gs-nssfd` |
| **BSF** | Binding Support Function | Remembers which PCF handles each phone's connection | `open5gs-bsfd` |
| **SCP** | Service Communication Proxy | Passes messages between functions | `open5gs-scpd` |
| **SEPP** | Security Edge Protection Proxy | Protects messages between carriers when phones roam | `open5gs-seppd` |

!!! warning "Two meanings of AMF"
    The **AMF** here is a program. The [AMF value on the SIM page](../sim/index.md#two-more-values-youll-meet), usually `8000`, is the Authentication Management Field, and is unrelated.

## Supporting functions

| Name | Full name | What it does |
|---|---|---|
| **N3IWF** | Non-3GPP Interworking Function | Lets phones in over any Wi-Fi, like the ePDG |
| **TNGF** | Trusted Non-3GPP Gateway Function | Lets phones in over the carrier's own Wi-Fi |
| **W-AGF** | Wireline Access Gateway Function | Connects home broadband to the 5G core |
| **SMSF** | Short Message Service Function | Carries text messages over 5G's signaling, when the IMS doesn't |
| **5G-EIR** | 5G Equipment Identity Register | Blocks stolen phones by their serial number |
| **CHF** | Charging Function | Counts usage for bills |
| **NEF** | Network Exposure Function | Lets outside apps use the network safely |
| **AF** | Application Function | An app that asks the network for something. For calls, it's the IMS's [P-CSCF](../glossary.md#p-cscf). |
| **LMF, GMLC** | Location Management Function, Gateway Mobile Location Center | Find a phone's position |
| **NWDAF** | Network Data Analytics Function | Studies how the network is used, for example to predict overload |
| **UDSF** | Unstructured Data Storage Function | Lets other functions save their state, so they can recover from a crash |
| **UCMF** | UE Radio Capability Management Function | Remembers what each phone model's radio can do |
| **NSSAAF** | Network Slice-Specific Authentication and Authorization Function | Runs an extra login for slices that need one |
| **NSACF** | Network Slice Admission Control Function | Limits how many phones can use a slice |
| **EASDF** | Edge Application Server Discovery Function | Points phones to the nearest copy of an app |
| **MB-SMF, MB-UPF** | Multicast/Broadcast SMF and UPF | Send the same data to many phones at once |

The 5G standards keep growing, so you may come across newer names. Most are optional.
