# iPhone Wi-Fi profile

**Goal:** a configuration profile that lets an iPhone, iPad or Mac join your Wi-Fi network with its SIM.

Apple devices join a WPA-Enterprise network with a SIM only through a **configuration profile**, a small XML file ending in `.mobileconfig`. This page makes one. Fill in the form, and download the file: it's built in your browser, and nothing is sent anywhere.

<div class="wifi-profile">
  <label>Network name (SSID)
    <input id="wp-ssid" type="text" value="Carrier Lab" maxlength="32" autocomplete="off">
  </label>
  <label>Profile name, as shown in Settings
    <input id="wp-name" type="text" value="Carrier Lab Wi-Fi" maxlength="64" autocomplete="off">
  </label>
  <fieldset>
    <legend>SIM check, in order of preference</legend>
    <label class="wp-check"><input id="wp-aka" type="checkbox" checked> EAP-AKA (23)</label>
    <label class="wp-check"><input id="wp-sim" type="checkbox"> EAP-SIM (18): weaker, only for old SIMs</label>
  </fieldset>
  <label>Security
    <select id="wp-enc">
      <option value="Any" selected>WPA2 or WPA3 (Any)</option>
      <option value="WPA3">WPA3 only</option>
      <option value="WPA2">WPA2 only</option>
    </select>
  </label>
  <label class="wp-check"><input id="wp-auto" type="checkbox" checked> Join automatically</label>
  <label class="wp-check"><input id="wp-hidden" type="checkbox"> The network is hidden</label>
  <p>
    <button id="wp-download" class="md-button md-button--primary" type="button">Download the profile</button>
    <span id="wp-error" class="wp-error"></span>
  </p>
  <details>
    <summary>The file it makes</summary>
    <pre><code id="wp-preview"></code></pre>
  </details>
</div>

<script>
(function () {
  const $ = (id) => document.getElementById(id);
  const esc = (s) => s.replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;")
                      .replace(/"/g, "&quot;").replace(/'/g, "&apos;");
  const uuid = () => (crypto.randomUUID ? crypto.randomUUID()
    : "xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx".replace(/[xy]/g, (c) => {
        const r = crypto.getRandomValues(new Uint8Array(1))[0] % 16;
        return (c === "x" ? r : (r & 3) | 8).toString(16);
      })).toUpperCase();
  const ids = [uuid(), uuid()];

  function build() {
    const ssid = $("wp-ssid").value, name = $("wp-name").value.trim() || "Wi-Fi";
    const types = [["wp-aka", 23], ["wp-sim", 18]]
      .filter(([id]) => $(id).checked).map(([, n]) => n);
    if (!ssid) return [null, "Enter the network name."];
    if (new TextEncoder().encode(ssid).length > 32) return [null, "A network name is at most 32 bytes."];
    if (!types.length) return [null, "Choose at least one SIM check."];
    const slug = ssid.toLowerCase().replace(/[^a-z0-9]+/g, "-").replace(/^-|-$/g, "") || "network";
    const xml = `<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>PayloadContent</key>
  <array>
    <dict>
      <key>PayloadType</key>
      <string>com.apple.wifi.managed</string>
      <key>PayloadVersion</key>
      <integer>1</integer>
      <key>PayloadIdentifier</key>
      <string>lab.carrier.wifi.${esc(slug)}.network</string>
      <key>PayloadUUID</key>
      <string>${ids[0]}</string>
      <key>PayloadDisplayName</key>
      <string>${esc(name)}</string>
      <key>SSID_STR</key>
      <string>${esc(ssid)}</string>
      <key>HIDDEN_NETWORK</key>
      <${$("wp-hidden").checked}/>
      <key>EncryptionType</key>
      <string>${$("wp-enc").value}</string>
      <key>AutoJoin</key>
      <${$("wp-auto").checked}/>
      <key>EAPClientConfiguration</key>
      <dict>
        <key>AcceptEAPTypes</key>
        <array>
${types.map((n) => `          <integer>${n}</integer>`).join("\n")}
        </array>
      </dict>
    </dict>
  </array>
  <key>PayloadType</key>
  <string>Configuration</string>
  <key>PayloadVersion</key>
  <integer>1</integer>
  <key>PayloadIdentifier</key>
  <string>lab.carrier.wifi.${esc(slug)}</string>
  <key>PayloadUUID</key>
  <string>${ids[1]}</string>
  <key>PayloadDisplayName</key>
  <string>${esc(name)}</string>
</dict>
</plist>
`;
    return [xml, "", slug];
  }

  function update() {
    const [xml, err] = build();
    $("wp-error").textContent = err;
    $("wp-preview").textContent = xml || "";
    $("wp-download").disabled = !xml;
  }

  document.querySelectorAll(".wifi-profile input, .wifi-profile select")
    .forEach((el) => el.addEventListener("input", update));
  $("wp-download").addEventListener("click", () => {
    const [xml, , slug] = build();
    if (!xml) return;
    const a = document.createElement("a");
    a.href = URL.createObjectURL(new Blob([xml], { type: "application/x-apple-aspen-config" }));
    a.download = slug + ".mobileconfig";
    a.click();
    setTimeout(() => URL.revokeObjectURL(a.href), 1000);
  });
  update();
})();
</script>

## The options

!!! warning "No EAP-AKA′ on Apple devices"
    iPhones don't support [EAP-AKA′](../wiki/glossary.md#eap-aka-prime) (type 50) for Wi-Fi: a profile that lists it fails to install. So this page only offers EAP-AKA (23) and EAP-SIM (18). easyims answers EAP-AKA too, and an Android phone on the same network can still use EAP-AKA′.

| Option | What it sets |
|---|---|
| **Network name** | `SSID_STR`: the network's name, exactly as the access point broadcasts it, at most 32 bytes |
| **SIM check** | `AcceptEAPTypes`: the [EAP](../wiki/glossary.md#eap) methods the device may use, in order. 23 is EAP-AKA, 18 EAP-SIM. Keep EAP-SIM off unless a SIM can only do GSM's check. |
| **Security** | `EncryptionType`: *Any* matches the WPA2/WPA3 mixed network from [Set it up](setup.md#2-make-a-wpa-enterprise-network) |
| **Join automatically** | `AutoJoin`: join whenever the network is in range |
| **Hidden** | `HIDDEN_NETWORK`: for a network that doesn't broadcast its name |

Each download gets new random identifiers (`PayloadUUID`), so a new profile replaces nothing by accident. To replace a profile, remove the old one in Settings first.

## Install it

1. On a dual-SIM iPhone, first make the **lab line** the line for cellular data (Settings → Cellular → Cellular Data). The iPhone may log in to Wi-Fi with that line's SIM; with your normal line, it would send that SIM's real IMSI, and fail.
2. Get the file onto the device: AirDrop it from a Mac, email it, or open this page in **Safari** on the iPhone itself and download it there. iOS doesn't install profiles from the Files app.
3. Open **Settings**: a **Profile Downloaded** line appears near the top. If it doesn't, go to **Settings → General → VPN & Device Management**.
4. Tap the profile, then **Install**, and enter the iPhone's passcode.

The iPhone then joins the network with its SIM. Until [Part 3](../lte/index.md), the lab line has no mobile data: switch **Cellular Data** back to your normal line when you leave the lab Wi-Fi. Check the login in easyims's log, as in [Join with a phone](setup.md#4-join-with-a-phone).

<!-- REVIEW: confirm on an iPhone, with WPA3, and on a Mac. -->
