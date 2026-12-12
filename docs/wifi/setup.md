# Set it up

**Goal:** your phones join the Wi-Fi network "Carrier Lab" with their SIM, and Wi-Fi Calling comes up on it.

The examples use a server at `192.168.1.10` and an OpenWrt router at `192.168.1.1`.

<!-- REVIEW: easyims Wi-Fi login has been tested only with a simulated RADIUS client; confirm with OpenWrt and a phone. -->

```mermaid
sequenceDiagram
    participant P as Phone
    participant R as OpenWrt router<br>192.168.1.1
    participant E as easyims<br>192.168.1.10
    P->>R: 1. Join, with the SIM (WPA-Enterprise)
    R->>E: 2. RADIUS, UDP 1812: check this SIM
    E-->>R: OK, and the phone's Wi-Fi key
    P->>R: 3. DNS: where is the ePDG?
    R-->>P: 192.168.1.10
    P->>E: 4. Wi-Fi Calling tunnel
```

## 1. Make easyims a RADIUS server

The router and easyims share a secret, which proves to easyims that a request comes from your router. Make one:

```sh
openssl rand -hex 24
```

Add the [RADIUS](../wiki/glossary.md#radius) server to the **end** of `/etc/easyims/easyims.toml`, with your router's address and a new random secret. Keep everything already in the file:

```sh
. /etc/carrier-lab.env
RADIUS_SECRET=$(openssl rand -hex 24)
echo "The secret, for the router: $RADIUS_SECRET"
cat >> /etc/easyims/easyims.toml <<EOF

[radius]
listen = "$SERVER_IP"              # where access points send their requests

[[radius.clients]]
address = "192.168.1.1"            # the access point, as the server sees it
secret = "$RADIUS_SECRET"
EOF
```

Run it once: a second `[radius]` section stops easyims from starting. To change a value later, edit the file.

The file now holds a secret, so make it private, and restart easyims:

```sh
chmod 600 /etc/easyims/easyims.toml
systemctl restart easyims
journalctl -u easyims -n 20
```

It should print:

```
RADIUS on 192.168.1.10, UDP ports [1812, 1813].
```

With Open5GS, it adds `No network namespace "epdg": Wi-Fi login only.` That's expected: easyims's RADIUS server can also serve a strongSwan [ePDG](../wiki/glossary.md#epdg), which this lab doesn't need, since easyims is the ePDG.

If the server has a firewall, allow **UDP ports 1812 and 1813** from the router.

## 2. Make a WPA-Enterprise network

On the OpenWrt router. Connect to it **over an Ethernet cable** first: its Wi-Fi stops while you change its software.

Its standard Wi-Fi software, `wpad-basic`, only does passwords. Replace it with the full one:

=== "OpenWrt 25 (apk)"

    ```sh
    apk update
    apk del wpad-basic-mbedtls
    apk add wpad-mbedtls
    ```

=== "OpenWrt 24 (opkg)"

    ```sh
    opkg update
    opkg remove wpad-basic-mbedtls
    opkg install wpad-mbedtls
    ```

Then start it. Wi-Fi comes back after about a minute:

```sh
/etc/init.d/wpad enable
/etc/init.d/wpad restart
```

Add the network on the first radio, with your server's address and the secret:

```sh
uci set wireless.carrierlab=wifi-iface
uci set wireless.carrierlab.device='radio0'
uci set wireless.carrierlab.mode='ap'
uci set wireless.carrierlab.network='lan'
uci set wireless.carrierlab.ssid='Carrier Lab'
uci set wireless.carrierlab.encryption='wpa3-mixed'
uci set wireless.carrierlab.auth_server='192.168.1.10'
uci set wireless.carrierlab.auth_port='1812'
uci set wireless.carrierlab.auth_secret='your secret'
uci set wireless.radio0.disabled='0'
uci commit wireless
wifi reload
```

`wpa3-mixed` offers WPA3-Enterprise to phones that support it, and WPA2-Enterprise to the rest. The SIM login is the same in both. WPA3 adds protected management frames, so nobody outside can disconnect your phones with forged messages, and derives its keys with SHA-256. If an old phone can't join, use `wpa2` instead.

In LuCI, this is Network → Wireless → Add, with Encryption *WPA2-EAP/WPA3-EAP Mixed Mode* and the RADIUS authentication server. For more radios, add the same network with `device='radio1'`.

## 3. Answer the ePDG's name

So that Wi-Fi Calling starts with no DNS setting on the phone, the router answers the ePDG's name with your server:

```sh
uci add dhcp domain
uci set dhcp.@domain[-1].name='epdg.epc.mnc001.mcc001.pub.3gppnetwork.org'
uci set dhcp.@domain[-1].ip='192.168.1.10'
uci commit dhcp
/etc/init.d/dnsmasq reload
```

In LuCI: Network → DHCP and DNS → Hostnames. Check it from the router:

```sh
nslookup epdg.epc.mnc001.mcc001.pub.3gppnetwork.org 127.0.0.1
```

## 4. Join with a phone

If you set a DNS server by hand in [Part 1](../vowifi/2-dns.md), you don't need it on this network.

=== "Android"

    1. Go to **Settings → Wi-Fi**, and tap the network in the list. If it isn't listed, tap **Add network**, type its name, `Carrier Lab`, and pick the security **WPA/WPA2/WPA3-Enterprise** (or *802.1x [EAP](../wiki/glossary.md#eap)*).
    2. EAP method: **AKA'** (or **AKA**). SIM: the **lab line**. The phone asks for nothing else: no identity, no password, no certificate.
    3. Tap **Connect**. The phone joins, and joins again by itself next time.

    <figure markdown>
    ![An Android phone's Wi-Fi settings, joining a network with the SIM: EAP method AKA', Select SIM set to the lab line, Privacy set to a randomized MAC, and a Connect button](img/android-eap-aka.jpg){ width="360" }
    <figcaption>Joining with the SIM on Android (Xiaomi HyperOS). Here the network and the lab line are both called `3gpp.cyyself.name`, not `Carrier Lab`. Other phones word it a little differently.</figcaption>
    </figure>

=== "iPhone"

    iPhones join with a SIM only through a **configuration profile**. Make one, and install it, on the next page: [iPhone Wi-Fi profile](profile.md). Then come back here to check the login.

easyims logs the login:

```
radius: 001010123456789 (MSISDN: 1001) joined Wi-Fi
```

A few seconds later, Wi-Fi Calling comes up over it:

```
ike: tunnel up for 001010123456789 (MSISDN: 1001) at 192.168.1.50:4500
ims: 1001 registered
```

## If it doesn't work

| easyims shows | Try |
|---|---|
| Nothing | The router isn't sending to easyims. Check `auth_server` and the server's firewall, and run `logread -e hostapd` on the router. |
| `ignored a request from …: wrong secret, or no Message-Authenticator` | The secrets differ, or the request came from an address that isn't the client's `address`. |
| `refused …: Wi-Fi login is off for this SIM` | Turn it on: `easyims -c /etc/easyims/easyims.toml sim set 1001 wifi=on` |
| `refused …: unknown IMSI` | easyims doesn't know the SIM, as for [Wi-Fi Calling](../vowifi/troubleshooting.md#no-tunnel). |
| `joined Wi-Fi`, but no Wi-Fi Calling | Check the [ePDG's name](#3-answer-the-epdgs-name) from a computer on the network, and that the phone's Private DNS and VPN are off. |
| The phone doesn't offer AKA | The SIM isn't selected, or the phone hides it for carriers it doesn't know. |
