# Carrier Lab

Read it at <https://3gpp.cyyself.name/>.

A hands-on guide to building your own cellular network with Open5GS and easyims: Wi-Fi Calling with eSIMs you create, Wi-Fi that phones join with their SIM, and LTE with VoLTE on a Baicells pBS4100A.

The guide is only these MkDocs pages, in `docs/`: every file a reader needs is shown in full on its page.

Preview it at <http://127.0.0.1:8000>:

```sh
uv run --no-project --with-requirements requirements.txt mkdocs serve
```

Every push to `master` builds the site and deploys it to GitHub Pages (`.github/workflows/deploy.yml`). In the repository's Settings → Pages, the source must be **GitHub Actions**.
