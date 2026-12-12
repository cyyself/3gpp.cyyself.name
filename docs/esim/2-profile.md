# 2. Download a profile

**Goal:** your test [eUICC](../wiki/glossary.md#euicc) holds an eSIM with your lab SIM's values, and the phone registers with it.

```mermaid
flowchart TD
    A["easyims<br>the SIM's values"] --> B["freersp test page<br>makes the profile"]
    B --> C["Activation code<br>LPA:1$…"]
    C --> D["lpac or NekokoLPA2<br>downloads it"]
    D --> E["eUICC<br>enable it"]
    E --> F["Phone<br>uses it"]
```

## Choose the SIM

Use a lab SIM, as in [Part 1](../vowifi/1-esim.md#make-the-sims): its values are already on your server. Make a new one for this eUICC, for example `1005`:

```sh
easyims -c /etc/easyims/easyims.toml sim add 1005
easyims -c /etc/easyims/easyims.toml sim show 1005 --json | o5gs-sub add -    # with Open5GS
```

## Make the profile

[freersp](https://github.com/cyyself/freersp)'s **test eSIM page**, <https://rsp.cyyself.name/demo>, makes a profile for a test eUICC, with no account:

1. Enter the SIM's **[ICCID](../wiki/glossary.md#iccid)**, **[IMSI](../wiki/glossary.md#imsi)**, **[Ki](../wiki/glossary.md#ki)** and **[OPc](../wiki/glossary.md#opc)**. The IMSI must start with `001`.
2. Make the profile. The page shows its **activation code**, starting with `LPA:1$`.

The profile is built from a test profile template, with your values, and an [ISIM](../wiki/glossary.md#isim) whose identities come from the IMSI, as easyims expects.

!!! warning "The page holds your keys for a day"
    The site stores the profile, encrypted, until it's downloaded or a day has passed, then deletes it. Use lab SIMs only. For keys that never leave your hands, run freersp yourself: [chapter 3](3-smdp.md).

## Download it

=== "lpac"

    With the board's USB card reader connected:

    ```sh
    lpac profile download -a 'LPA:1$…'      # the activation code from the page
    lpac profile list
    lpac profile enable ICCID               # the ICCID that profile list shows
    lpac notification process -a -r         # tells the SM-DP+ it's installed and enabled
    ```

=== "NekokoLPA2"

    Connect to the board over Bluetooth, choose **Download**, and scan or paste the activation code. Then enable the new profile.

The page follows the download, and shows when the eUICC has installed it.

## Use it

Put the board's SIM extender in the phone, as in [chapter 1](1-euicc.md#wire-it-to-a-phone). If it's already in the phone, the phone reads the new profile as soon as you enable it; if it doesn't, turn airplane mode on and off. Then connect as with any lab SIM: [Wi-Fi Calling](../vowifi/3-easyims.md#connect-a-phone), [Wi-Fi with your SIM](../wifi/setup.md#4-join-with-a-phone), or [LTE](../lte/2-core.md#attach-a-phone).

| Problem | Try |
|---|---|
| The download fails at once | `lpac chip info` must show the [EID](../wiki/glossary.md#eid). The [SM-DP+](../wiki/glossary.md#sm-dp) only accepts [SGP.26](../wiki/glossary.md#sgp26) test eUICCs. |
| The phone shows No SIM | Check the wiring and the voltage: see esp32-euicc's [troubleshooting](https://github.com/cyyself/esp32-euicc/blob/master/docs/hardware.md#troubleshooting) |
| The phone shows the profile, but the SIM check fails | The values differ from the server's. Check that OPc wasn't entered as OP. |
| easyims logs `unknown subscriber` | The profile's ISIM has another identity. Make the profile again on the page, which sets it from the IMSI. |

[Next: run your own SM-DP+](3-smdp.md){ .md-button .md-button--primary }
