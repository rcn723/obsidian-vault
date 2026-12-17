---
title: Hubitat Zigbee Device Dropout Runbook
project: ops
type: runbook
updated: 2026-12-07
tags: [hubitat, zigbee, home-automation, mesh, rule-machine, runbook]
---

# Hubitat Zigbee Device Silently Stops Working (device says "on"/reachable but isn't)

## ⚡ Fastest diagnostic — run this FIRST

Go to **Settings → Zigbee Details** (`http://<hub-ip>/hub/zigbeeInfo`, this
hub: `192.168.1.213`) and read the device table's **Last message** and **Msgs**
columns. This single page shows mesh-wide health at a glance — don't check
devices one by one.

- **Mains-powered device (outlet/switch/repeater), Last message hours/days
  old** → it dropped off the mesh. Hubitat's cached attribute (e.g.
  `switch: on`) is stale/optimistic, not real. This is the fountain/Kitchenette
  cabinet lights failure mode below.
- **Battery/button device, Msgs = 0 forever** → normal *if* nobody uses it
  (e.g. seasonal Christmas Tree outlets in July — expected, ignore). **Abnormal
  and needs re-pair** if the person says they pressed it and nothing happened —
  confirm with a live physical-press test (see below).
- Banner **"Weak Zigbee channel found"** at the top → hub-wide radio problem,
  not a single-device fault. See channel section below.

## Symptom → cause → fix

| Symptom | Cause | Fix |
|---|---|---|
| Hubitat shows device "on" but physically it's off/unresponsive | Device dropped off Zigbee mesh; hub's cached attribute is the last *commanded* value, not a confirmed report | 1) Physically power-cycle the device (unplug/replug). 2) Send `configure` command (via Maker API or device page) — this re-sends Zigbee binding and often forces reconnection. `refresh` alone is usually NOT enough. Verify by checking Zigbee Details table for a fresh "Last message" timestamp, or device events for a new confirmed `switch`/`power` report. |
| Rule Machine automation fires false positives off a power-meter threshold (e.g. "out of water", "pump dry", "no load detected") | The rule's "stays that way for" duration is shorter than the device's real reporting latency (worse during mesh dropouts, when NO new report ever corrects a stale low reading) | In the rule's trigger event, increase "stays" duration to **5 minutes minimum**. A real fault (dry pump, no load) won't self-correct in 5 min; a reporting/connectivity blip usually will. |
| Battery button controller (e.g. Philips Hue Dimmer Button Controller V2) does nothing when pressed | Device shows 0 messages in Zigbee Details, confirmed via live press test that zero traffic reaches the hub | Not remotely fixable — sleepy battery end devices can't be pinged. Needs a full re-pair: factory-reset the button (hold its pairing/link button, varies by model) and re-pair to the hub while in Zigbee pairing mode. |
| Multiple *unrelated* devices dropping off around the same time | Hub-wide Zigbee channel congestion | See channel change procedure below. |

## Live test for "is this button dead or just quiet"

1. Note current Msgs count for the device in Zigbee Details.
2. Ask the person to press it once.
3. Re-check Zigbee Details — if Msgs count and Last message didn't move, the
   device produced zero radio traffic. It's disconnected, not just idle.
   (`hubitat_get_device_events` via Maker API will also show nothing new.)

## Command Retry — the standing safeguard (enable once, covers future drops)

**Settings → Command Retry** (`http://<hub-ip>/hub/edit`, click the Command
Retry card). Native Hubitat feature: if a device doesn't confirm a state
change after a command, the hub auto-resends up to 5 times. Covers Zigbee,
Z-Wave, and Matter.

- "Enable all" per protocol (Zigbee devices / Z-Wave devices / Matter devices)
  — each triggers a confirmation dialog ("Enable Command Retry for all X
  devices now?" → Yes). Click "Save" at the bottom after.
- Low-risk, additive, reversible — safe to leave on permanently. Should be
  step 1 whenever pairing a new Zigbee/Matter device going forward.
- This does NOT fix a device that's fully off the mesh (nothing to retry to)
  — it only helps borderline/intermittent connectivity.

## Zigbee channel change (bigger lever — hub-wide, disruptive)

Only do this if Hubitat itself shows the **"Weak Zigbee channel found"**
banner on the Zigbee Details page, or Command Retry + individual re-pairs
aren't holding.

1. **Settings → Zigbee Details → Scan channels** (`/hub/zigbeeChannelScan`,
   takes ~1 min). This only detects *other Zigbee coordinators/PANs* nearby —
   if it comes back all zeros, that means no competing Zigbee mesh, NOT that
   the current channel is clean of WiFi interference (this scan can't see
   that). Don't over-trust an all-zero scan as "channel is fine."
2. Pick a replacement channel. Community-standard picks that avoid the
   default WiFi channels 1/6/11 overlap: **15, 20, 25**. If 20 is already
   flagged weak, move to **25** (or 15) — this is best-effort, not
   scientifically verified against your specific RF environment.
3. Set Channel dropdown → **Update channel and power** → confirm "Yes" in the
   dialog.
4. Per Hubitat's own guidance: **reboot the hub** after (Settings → Reboot →
   Yes). Hub UI session will log out after reboot (~1 min) — that's normal,
   just log back in.
5. **Expect up to 24 hours** for all devices to find the new channel. Weak
   devices may need manual re-pair regardless.
6. **A channel change does NOT revive devices that were already fully dead on
   the mesh** — confirmed 2026-07-27: after changing 20→25 and rebooting, a
   fountain outlet that responded to `configure` came back fine, but a
   long-dead outlet (Kitchenette cabinet lights, silent 3+ days) and two dead
   button controllers stayed dead. Channel change is prevention for currently
   *healthy* devices, not a cure for already-dropped ones — those still need
   the device-level fix (power-cycle / re-pair) above.

## Browser access note

Hubitat's local admin UI only works over the local network. The in-app
`Claude_Browser` tool **blocks all private/local-network sites** ("per-action
approval" error with no way through it) — use the `claude-in-chrome` MCP tools
instead (real Chrome, same LAN as the hub) for any Hubitat local-admin work.
The `mcp__hubitat__*` Maker API tools work independently of the browser
session (separate API token) and survive hub reboots/browser logouts — prefer
them for device-level checks (`hubitat_get_device`, `hubitat_get_device_events`,
`hubitat_send_command`) over browser automation when you just need device
state, not to edit an app/rule.

## What does NOT work / wasted paths

- Sending `refresh` alone to a dropped-off mains device — often insufficient;
  `configure` (after a physical power-cycle) is what actually worked for the
  fountain.
- Expecting a Zigbee channel change to fix a device that's already shown 0
  messages / hasn't confirmed in days — it won't; that device needs a
  device-level fix regardless of channel.
- Trying to remotely "ping" or `refresh` a battery/button end device to
  diagnose it — sleepy devices don't respond to hub-initiated polls; only a
  live physical-press test is conclusive.
- Trying to read the Hubitat local admin UI via `Claude_Browser` — always
  blocked for private IPs; go straight to `claude-in-chrome`.

## Prevention

- Enable Command Retry (see above) for every new Zigbee/Matter device at
  pairing time, not just when something breaks.
- Any Rule Machine trigger built on a power-meter/sensor threshold: default
  "stays" duration to ≥3-5 minutes, never 1 minute — 1 minute is shorter than
  normal device reporting latency and will false-trigger on any mesh blip.
- Periodically (e.g. folded into a weekly review) check Settings → Zigbee
  Details for the weak-channel banner and scan the Last message column for
  mains devices that have gone stale — nothing else surfaces this
  proactively; Hubitat won't notify you that a device silently died.

Related: [[Knowledge_Base/Learnings_and_Conventions]]

---

# Addendum 2026-12-07 — "automation didn't fire" triage (heater / Christmas outlet / alcove)

## ⚡ Fastest diagnostic for "X didn't turn on/off at the scheduled time"

`list_device_events` on the device (Maker API MCP). Read it in this order:

1. **`command-on/off` present, no matching `switch` event** → the rule fired; the
   *device* didn't answer. Go to the device's radio (Z-Wave Details /
   Zigbee Details / LAN) — not the rule.
2. **`switch off` followed seconds later by `setColor`/`switch on`** → something
   else re-lit it. Look for a running Color Animation (Hubitat hue is in
   **percent**: 26.7% = green, not orange).
3. **No command at all** → the device isn't in any rule. Check its "In Use By"
   on the device page.

Then check `list_location_events` — the 11pm offs on this hub come from the
**Good Night** Simple Automation (app 64, time-based 11pm), *not* the
"Goodnight" RM 4.0 rule (172, triggered by the ShutDown switch, idle since Nov).

## Cases found 2026-12-07

| Device | Symptom | Root cause | Fix |
|---|---|---|---|
| Grants Heater (Z-Wave node 0x0C, dev 72) | vThermostat sends `on()` every minute, nothing happens; INACTIVE since 11-25 | Hub migrated to **ZWave-JS**; 24/44 nodes stuck "Interview in progress". Node 0x0C never answers | Power-cycle + re-interviews failed (zero node-12 traffic in Z-Wave log). Exclusion also failed (radio can't reach hub). **Worked:** (1) Add device → Virtual Dimmer → *Replace existing device* = Grants Heater (placeholder inherits device ID 72 + all 8 apps; dead one becomes "(old)"); (2) factory-reset plug (hold button 20 s); (3) Z-Wave Details → **Remove** on the failed node; (4) pair **next to the hub**, where the 1st press failed and a double-press worked; (5) on the new device's name page choose *Replace existing device* → the placeholder → new plug becomes device 72 again (node 0x4E). Verified thermostat on() → switch on in 1 s |
| Garage Kasa plug EP10 (dev 541, 192.168.1.139) | Stayed on all night; `commsError: true` since 11-24 | Kasa Integration's **LAN segment was 192.168.50** (old router); network is 192.168.1. Also plug wasn't in ANY schedule | Kasa Integration → Setup → LanSegments `192.168.1` → Scan (updates baseUrl even if "0 devices to add"). Added plug to **Outdoor Christmas Lights** group (449). Verified relay via local XOR protocol on port 9999 |
| Alcove bulbs (508/509, group 510) | Off at 11pm, back on 1s later | **Christmas Color Animation (838)** started at 6:30am by Good Morning Weekend, never stopped; its next `setColor` re-lights bulbs. Race persists even when stop + off happen together | New Simple Automation **959: Christmas connector off at 10:58 PM** (2 min before Good Night); enabled "Turn lights off when stopped" on 838; added Christmas connector to Good Night (64) as backup |

## Verify a Kasa plug independently of Hubitat

```python
# XOR "autokey" protocol, port 9999 — returns relay_state 0/1
import socket,struct,json
def enc(s):
    k=171;o=bytearray()
    for c in s.encode(): k^=c;o.append(k)
    return struct.pack('>I',len(o))+o
def dec(b):
    k=171;o=bytearray()
    for c in b: o.append(k^c);k=c
    return o.decode()
s=socket.create_connection(('192.168.1.139',9999),3); s.send(enc('{"system":{"get_sysinfo":{}}}'))
print(json.loads(dec(s.recv(4096)[4:]))['system']['get_sysinfo']['relay_state'])
```

Find a Kasa plug's IP from its Hubitat DNI (= MAC): ping-sweep the /24, then `arp -an | grep -i <mac>`.

## Browser note
Hub UI requires login → `curl` gets a 302. Use claude-in-chrome (already signed in).
RM 5.1 pages render via JS — wait ~4s before reading. App settings: `/installedapp/configure/<id>`;
"In use by" list: device page links matching `installedapp/configure`.

## Re-pairing a dead Z-Wave device WITHOUT breaking its rules (proven 2026-12-07)
Hubitat 2.5's Add device flow has **"Replacing a device? → Replace existing device"**. The replacement inherits the old device's **ID, name, room and every app reference**; the old one is renamed "(old)". Use a Virtual Dimmer/Switch as a placeholder to hold the ID while the real device is removed and re-paired, then replace the placeholder with the newly paired device. No rule edits needed. If a device can't be excluded (its radio can't reach the hub), factory-reset it locally and use **Remove** on the failed node in Z-Wave Details instead.

**Outcome (2026-12-07 evening):** moved back to Grant's room → off/on confirmed from there via route 01→4C (Zooz DD extender)→4E, RTT ~2 s (borderline; repeater is the fix if it drops again). Set **LED Mode = Momentary** (param 81=1) to stop the always-on energy colors, and re-enabled per-device **command retry** (it resets to off on a newly paired device, so check after every re-pair).

### Addendum 2026-12-12 — second re-pair (Liquor Cabinet lights)
- If every Z-Wave Details button (Remove/Refresh/Re-interview) is greyed out, a **network rebuild is running** → click "Cancel rebuild" at the top first.
- If inclusion times out with "Device not found" after "Found a Z-Wave device, initializing…", check Z-Wave Details for a new node with "Interview in progress" — click **Re-interview**; the device gets created afterward.
- Replace step without the Add Device wizard: `GET /device/replace?oldId=<placeholder id>&newId=<new device id>` (same call the UI makes).
- Bulk ghost-node removal: `POST /hub/zwave/nodeRemove` body `zwaveNodeId=<decimal>`, ~8–15 s apart; some nodes refuse on the first pass and succeed on a retry. Don't reload the Z-Wave page mid-loop (kills it). Check `/device/fullJson/<id>` → `appsUsingForDialog` before removing a node that has a device.
