---
created: 2026-12-01
updated: 2026-12-01
status: implemented
format: 2
---

# Water leak sensors: critical leak alerts, offline and low battery alerts

Three new water leak sensors were added. They should trigger the same critical phone notifications as the basement sensor (`binary_sensor.water_leak_sensor`). All four sensors should also warn when they go offline or their battery runs low.

## Context

The user added `binary_sensor.pralka` (washing machine), `binary_sensor.kotlownia` (boiler room) and `binary_sensor.zmywarka` (dishwasher), the same device type as `binary_sensor.water_leak_sensor`. Today only `binary_sensor.water_leak_sensor` sends critical alerts. A leak on any of the four sensors must send the same alert sequence, and the message must say which sensor fired. All four entity IDs are renamed to a common `water_leak_` prefix ([D3](#d3)). The leak alerts are implemented. A sensor that goes offline or runs out of battery stops protecting silently, so the spec now also covers alerts for those cases ([D5](#d5)).

## Facts

- Automation `water_leak_critical_notifications` triggers on `binary_sensor.water_leak_sensor` to `on`, with `mode: restart`. Source: `configuration.yaml` lines 362-368
- It sends three `notify.notify` messages: immediately, after 5 minutes and after 30 minutes. Before each reminder it checks that the sensor is still `on`. Source: `configuration.yaml` lines 369-415
- Every message uses `ttl: 0`, `priority: high`, `channel: alarm_stream`, `tag: water_leak` and an iOS critical sound at volume 1.0. Source: `configuration.yaml` lines 370-415
- All existing notification texts are in English. Source: `configuration.yaml`
- The new sensors are not referenced anywhere in the repo yet. Source: `grep pralka|kotlownia|zmywarka`
- `binary_sensor.water_leak_sensor` is in the basement. Source: user
- `binary_sensor.water_leak_sensor` is referenced 3 times in `water_leak_critical_notifications`. Source: `configuration.yaml` lines 367, 386, 404
- Zigbee devices run through ZHA. Source: `configuration.yaml`, `zha:` section
- Maintenance alerts (boiler, ventilation) use `notify.mobile_app_michal` with a `tag` and a `channel`, without critical sound. Source: `configuration.yaml` lines 331, 516
- No automation in the repo watches `unavailable` or battery levels. Source: `grep battery|unavailable configuration.yaml`
- Changing an entity ID in the Home Assistant UI does not update YAML automations that reference the old ID. Source: Home Assistant entity settings

## Out of scope

- Clearing the notification when the sensor goes back to `off`.
- Automatic actions such as closing a water valve.
- Dashboard cards for the new sensors.

## Decision log

<a name="d1"></a>
### D1: How to build the alert for the three new sensors (washing machine, boiler room, dishwasher)?

Round 1 · from Q1 · amended by [D3](#d3)

**Chosen: A, One automation** (recommended). Extend the existing one with 4 triggers with ids, `mode: parallel`, a separate tag per sensor. No duplication; a repeated leak on the same sensor during the reminders gives duplicate reminders.

Why: One place to change the alert sequence. `mode: parallel` keeps a leak on one sensor from cancelling the reminders of another, which `mode: restart` would do. Each reminder checks the sensor that fired (`trigger.entity_id`), and the tag is per sensor (e.g. `water_leak_pralka`), so alerts from different sensors do not replace each other on the phone. Duplicate reminders after an on-off-on flap of one sensor are acceptable.

<details>
<summary>Not chosen (2)</summary>

- **B, Copy per sensor.** 3 new automations copied 1:1, each with `mode: restart`. Behaviour identical to today, but about 180 lines of duplication.
- **C, Script + 4 triggers.** A script in `scripts.yaml` with fields (sensor, name) and 4 short automations. Less duplication than copies, but the logic lives in two files.

</details>

<a name="d2"></a>
### D2: What should the notification text contain so it is clear which sensor detected water?

Round 1 · from Q2 · amended by [D4](#d4)

**Chosen: A, Location name in English** (recommended). E.g. "WATER LEAK DETECTED: Washing machine!", a label hard-coded per trigger, consistent with the existing English messages.

Why: Labels per trigger id: `Washing machine`, `Boiler room`, `Dishwasher`. The location of `binary_sensor.water_leak_sensor` is unknown, so it keeps a generic label (`Water leak sensor`). The label goes into the message and the title of all three notifications.

<details>
<summary>Not chosen (2)</summary>

- **B, Location name in Polish.** E.g. "WYCIEK WODY: Pralka!", easier to read for the household, but mixes languages with the other notifications.
- **C, Entity friendly_name.** Text from `trigger.to_state.name`, no labels in YAML, but the text depends on names set in HA.

</details>

<a name="d3"></a>
### D3: Which entity IDs should the leak sensors have?

Round 2 · amends [D1](#d1)

**Chosen: A, English, water_leak_ prefix** (recommended). `binary_sensor.water_leak_basement`, `binary_sensor.water_leak_washing_machine`, `binary_sensor.water_leak_boiler_room`, `binary_sensor.water_leak_dishwasher`. All leak sensors sit together in the entity list.

> Note: And what should binary_sensor.water_leak_sensor be called? It is in the basement.

Why: The new sensors are not referenced anywhere yet, so renaming now is free. The user renames all four in the Home Assistant UI (Settings → Devices & services → Entities). The automation from [D1](#d1) uses only the new IDs, and the per-sensor tags follow them: `water_leak_basement`, `water_leak_washing_machine`, `water_leak_boiler_room`, `water_leak_dishwasher`. The basement alert is broken between the rename and the deploy of the new automation, so both happen together, followed by an automation reload.

<details>
<summary>Not chosen (1)</summary>

- **B, Keep current IDs.** `binary_sensor.water_leak_sensor`, `binary_sensor.pralka`, `binary_sensor.kotlownia`, `binary_sensor.zmywarka`. No rename, but mixed languages and no common prefix.

</details>

<a name="d4"></a>
### D4: Which label should the basement sensor use in notifications?

Round 2 · amends [D2](#d2)

**Chosen: A, Basement** (recommended). Names the location like the other three labels.

Why: The sensor is in the basement, so the generic label is no longer needed. Labels: `Basement`, `Washing machine`, `Boiler room`, `Dishwasher`.

<details>
<summary>Not chosen (1)</summary>

- **B, Water leak sensor.** Generic label from [D2](#d2), used while the location was unknown.

</details>

<a name="d5"></a>
### D5: Should alerts for sensors going unavailable or low battery be part of this spec?

Round 2 · topic: Sensor health

**Chosen: A, Yes, add them to this spec.** Removed from Out of scope. The leak alerts (D1-D4) are already implemented; the health alerts are added on top.

> Note: I would like you to also add alerts for sensors going unavailable or low battery to the spec.

Why: A sensor with a dead battery or lost Zigbee connection silently stops leak protection, so it needs its own alert. The same four sensors and labels from [D3](#d3) and [D4](#d4) are used.

<details>
<summary>Not chosen (1)</summary>

- **B, No, keep them out of scope.** Leak alerts only.

</details>

<a name="d6"></a>
### D6: Below which battery level should the alert fire?

Round 2 · from Q3 · topic: Sensor health

**Chosen: A, 20%** (recommended). Leaves weeks to months to replace the battery before the sensor dies.

Why: Battery alert fires when the battery entity of any of the four sensors drops below 20%. Enough time to buy and replace the battery.

<details>
<summary>Not chosen (2)</summary>

- **B, 10%.** Fewer early alerts, but less time to react; some sensors drop from 10% to 0% quickly.
- **C, 30%.** Earliest warning, but batteries get replaced long before they are empty.

</details>

<a name="d7"></a>
### D7: How long must a sensor be `unavailable` before the alert fires?

Round 2 · from Q4 · topic: Sensor health

**Chosen: A, 30 minutes** (recommended). Skips short blips (e.g. a coordinator restart), still alerts the same day.

Why: Offline alert fires when a binary sensor from [D3](#d3) has been `unavailable` for 30 minutes. Short blips such as a coordinator restart are skipped.

<details>
<summary>Not chosen (2)</summary>

- **B, Immediately.** Fastest, but every short drop sends a notification.
- **C, 6 hours.** Very quiet, but a dead sensor goes unnoticed for up to 12 hours in total.

</details>

<a name="d8"></a>
### D8: How loud should the offline and low battery alerts be?

Round 2 · from Q5 · topic: Sensor health

**Chosen: A, Normal push** (recommended). Regular notification like the boiler and ventilation alerts. It does not break Do Not Disturb at night.

Why: Offline and low battery alerts are regular push notifications without the critical sound and without `channel: alarm_stream`. They do not break Do Not Disturb.

<details>
<summary>Not chosen (2)</summary>

- **B, Critical for offline, normal for battery.** An offline sensor means no leak protection, so it gets the critical sound; low battery stays quiet.
- **C, Critical for both.** Same as leak alerts. Hard to miss, but a low battery wakes you up at night.

</details>

<a name="d9"></a>
### D9: Who gets the offline and low battery alerts?

Round 2 · from Q6 · topic: Sensor health

**Chosen: B, notify.notify.** Same target as the leak alerts, every configured phone.

Why: Same target as the leak alerts, so every phone in the household knows that leak protection is degraded.

<details>
<summary>Not chosen (1)</summary>

- **A, notify.mobile_app_michal** (recommended). Only the phone that gets other maintenance alerts (boiler, ventilation); whoever replaces batteries.

</details>

<a name="d10"></a>
### D10: Should the alert repeat while the problem lasts?

Round 2 · from Q7 · topic: Sensor health

**Chosen: B, Daily reminder.** Repeats every day at a fixed time until fixed. Harder to forget, more code.

> Note: Daily reminder at 19:00 (if easier).

Why: First notification when the problem starts (after the delay from [D7](#d7) for offline), then one reminder every day at 19:00 for every sensor that is still offline or below 20%. The reminder reuses the per-sensor tag, so the phone keeps one notification per sensor and problem.

<details>
<summary>Not chosen (1)</summary>

- **A, Once per event** (recommended). One notification when the sensor goes offline or drops below the threshold. The tag keeps one notification per sensor on the phone.

</details>

<a name="d11"></a>
### D11: How should the automation find the battery entity of each sensor?

Round 2 · from Q8 · topic: Sensor health

**Chosen: A, Rename to sensor.water_leak_\*_battery** (recommended). The user renames the 4 battery entities in HA, e.g. `sensor.water_leak_basement_battery`. Plain triggers, consistent with [D3](#d3).

Why: The user renames the four battery entities in the HA UI to `sensor.water_leak_basement_battery`, `sensor.water_leak_washing_machine_battery`, `sensor.water_leak_boiler_room_battery` and `sensor.water_leak_dishwasher_battery`, together with the deploy. The automation uses plain state and numeric_state triggers on these IDs.

<details>
<summary>Not chosen (1)</summary>

- **B, Look up via device template.** A template finds the battery entity through `device_id()` and `device_entities()`. No rename, but a template trigger that is harder to read and debug.

</details>

<a name="d12"></a>
### D12: Should a notification be sent when the sensor is back online or the battery was replaced?

Round 2 · from Q9 · topic: Sensor health

**Chosen: A, No, clear the alert** (recommended). The old notification is removed from the phone (`clear_notification` with the same tag). No extra noise.

Why: When the sensor is available again, or the battery is back at or above 20%, the notification is removed with `message: clear_notification` and the same tag. Without a recovery message no extra notification arrives.

<details>
<summary>Not chosen (2)</summary>

- **B, Yes, send 'back online'.** Confirms the fix, one more notification per event.
- **C, Nothing.** The old notification stays until dismissed by hand.

</details>
