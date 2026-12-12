# 4. Move between LTE and Wi-Fi

**Goal:** a call keeps going when the phone moves from Wi-Fi to LTE and back.

## What has to happen

When a phone moves its `ims` connection, it tells the network that this is a **handover**, not a new connection. The network must then:

1. **Keep the phone's address,** so the [IMS](../wiki/glossary.md#ims) can still reach it and the call's other side keeps sending its voice to the same place.
2. **Move the call's bearer** to the new access: on LTE, the call needs its [QCI](../wiki/glossary.md#qci) 1 bearer again.
3. **Clean up the old access,** without taking the moved connection down with it.

The [Wiki](../wiki/vowifi/handover.md) shows both directions message by message. Open5GS's `main` code does none of the first two yet. A series of changes does, proposed to Open5GS as [pull request 5315](https://github.com/open5gs/open5gs/pull/5315):

| Part | Change | Without it |
|---|---|---|
| [SMF](../wiki/glossary.md#smf), [UPF](../wiki/glossary.md#upf) | Keep the phone's address when its connection moves between LTE and Wi-Fi | The phone gets a new address, and the call drops |
| SMF | Removing a connection that already left isn't an error | The handover can fail |
| [PCRF](../wiki/glossary.md#pcrf) | Keep the address's owner when the old connection ends | The call's QoS requests fail after a handover |
| PCRF | Move the call's QoS to the new connection | The call loses its voice bearer |
| [MME](../wiki/glossary.md#mme) | Release all of a connection's bearers on the [eNodeB](../wiki/glossary.md#enb) | A call can't come back to LTE |
| MME | Remove bearers itself when a phone can't be reached to confirm | The phone loses all its LTE connections after moving to Wi-Fi while idle |

## Install them

Build Open5GS again from the branch with these changes:

```sh
cd /opt/src/open5gs
git fetch https://github.com/cyyself/open5gs vowifi-handover
git checkout FETCH_HEAD
ninja -C build install
systemctl restart open5gs@{hss,pcrf,upf,smf,sgwc,sgwu,mme}
systemctl restart easyims
```

`ninja install` keeps your settings: it only replaces Open5GS's programs. After the restart, wait up to a minute for the base station to connect again (`eNB-S1 accepted` in `mme.log`), then turn airplane mode on and off on each phone.

## Try it

Inside the cage, the LTE signal is strong, so a phone may never choose Wi-Fi Calling on its own:

- **Android:** set the lab line's Wi-Fi Calling preference to **Wi-Fi preferred**.
- **iPhone:** it prefers LTE when the signal is good. Start the call on LTE with Wi-Fi on, then turn the cell off in the pBS4100A's web interface: the call moves to Wi-Fi Calling. Turn the cell back on, and Wi-Fi off, to move it back.

You don't need to open the cage: the base station's web interface turns the cell off and on from outside, and with speakerphone or Bluetooth audio you can hear the call. With gloves or glove ports, you can also turn Wi-Fi off and on on the phone.

1. With the cage closed, and the Wi-Fi access point inside it, connect a phone to both LTE and Wi-Fi Calling. Wi-Fi Calling must be on.
2. Call another phone, and keep talking.
3. Turn Wi-Fi off on the first phone. The call continues over LTE.
4. Turn Wi-Fi back on. The call moves back to Wi-Fi Calling.

```mermaid
stateDiagram-v2
    direction LR
    WiFi: On Wi-Fi Calling
    LTE: On LTE, QCI 1 bearer
    WiFi --> LTE: Wi-Fi off
    LTE --> WiFi: Wi-Fi back on
```

Each move shows in the SMF's log:

```sh
grep -E 'Handover' /opt/open5gs/var/log/open5gs/smf.log | tail
```

```
[smf] INFO: [001010123456789:ims] Handover: UE IP of the other access is preserved
```

A phone can move from LTE to Wi-Fi only if it keeps another connection on LTE, such as `internet`: Open5GS insists. That's why `o5gs-sub` gives every SIM both APNs.

<!-- REVIEW: confirm these ways of forcing each direction on real phones. -->

When a phone moves, it decides by itself, using its signal strength and its settings.
