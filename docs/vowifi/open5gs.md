# Add Open5GS (optional)

**Goal:** a running core network, with easyims using it. Skip this page if you chose easyims without Open5GS: you can add it later, as [Part 3](../lte/2-core.md#if-you-started-without-open5gs) shows.

When you use a carrier, the antenna is the part you see. The **core network** is the part behind it, and it does the thinking:

- **Who are you?** It checks SIMs against a database of subscribers.
- **Where are you?** It keeps track of each phone, so calls can reach it.
- **Where does your traffic go?** It gives each phone an address and connects it to the internet.

[Open5GS](https://open5gs.org/) is an open-source core for LTE and 5G. Each job is a separate program:

| Program | Job | In Part 1 |
|---|---|---|
| **[HSS](../wiki/glossary.md#hss)** | Holds every SIM's [IMSI](../wiki/glossary.md#imsi), [Ki](../wiki/glossary.md#ki) and [OPc](../wiki/glossary.md#opc), and makes the challenges for the [SIM check](../wiki/sim/index.md) | **Runs** |
| **[SMF](../wiki/glossary.md#smf), [UPF](../wiki/glossary.md#upf)** | Give phones addresses and carry their data | **Run**: Wi-Fi Calling phones get their address here too |
| **[PCRF](../wiki/glossary.md#pcrf)** | Decides which traffic gets priority, such as voice | **Runs**: easyims tells it about calls |
| **[MME](../wiki/glossary.md#mme), [SGW](../wiki/glossary.md#sgw)** | Log phones in over LTE, and carry their data from the base station | Set up in [Part 3](../lte/2-core.md) |

For every function in LTE and 5G, see [Core network from 4G to 5G](../wiki/core/index.md).

```sh
apt install nftables python3-pymongo
```

On the server, the programs talk to each other over local addresses, `127.0.0.x`:

```mermaid
flowchart TD
    E["easyims<br>127.0.0.30, and SERVER_IP for phones"]
    E -- "SWx: SIM checks" --> H["HSS<br>127.0.0.8"]
    E -- "S2b: addresses" --> S["SMF<br>127.0.0.4"]
    E -- "Rx: calls" --> R["PCRF<br>127.0.0.9"]
    S -- "PFCP" --> U["UPF<br>127.0.0.7"]
    E -- "S2b: packets" --> U
    S -- "Gx" --> R
    H --> D[("MongoDB or FerretDB<br>127.0.0.1:27017")]
    R --> D
```

## Set up the phones' networks

Phones get their addresses from two networks, one per **[APN](../wiki/glossary.md#apn)**, the name of a data connection. The IPv6 networks come from your `PREFIX`; with the example `2001:db8:1`, they are:

| APN | Addresses | For |
|---|---|---|
| `internet` | `10.45.0.0/16` and `2001:db8:1:100::/56` | Browsing, on LTE in Part 3. The server shares its own internet connection with it ([NAT](../wiki/glossary.md#nat)). |
| `ims` | `2001:db8:1:200::/56` | Calls and texts, over Wi-Fi and LTE. It isn't connected to the internet: it's for reaching the [IMS](../wiki/glossary.md#ims). |

```mermaid
flowchart LR
    P[Phones] --> U[UPF]
    U -- "internet APN" --> T1["ogstun<br>10.45.0.1, 2001:db8:1:100::1"]
    T1 -- "NAT" --> I((internet))
    U -- "ims APN" --> T2["ogstun2<br>2001:db8:1:200::1"]
    T2 --> E["easyims IMS<br>fd00:ea51:1e55::1"]
```

A script sets them up at every start:

```sh
cat > /usr/local/sbin/lab-net <<'EOF'
#!/bin/sh
# lab-net up|down - the phones' networks: the UPF's tun devices, and NAT to the internet.
#   ogstun   APN internet: 10.45.0.0/16 and PREFIX:100::/56
#   ogstun2  APN ims:      PREFIX:200::/56, only for reaching the IMS
. /etc/carrier-lab.env
P=$PREFIX
case "$1" in
up)
  set -e
  ip link show ogstun >/dev/null 2>&1 || ip tuntap add name ogstun mode tun
  ip addr replace 10.45.0.1/16 dev ogstun
  ip -6 addr replace $P:100::1/56 dev ogstun
  ip link set ogstun up
  ip link show ogstun2 >/dev/null 2>&1 || ip tuntap add name ogstun2 mode tun
  ip -6 addr replace $P:200::1/56 dev ogstun2
  ip link set ogstun2 up

  # With forwarding on, the kernel ignores router advertisements where accept_ra=1.
  # Set those interfaces to 2, so the server keeps its own IPv6 connection.
  for f in /proc/sys/net/ipv6/conf/*/accept_ra; do
    [ "$(cat "$f")" = 1 ] && echo 2 > "$f"
  done
  sysctl -qw net.ipv4.ip_forward=1 net.ipv6.conf.all.forwarding=1

  nft -f - <<NFT
table inet carrier_lab
delete table inet carrier_lab
table inet carrier_lab {
  chain postrouting {
    type nat hook postrouting priority srcnat;
    ip saddr 10.45.0.0/16 oifname != "ogstun" masquerade
    ip6 saddr $P:100::/56 oifname != "ogstun" masquerade
  }
  chain forward {
    type filter hook forward priority mangle;
    tcp flags syn tcp option maxseg size set rt mtu
  }
}
NFT
  ;;
down)
  nft delete table inet carrier_lab
  ip link del ogstun
  ip link del ogstun2
  ;;
*) echo "usage: lab-net up|down" >&2; exit 1 ;;
esac
EOF
chmod 755 /usr/local/sbin/lab-net

cat > /etc/systemd/system/lab-net.service <<'EOF'
[Unit]
Description=carrier-lab: the phones' networks and NAT
After=network-online.target
Wants=network-online.target
Before=open5gs@upf.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/local/sbin/lab-net up
ExecStop=/usr/local/sbin/lab-net down

[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload
systemctl enable --now lab-net
```

## Install the database

Open5GS keeps its subscribers in a MongoDB database. Which one to install depends on the CPU:

```sh
uname -m; grep -m1 -ow avx /proc/cpuinfo
```

| Output | CPU | Install |
|---|---|---|
| `x86_64` and `avx` | Intel or AMD | MongoDB |
| `aarch64` | ARM | FerretDB |
| `x86_64` alone | Older Intel or AMD, without AVX | Not covered here: use a newer machine |

MongoDB 5 and newer need AVX on Intel and AMD: on an older CPU it stops at once with *Illegal instruction*. On ARM, MongoDB needs Armv8.2 or newer, and publishes ARM packages only for Ubuntu, not Debian. So on Debian, this guide uses FerretDB on every ARM server; on Ubuntu, an ARM server with Armv8.2 or newer can use MongoDB. [FerretDB](https://www.ferretdb.com/) speaks MongoDB's protocol, and stores the data in PostgreSQL.

=== "MongoDB"

    ```sh
    apt install gnupg
    curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc \
      | gpg --dearmor -o /usr/share/keyrings/mongodb-server-8.0.gpg
    echo 'deb [signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg] https://repo.mongodb.org/apt/debian bookworm/mongodb-org/8.0 main' \
      > /etc/apt/sources.list.d/mongodb-org-8.0.list
    apt update
    apt install mongodb-org-server
    systemctl enable --now mongod
    ```

    The line says `bookworm` (Debian 12), but this version also runs on Debian 13. On Ubuntu, use MongoDB's Ubuntu repository instead, as in [its installation guide](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/): it also has packages for ARM servers with Armv8.2 or newer.

=== "FerretDB (ARM)"

    FerretDB needs PostgreSQL with Microsoft's **DocumentDB** extension. FerretDB publishes DocumentDB packages for Debian 12, not 13: on Debian 13, the Debian 12 package fails with `undefined symbol: ucol_strcollUTF8_72`, because it was built for another version of the ICU library. So you build it, once, in a throwaway Debian 13 system (a chroot) that keeps the build's own libraries off your server. It takes about an hour on a slow board; you can also build it on another ARM computer with Debian 13 and copy the package.

    **On Debian 12, or Ubuntu 22.04 or 24.04,** skip the build. Add PostgreSQL 17 from the [PostgreSQL project's repository](https://www.postgresql.org/download/): `apt install postgresql-common && /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh`. Download the `postgresql-17-documentdb` package for your system (`deb12`, `ubuntu22.04` or `ubuntu24.04`, and your CPU) from FerretDB's [DocumentDB releases](https://github.com/FerretDB/documentdb/releases) into `/root/`, then go on from *Install PostgreSQL with it*.

    <!-- REVIEW: these steps follow the build used for the lab's router (same chroot, same scripts); run them once from scratch. -->

    ```sh
    apt install debootstrap
    debootstrap trixie /srv/ddbuild http://deb.debian.org/debian
    # don't let packages start services inside the chroot: they'd take PostgreSQL's port
    printf '#!/bin/sh\nexit 101\n' > /srv/ddbuild/usr/sbin/policy-rc.d
    chmod 755 /srv/ddbuild/usr/sbin/policy-rc.d
    mount -t proc proc /srv/ddbuild/proc
    chroot /srv/ddbuild bash -euxc '
      export LANG=C.UTF-8 DEBIAN_FRONTEND=noninteractive
      apt-get update
      apt-get install -y --no-install-recommends build-essential pkg-config cmake git ca-certificates \
        curl wget python3 devscripts debhelper dpkg-dev libpq-dev libicu-dev libkrb5-dev \
        postgresql-server-dev-17 postgresql-17 postgresql-17-cron postgresql-17-pgvector \
        postgresql-17-postgis-3 postgresql-17-rum
      git clone --depth 1 -b v0.107.0-ferretdb-2.7.0 https://github.com/FerretDB/documentdb /build
      cd /build
      mkdir -p /tmp/deps
      export INSTALL_DEPENDENCIES_ROOT=/tmp/deps
      MAKE_PROGRAM=cmake scripts/install_setup_libbson.sh
      scripts/install_setup_pcre2.sh
      scripts/install_setup_intel_decimal_math_lib.sh
      cp -r packaging/debian_files debian
      sed -i "s/POSTGRES_VERSION/17/g" debian/control
      sed -i "s/DOCUMENTDB_VERSION/0.107.0.ferretdb.2.7.0~deb13/g" debian/changelog
      sed -i "/^override_dh_auto_test:/,\$d" debian/rules
      printf "override_dh_auto_test:\n\t@echo tests skipped\n" >> debian/rules
      sed -i "/internal/d" Makefile
      debuild -us -uc -b
    '
    umount /srv/ddbuild/proc
    cp /srv/ddbuild/postgresql-17-documentdb_*_arm64.deb /root/
    rm -rf /srv/ddbuild      # the build system, about 3 GB, isn't needed any more
    ```

    Install PostgreSQL with it, and let it load DocumentDB:

    ```sh
    apt install postgresql-17 postgresql-17-cron postgresql-17-pgvector postgresql-17-postgis-3 postgresql-17-rum
    apt install /root/postgresql-17-documentdb_*_arm64.deb
    cat > /etc/postgresql/17/main/conf.d/10-ferretdb.conf <<'EOF'
    listen_addresses = '127.0.0.1'
    shared_preload_libraries = 'pg_cron,pg_documentdb_core,pg_documentdb'
    cron.database_name = 'postgres'
    EOF
    systemctl restart postgresql
    PW=$(openssl rand -hex 16)
    su postgres -c "psql -c \"CREATE ROLE ferretdb WITH LOGIN SUPERUSER PASSWORD '$PW'\""
    cat > /etc/ferretdb.env <<EOF
    FERRETDB_POSTGRESQL_URL=postgres://ferretdb:$PW@127.0.0.1:5432/postgres
    FERRETDB_LISTEN_ADDR=127.0.0.1:27017
    FERRETDB_AUTH=false
    FERRETDB_TELEMETRY=disable
    FERRETDB_STATE_DIR=/var/lib/ferretdb
    EOF
    chmod 600 /etc/ferretdb.env
    ```

    The password for PostgreSQL is made and saved in one step, in `/etc/ferretdb.env`.

    On a board with little memory, also add `shared_buffers = 64MB` and `max_connections = 40` to `/etc/postgresql/17/main/conf.d/10-ferretdb.conf`, then run `systemctl restart postgresql`.

    Then FerretDB itself, as a service:

    ```sh
    curl -fsSL -o /usr/local/bin/ferretdb https://github.com/FerretDB/FerretDB/releases/download/v2.7.0/ferretdb-arm64-linux
    chmod 755 /usr/local/bin/ferretdb
    cat > /etc/systemd/system/ferretdb.service <<'EOF'
    [Unit]
    Description=FerretDB: MongoDB's protocol, on PostgreSQL
    After=postgresql.service
    Requires=postgresql.service

    [Service]
    EnvironmentFile=/etc/ferretdb.env
    ExecStart=/usr/local/bin/ferretdb
    User=postgres
    StateDirectory=ferretdb
    Restart=on-failure

    [Install]
    WantedBy=multi-user.target
    EOF
    systemctl daemon-reload
    systemctl enable --now ferretdb
    ```

    `FERRETDB_AUTH=false` lets programs connect without a password. It's needed: Open5GS's MongoDB driver refuses FerretDB's login. FerretDB listens only on `127.0.0.1`, so only programs on the server can reach it. In the checks below, read `ferretdb` where it says `mongod`.

## Install Open5GS

This builds all of Open5GS. It takes a few minutes, or longer on a small board:

```sh
apt install git meson ninja-build build-essential flex bison cmake libsctp-dev libgnutls28-dev \
  pkg-config libgcrypt20-dev libssl-dev libidn-dev libmongoc-dev libbson-dev libyaml-dev \
  libnghttp2-dev libmicrohttpd-dev libcurl4-gnutls-dev libtins-dev libtalloc-dev

git clone https://github.com/open5gs/open5gs /opt/src/open5gs
cd /opt/src/open5gs
git checkout 0f47b5b0
meson setup build --prefix=/opt/open5gs --buildtype=release
ninja -C build install
```

The `checkout` picks the version this guide was tested with. [Part 3](../lte/4-handover.md) swaps it for one that lets calls move between LTE and Wi-Fi.

## Configure it

Open5GS installed sample settings in `/opt/open5gs/etc/open5gs`. Replace the settings of the four programs Part 1 uses, starting with the SMF's, which matter most:

```sh
. /etc/carrier-lab.env
cat > /opt/open5gs/etc/open5gs/smf.yaml <<EOF
logger:
  file:
    path: /opt/open5gs/var/log/open5gs/smf.log

smf:
  freeDiameter: /opt/open5gs/etc/freeDiameter/smf.conf
  pfcp:
    server:
      - address: 127.0.0.4
    client:
      upf:
        - address: 127.0.0.7
  gtpc:
    server:
      - address: 127.0.0.4          # the SGW-C (on LTE) and easyims's ePDG (on Wi-Fi) ask for sessions here
  gtpu:
    server:
      - address: 127.0.0.4
  session:                          # the first one that matches is used: ims first
    - subnet: $PREFIX:200::/56
      gateway: $PREFIX:200::1
      dnn: ims
    - subnet: 10.45.0.0/16
      gateway: 10.45.0.1
    - subnet: $PREFIX:100::/56
      gateway: $PREFIX:100::1
  dns:
    - 1.1.1.1
    - 9.9.9.9
    - 2606:4700:4700::1111
  p-cscf:
    - fd00:ea51:1e55::1             # easyims
  mtu: 1450                         # with 1400, iPhones lose IMS when moving from Wi-Fi Calling to LTE
EOF
```

- **`session`** lists the two networks above, `ims` first: the first that matches is used.
- **`p-cscf`** is where phones on LTE find the IMS. easyims answers at this address.
- **`mtu: 1450`** is the largest packet phones may send. Open5GS's usual 1400 is too small for iPhones moving from Wi-Fi Calling to LTE: they then split [SIP](../wiki/glossary.md#sip) messages into pieces of about 1450 bytes, and with 1400 their modem drops the first piece.

The UPF, which carries the phones' data, has the same networks, each on its device from `lab-net`:

```sh
. /etc/carrier-lab.env
cat > /opt/open5gs/etc/open5gs/upf.yaml <<EOF
logger:
  file:
    path: /opt/open5gs/var/log/open5gs/upf.log

upf:
  pfcp:
    server:
      - address: 127.0.0.7
  gtpu:
    server:
      - address: 127.0.0.7
  session:
    - subnet: $PREFIX:200::/56
      gateway: $PREFIX:200::1
      dnn: ims
      dev: ogstun2
    - subnet: 10.45.0.0/16
      gateway: 10.45.0.1
      dev: ogstun
    - subnet: $PREFIX:100::/56
      gateway: $PREFIX:100::1
      dev: ogstun
EOF
```

The HSS and the PCRF only need the database:

```sh
cat > /opt/open5gs/etc/open5gs/hss.yaml <<'EOF'
db_uri: mongodb://127.0.0.1/open5gs

logger:
  file:
    path: /opt/open5gs/var/log/open5gs/hss.log

hss:
  freeDiameter: /opt/open5gs/etc/freeDiameter/hss.conf
EOF
cat > /opt/open5gs/etc/open5gs/pcrf.yaml <<'EOF'
db_uri: mongodb://127.0.0.1/open5gs

logger:
  file:
    path: /opt/open5gs/var/log/open5gs/pcrf.log

pcrf:
  freeDiameter: /opt/open5gs/etc/freeDiameter/pcrf.conf
EOF
```

easyims talks to the HSS, the SMF and the PCRF over **[Diameter](../wiki/glossary.md#diameter)**, from `127.0.0.30`. Let it connect. The `grep` keeps the line from being added twice if you run this again:

```sh
for c in hss smf pcrf; do
  f=/opt/open5gs/etc/freeDiameter/$c.conf
  grep -q easyims.localdomain "$f" ||
    echo 'ConnectPeer = "easyims.localdomain" { ConnectTo = "127.0.0.30"; No_TLS; No_SCTP; };' >> "$f"
done
```

One service file runs any of the programs: `open5gs@hss` runs `open5gs-hssd` with `hss.yaml`, and so on. Start the four:

```sh
cat > /etc/systemd/system/open5gs@.service <<'EOF'
# open5gs@hss, open5gs@smf, open5gs@mme, ...: one Open5GS program, with its file in
# /opt/open5gs/etc/open5gs
[Unit]
Description=Open5GS %i
After=network-online.target mongod.service ferretdb.service lab-net.service
Wants=network-online.target

[Service]
ExecStart=/opt/open5gs/bin/open5gs-%id -c /opt/open5gs/etc/open5gs/%i.yaml
Restart=always
RestartSec=2

[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload
systemctl enable --now open5gs@hss open5gs@pcrf open5gs@upf open5gs@smf
```

Last, tell easyims to use Open5GS:

```sh
grep -qxF '[open5gs]' /etc/easyims/easyims.toml || echo '[open5gs]' >> /etc/easyims/easyims.toml
```

An empty `[open5gs]` section means: Open5GS on this server, at its usual addresses.

## A tool for subscribers

easyims makes your SIMs in chapter 1. This small tool copies each into Open5GS's database, with the two APNs and the rules calls on LTE need:

???+ note "Save `o5gs-sub`"
    ```sh
    cat > /usr/local/sbin/o5gs-sub <<'EOF'
    #!/usr/bin/env python3
    """o5gs-sub - put easyims's SIMs in the Open5GS database.

      easyims -c /etc/easyims/easyims.toml sim show 1001 --json | o5gs-sub add -
                                 add or replace a SIM
      o5gs-sub add FILE          the same, from a file
      o5gs-sub list
      o5gs-sub del IMSI"""
    import json, re, sys
    import pymongo
    from bson.int64 import Int64

    DB_URI = "mongodb://127.0.0.1/open5gs"
    RATE = {"value": 1, "unit": 3}                  # 1 Gbit/s


    def session(name, pdn_type, qci, priority, pcc_rule=()):  # pdn_type: 2 = IPv6, 3 = IPv4v6
        return {"name": name, "type": pdn_type, "pcc_rule": list(pcc_rule),
                "qos": {"index": qci, "arp": {"priority_level": priority,
                                              "pre_emption_capability": 1,
                                              "pre_emption_vulnerability": 1}},
                "ambr": {"downlink": RATE, "uplink": RATE}}


    def call_rule(qci):
        """A bearer for calls on LTE: QCI 1 for sound, QCI 2 for video. The PCRF sizes it from
        what easyims asks for, but refuses a call whose media has no rule of its QCI."""
        rate = {"value": 128, "unit": 1}            # 128 kbit/s
        return {"qos": {"index": qci, "arp": {"priority_level": 2,
                                             "pre_emption_capability": 2,    # may take others' capacity
                                             "pre_emption_vulnerability": 1},  # never loses its own
                        "mbr": {"downlink": rate, "uplink": rate},
                        "gbr": {"downlink": rate, "uplink": rate}},
                "flow": []}


    def document(sim):
        msisdn = str(sim.get("number") or sim.get("msisdn") or "")
        for name, value, pattern in (("imsi", sim.get("imsi", ""), r"\d{15}"), ("number", msisdn, r"\d{3,15}"),
                                     ("ki", sim.get("ki", ""), r"[0-9a-fA-F]{32}"),
                                     ("opc", sim.get("opc", ""), r"[0-9a-fA-F]{32}")):
            if not re.fullmatch(pattern, str(value)):
                sys.exit(f"missing or invalid {name}")
        return {
            "imsi": sim["imsi"], "msisdn": [msisdn],
            "mme_host": [], "mme_realm": [], "purge_flag": [],
            "security": {"k": sim["ki"].lower(), "op": None, "opc": sim["opc"].lower(),
                         "amf": "8000", "sqn": Int64(97)},
            "ambr": {"downlink": RATE, "uplink": RATE},
            "slice": [{"sst": 1, "default_indicator": True,
                       "session": [session("internet", 3, 9, 8),
                                   session("ims", 2, 5, 1, [call_rule(1), call_rule(2)])]}],
            "access_restriction_data": 32, "subscriber_status": 0,
            "operator_determined_barring": 0, "network_access_mode": 0,
            "subscribed_rau_tau_timer": 12, "__v": 0,
        }


    def main():
        args = sys.argv[1:]
        col = pymongo.MongoClient(DB_URI, serverSelectionTimeoutMS=5000).get_default_database().subscribers
        if len(args) == 2 and args[0] == "add":
            f = sys.stdin if args[1] == "-" else open(args[1])
            doc = document(json.load(f))
            col.create_index("imsi", unique=True)
            if col.find_one({"msisdn": doc["msisdn"][0], "imsi": {"$ne": doc["imsi"]}}):
                sys.exit(f"number {doc['msisdn'][0]} already belongs to another SIM")
            col.replace_one({"imsi": doc["imsi"]}, doc, upsert=True)
            print(f"saved {doc['imsi']} number {doc['msisdn'][0]}")
        elif args == ["list"]:
            for d in col.find({}, {"imsi": 1, "msisdn": 1}).sort("imsi"):
                print(d["imsi"], ",".join(d.get("msisdn", [])))
        elif len(args) == 2 and args[0] == "del":
            print("deleted" if col.delete_one({"imsi": args[1]}).deleted_count else "not found")
        else:
            sys.exit(__doc__)


    if __name__ == "__main__":
        main()
    EOF
    chmod 755 /usr/local/sbin/o5gs-sub

    ```

## Check it

```sh
systemctl is-active lab-net mongod open5gs@{hss,pcrf,upf,smf}    # on ARM: ferretdb instead of mongod
```

You should see `active` six times. Then list your subscribers:

```sh
o5gs-sub list
```

It prints nothing, because your carrier has no customers yet. An error here means the database isn't running.

If a program isn't active, its log says why:

```sh
tail -n 30 /opt/open5gs/var/log/open5gs/smf.log
```

[Next: make an eSIM](1-esim.md){ .md-button .md-button--primary }
