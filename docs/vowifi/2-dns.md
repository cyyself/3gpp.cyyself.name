# 2. Redirect the phone

**Goal:** when the phone looks for its carrier, it finds your server.

The phone always looks up this name:

```
epdg.epc.mnc001.mcc001.pub.3gppnetwork.org
```

You don't own `3gppnetwork.org`, so you can't publish an address there. Instead, you change which DNS server the phone asks.

[Easy ePDG DNS](https://easyepdg-dns.cyyself.name/) is a free DNS service made for this. It answers that name with your server's address, and every other name normally. There's no account: your server's address is **part of the DNS server's address**.

<figure>
<svg viewBox="0 0 664 150" width="664" role="img" aria-label="The Easy ePDG DNS address, in parts: 2406:840:f990:e9d6 is the service; 0001 is 0 (answer with IPv4) and MCC 001; 0001 is MNC 01; 192.168.1.10 is your server." style="max-width:100%;height:auto;font-family:inherit">
  <rect x="10" y="20" width="200" height="44" rx="6" fill="none" stroke="currentColor" stroke-width="1.5"/>
  <text x="110.0" y="48" fill="currentColor" text-anchor="middle" font-family="ui-monospace,Menlo,monospace" font-size="15">2406:840:f990:e9d6</text>
  <line x1="110.0" y1="66" x2="110.0" y2="84" stroke="currentColor" stroke-width="1.5"/>
  <text x="110.0" y="102" fill="currentColor" text-anchor="middle" font-size="14">the service</text>
  <rect x="218" y="20" width="160" height="44" rx="6" fill="#3f51b5" opacity=".85"/>
  <text x="298.0" y="48" fill="#fff" text-anchor="middle" font-family="ui-monospace,Menlo,monospace" font-size="15">0001</text>
  <line x1="298.0" y1="66" x2="298.0" y2="84" stroke="currentColor" stroke-width="1.5"/>
  <text x="298.0" y="102" fill="currentColor" text-anchor="middle" font-size="14">0: answer with IPv4</text>
  <text x="298.0" y="120" fill="currentColor" text-anchor="middle" font-size="14">001: the MCC</text>
  <rect x="386" y="20" width="110" height="44" rx="6" fill="#3f51b5" opacity=".85"/>
  <text x="441.0" y="48" fill="#fff" text-anchor="middle" font-family="ui-monospace,Menlo,monospace" font-size="15">0001</text>
  <line x1="441.0" y1="66" x2="441.0" y2="84" stroke="currentColor" stroke-width="1.5"/>
  <text x="441.0" y="102" fill="currentColor" text-anchor="middle" font-size="14">0001: MNC 01</text>
  <rect x="504" y="20" width="150" height="44" rx="6" fill="#3f51b5" opacity=".85"/>
  <text x="579.0" y="48" fill="#fff" text-anchor="middle" font-family="ui-monospace,Menlo,monospace" font-size="15">192.168.1.10</text>
  <line x1="579.0" y1="66" x2="579.0" y2="84" stroke="currentColor" stroke-width="1.5"/>
  <text x="579.0" y="102" fill="currentColor" text-anchor="middle" font-size="14">your server</text>
</svg>
</figure>

```mermaid
sequenceDiagram
    participant D as Easy ePDG DNS
    participant P as Phone
    participant S as Your server
    P->>D: epdg.epc.mnc001.mcc001.pub.3gppnetwork.org?
    Note over D: Reads your server's address<br>from its own address
    D-->>P: 192.168.1.10
    P->>D: Any other name?
    D-->>P: The usual answer
    P->>S: Wi-Fi Calling tunnel
```

## Make your DNS address

Use the server's address that phones will connect to:

- **Home server:** its local address, such as `192.168.1.10`. Reserve it in your router so it doesn't change.
- **Cloud server:** its public IPv4 address.

Put it at the end of this:

```
2406:840:f990:e9d6:1:1:192.168.1.10
```

IPv6 addresses drop leading zeros, so `0001` is written `1`.

**Why an IPv6 address can end in an IPv4 one:** an IPv6 address is 128 bits, usually written as eight groups of 16 bits in hex. An IPv4 address is 32 bits, the size of two such groups. So the standard for writing IPv6 addresses ([RFC 4291](https://www.rfc-editor.org/rfc/rfc4291)) lets the last 32 bits be written the IPv4 way instead: `192.168.1.10` and `c0a8:10a` are the same 32 bits, and these two are the same address:

```
2406:840:f990:e9d6:1:1:192.168.1.10
2406:840:f990:e9d6:1:1:c0a8:10a
```

The rule was made for addresses that carry an IPv4 address inside them, such as `::ffff:192.168.1.10`. Easy ePDG DNS uses it the same way: the DNS server reads your server's IPv4 address from the last 32 bits of the IPv6 address the phone sends its query to. If your phone or router doesn't accept the IPv4 form, enter the hex one.

The [Easy ePDG DNS page](https://easyepdg-dns.cyyself.name/) can build it for you: enter [MCC](../wiki/glossary.md#mcc) `001`, [MNC](../wiki/glossary.md#mnc) `01` and your IPv4 address, and copy the **IPv4 only** result.

## Check it

From a computer with IPv6, using your own DNS address. `dig` is in the `bind9-dnsutils` package on Debian and Ubuntu:

```sh
dig +short @2406:840:f990:e9d6:1:1:192.168.1.10 \
  epdg.epc.mnc001.mcc001.pub.3gppnetwork.org A
```

It should print your server's address:

```
192.168.1.10
```

If it times out, check that your network has IPv6. On an IPv4-only network, [answer the name on your router](#or-answer-the-name-on-your-router) instead.

## Set it on the phone

It must be the **only** DNS server. If there's another one, the phone may ask that instead.

=== "iPhone"

    1. Go to **Settings → Wi-Fi** and tap **ⓘ** next to your network.
    2. Tap **Configure DNS → Manual**.
    3. Delete the listed servers, add your DNS address, and save.

=== "Android"

    Android can't set an IPv6 DNS server for one Wi-Fi network by itself: its Static IP settings only take IPv4 DNS addresses. If you can change your router's settings, [answer the name on your router](#or-answer-the-name-on-your-router), below, instead: nothing else on the network changes.

    Otherwise, change the router's DNS for everyone:

    1. In the router's settings, set the **IPv6 DNS server** (DHCPv6 or router advertisement) to your DNS address, and stop it handing out an IPv4 one.
    2. On the phone, set **Private DNS** to **Off** (usually Settings → Network & internet → Private DNS).

    This affects every device on that network, and devices that only have IPv4 lose DNS.

Turn off any VPN, then open a website to check that normal browsing still works.

!!! note "Privacy"
    While this is set, the DNS service sees every name the phone looks up. Set DNS back to automatic when you're not using the lab. You can also [run the service yourself](https://github.com/cyyself/easyepdg-dns).

## Or: answer the name on your router

If you control the router of your Wi-Fi, it can answer the name itself, and phones need no DNS setting at all. In the router's DNS server, add the name with your server's address:

- **OpenWrt:** Network → DHCP and DNS → Hostnames, or in `/etc/config/dhcp`:

    ```
    config domain
        option name 'epdg.epc.mnc001.mcc001.pub.3gppnetwork.org'
        option ip '192.168.1.10'
    ```

    If you edit the file, run `/etc/init.d/dnsmasq reload` after.

- **dnsmasq:** `address=/epdg.epc.mnc001.mcc001.pub.3gppnetwork.org/192.168.1.10`, then restart dnsmasq
- **Pi-hole** (Local DNS Records) or **AdGuard Home** (DNS rewrites): the same name and address

Check from a computer on that Wi-Fi with `dig +short epdg.epc.mnc001.mcc001.pub.3gppnetwork.org`. Any VPN on the phone must still be off, and on Android, Private DNS too. [Part 2](../wifi/setup.md) uses this on a Wi-Fi network of your own.

[Next: run easyims](3-easyims.md){ .md-button .md-button--primary }
