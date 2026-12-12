# Carrier Lab

Read it at <https://3gpp.cyyself.name/>.

A hands-on guide to building your own cellular network with Open5GS and easyims: Wi-Fi Calling with eSIMs you create, Wi-Fi that phones join with their SIM, and LTE with VoLTE on a Baicells pBS4100A.

It's built around five open-source projects:

| Project | What it is | Used in |
|---|---|---|
| [easyims](https://github.com/cyyself/easyims) | An IMS, ePDG, SMSC and SIM login server in one program | Parts 1, 2 and 3 |
| [easyepdg-dns](https://github.com/cyyself/easyepdg-dns) | A DNS server that points phones at your ePDG, with the address in its own IPv6 address; free to use at [easyepdg-dns.cyyself.name](https://easyepdg-dns.cyyself.name/) | Part 1 |
| [Open5GS](https://github.com/open5gs/open5gs) | An open-source LTE and 5G core network | Part 1 (optional) and Part 3 |
| [esp32-euicc](https://github.com/cyyself/esp32-euicc) | An eSIM chip (eUICC) running on an ESP32 | Part 4 |
| [freersp](https://github.com/cyyself/freersp) | A small SM-DP+, the server that eSIMs download profiles from | Part 4 |

The guide is only these MkDocs pages, in `docs/`: every file a reader needs is shown in full on its page.

Preview it at <http://127.0.0.1:8000>:

```sh
uv run --no-project --with-requirements requirements.txt mkdocs serve
```

Every push to `master` builds the site and deploys it to GitHub Pages (`.github/workflows/deploy.yml`). In the repository's Settings → Pages, the source must be **GitHub Actions**.
