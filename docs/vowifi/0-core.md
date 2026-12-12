# 0. Set up the server

**Goal:** a server with easyims installed and, if you chose it, a running core network.

Everything on this page is typed or pasted on the server: there's nothing else to download but the programs themselves.

## Get a server

Use the machine from [What you need](index.md#what-you-need). Run everything in this guide **as root on the server**, unless it says otherwise. If you log in as another user, run `sudo -i` first: `sudo` in front of single commands doesn't work for the ones that write files.

```sh
apt update
apt install curl ca-certificates openssl python3
```

If the server gets its address by DHCP, reserve it in your router so it doesn't change: phones, and later the base station, are told to use it.

## Choose your settings

Two values are used again and again. First find your server's IPv4 address, the `inet` line that isn't `127.0.0.1`:

```sh
ip -4 addr
```

Make your own `PREFIX` with `openssl rand -hex 5 | sed -E 's/(..)(....)(....)/fd\1:\2:\3/'`. Then save both, with your own address instead of `192.168.1.10` and your own prefix:

```sh
cat > /etc/carrier-lab.env <<'EOF'
# The server's own IPv4 address, from "ip -4 addr": not 127.0.0.1, and without the /24.
# On a cloud server behind NAT, the private address, not the public one.
SERVER_IP=192.168.1.10
# The first 48 bits of a private IPv6 network, for the phones' addresses (with Open5GS).
# 2001:db8:1 is the documentation prefix: put yours here.
PREFIX=2001:db8:1
EOF
. /etc/carrier-lab.env
```

Whenever a later page writes a file, it starts with `. /etc/carrier-lab.env`, so the values are filled in.

## Install easyims

```sh
ARCH=$(uname -m | sed 's/aarch64/arm64/')
cd /tmp
curl -fsSLO https://github.com/cyyself/easyims/releases/download/v0.1.0/easyims-linux-$ARCH.tar.gz
tar -xzf easyims-linux-$ARCH.tar.gz
install -m 755 easyims-linux-$ARCH/easyims /usr/local/bin/easyims
```

Its settings, and a service to run it:

```sh
. /etc/carrier-lab.env
mkdir -p /etc/easyims
cat > /etc/easyims/easyims.toml <<EOF
# easyims: the ePDG and the IMS. Every setting is explained in easyims.example.toml.
data_dir = "/var/lib/easyims"      # SIMs, the ePDG's certificate, texts waiting for a phone
listen = ["$SERVER_IP"]            # where phones connect for Wi-Fi Calling (UDP 500 and 4500)
EOF

cat > /etc/systemd/system/easyims.service <<'EOF'
[Unit]
Description=easyims: ePDG and IMS
After=network-online.target open5gs@hss.service open5gs@smf.service open5gs@pcrf.service
Wants=network-online.target

[Service]
WorkingDirectory=/etc/easyims
ExecStart=/usr/local/bin/easyims serve
Restart=on-failure
RestartSec=3

[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload
```

Every other setting is in [easyims.example.toml](https://github.com/cyyself/easyims/blob/master/easyims.example.toml). You start easyims in [chapter 3](3-easyims.md).

**Without Open5GS, that's all:** go on to [chapter 1](1-esim.md). **With Open5GS,** set it up next, in [Add Open5GS](open5gs.md).

[Next without Open5GS: make an eSIM](1-esim.md){ .md-button } [Next with Open5GS: add Open5GS](open5gs.md){ .md-button .md-button--primary }
