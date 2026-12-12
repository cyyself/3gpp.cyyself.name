# 3. Run your own SM-DP+

**Goal:** profiles for your test eUICCs come from a server you run, so the SIM keys never leave your network.

[freersp](https://github.com/cyyself/freersp) is the same [SM-DP+](../wiki/glossary.md#sm-dp) as the test eSIM page, with a web console, a command line, and an [SM-DS](../wiki/glossary.md#sm-ds) for pushing profiles to an [eUICC](../wiki/glossary.md#euicc) without a QR code. This chapter is its quick start; its [documentation](https://github.com/cyyself/freersp/tree/master/docs) has the rest.

```mermaid
flowchart LR
    L["lpac"] -- "ES9+: HTTPS, port 8443" --> F["freersp-server"]
    W["Your browser"] -- "web console, port 8081" --> F
    C["freersp command line"] --> DB[("rsp.db<br>profiles, codes")]
    F --- DB
    T["pySim<br>SGP.26 certificates,<br>TS.48 profile"] --> F
```

## Build and configure it

On your server, or any Linux or macOS computer, with [Rust](https://rustup.rs) and a C compiler (on Debian or Ubuntu: `apt install git build-essential`):

```sh
git clone https://github.com/cyyself/freersp
cd freersp
cargo build --release
install -m 755 target/release/freersp target/release/freersp-server /usr/local/bin/   # with sudo, if you aren't root
git clone https://gitea.osmocom.org/sim-card/pysim
freersp gen-token --out admin-token
```

[pySim](https://gitea.osmocom.org/sim-card/pysim) has the [SGP.26](../wiki/glossary.md#sgp26) test certificates for an SM-DP+, and the [TS.48](https://www.gsma.com/newsroom/resources/ts-48-generic-euicc-test-profile-for-device-testing/) test profile, which freersp fills in with your values. Configure it, with your own name for the server:

```sh
cat > config.toml <<'EOF'
smdp_address = "smdp.lab.example:8443"   # the name LPAs connect to
db_path = "rsp.db"
[es9p]
listen = "0.0.0.0:8443"
tls = true
tls_cert = "pysim/smdpp-data/certs/DPtls/CERT_S_SM_DP_TLS_NIST.pem"
tls_key = "pysim/smdpp-data/certs/DPtls/SK_S_SM_DP_TLS_NIST.pem"
[admin]
token_file = "admin-token"               # web console: http://127.0.0.1:8081
[pki]
osmo_certs_dir = "pysim/smdpp-data/certs"
EOF

freersp -c config.toml db migrate
freersp-server -c config.toml serve
```

The server keeps running in that terminal, and logs there. Open a second terminal, in the same folder, for the commands below.

The computer that runs lpac must find `smdp.lab.example` at your server: add it to your router's DNS, as for the [ePDG's name](../vowifi/2-dns.md#or-answer-the-name-on-your-router), or to `/etc/hosts`, as `192.168.1.10 smdp.lab.example`. If lpac runs on another computer and the server has a firewall, allow TCP port 8443. pySim's TLS certificate has expired; lpac doesn't check it, but phone apps such as NekokoLPA2 may, and need a valid certificate for your server's name. For a certificate with your own names, see freersp's [certificates](https://github.com/cyyself/freersp/blob/master/docs/certificates.md).

## Make a profile

A **template** holds everything in a profile except the SIM's own values. Make one from the TS.48 test profile, once:

```sh
freersp -c config.toml template create "Carrier Lab" \
  --base pysim/smdpp-data/upp/TS48v5_SAIP2.3_BERTLV_SUCI.der
```

Then issue a profile for a SIM, with its [ICCID](../wiki/glossary.md#iccid) and [IMSI](../wiki/glossary.md#imsi), as `easyims -c /etc/easyims/easyims.toml sim show 1005` prints them. freersp asks for [Ki](../wiki/glossary.md#ki) and [OPc](../wiki/glossary.md#opc) without showing them:

```sh
freersp -c config.toml template issue "Carrier Lab" --iccid ICCID --imsi IMSI
```

It prints the activation code, its QR code and an install link for iOS. The link only helps a phone whose eUICC trusts the [SGP.26](https://www.gsma.com/solutions-and-impact/technologies/esim/wp-content/uploads/2025/01/SGP.26-3.0.2.pdf) test certificates, not a phone's built-in eSIM. Download it as in [chapter 2](2-profile.md#download-it):

```sh
lpac profile download -a 'LPA:1$smdp.lab.example:8443$…'
lpac profile list
lpac profile enable ICCID               # the ICCID that profile list shows
lpac notification process -a -r         # tells the SM-DP+ it's installed and enabled
```

The web console, at `http://127.0.0.1:8081` on the computer that runs freersp (from another computer: `ssh -L 8081:127.0.0.1:8081 SERVER`, then open it there), with the token in `admin-token`, shows every profile, its activation code and its downloads. Its **Generate AC** does the same as `template issue`.

## Or from easyims

If freersp runs on the same server as easyims, easyims can also write a whole profile package for another of its SIMs, such as `1006`, from a TS.48 test profile, and freersp can serve it:

```sh
easyims -c /etc/easyims/easyims.toml sim esim 1006 pysim/smdpp-data/upp/TS48v3_SAIP2.1_NoBERTLV.der 1006.der
freersp -c config.toml profile import 1006.der
freersp -c config.toml order create --single --profiles ICCID    # the SIM's ICCID
```

`1006.der` holds the SIM's keys: delete it once it's imported.
