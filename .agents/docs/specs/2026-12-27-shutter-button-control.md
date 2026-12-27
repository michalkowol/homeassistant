---
created: 2026-12-27
updated: 2026-12-27
status: implemented
format: 2
---

# Outside shutters controlled by the living room button

Buttons 1 and 3 of the SONOFF SNZB-01M open and close `cover.outside_shutters`: a hold runs the full travel, a single press makes a small slat angle adjustment.

## Context

Two new Zigbee devices are paired with ZHA: a SONOFF MINI-ZBRBS shutter switch and a SONOFF SNZB-01M four-button remote. The user wants to control the shutters from the remote:

- hold button 1: open fully;
- hold button 3: close fully;
- single press of button 1 or 3: a micro-adjustment in that direction, because these are facade shutters with an adjustable slat angle.

The first versions of the automation `outside_shutters_button_control` (rounds 1-3) had the full travel on a single and then a double press, movement while the button is held and a 500 ms pulse. Round 4 moves the full travel to the hold, leaves double and triple presses without an action and shortens the pulse to 300 ms.

## Facts

### Devices

- Shutters: MINI-ZBRBS, firmware `0x00001005`, IEEE `6c:e4:a4:ff:fe:6c:58:80`, entity `cover.outside_shutters`. Source: user
- Remote: SNZB-01M, firmware `0x00001100`, IEEE `a4:c1:38:10:26:4a:ff:ff`. Button 1 is `event.living_room_button_button_1`, button 3 is `event.living_room_button_button_3`. Source: user

### Remote events

- Button N reports on endpoint N, cluster `0xFC12`. The `zha_event` commands are `single`, `double`, `hold` and `triple`. Source: zha-device-handlers, `zhaquirks/sonoff/snzb01m.py` (dev)
- Cluster `0xFC12` sends no release event. Source: same file
- On firmware `0x00001100`, an 8 s hold of button 1 gave one `hold` while the button was still held, 24 `step` events on cluster `0x0008`, then one `stop` on cluster `0x0008` at the end of the hold. All came from endpoint 1. Source: hardware test in Home Assistant 2026.12.0, [zha-device-handlers#5815](https://github.com/zigpy/zha-device-handlers/issues/5815#issuecomment-7362455164)
- That test covered button 1 only. The `stop` from button 3 is expected on endpoint 3 but is not confirmed. Source: [zha-device-handlers#5889](https://github.com/zigpy/zha-device-handlers/pull/5889)
- In the upstream dev branch the button event entities have single, double and triple press only. Adding the hold is an open pull request. Source: `snzb01m.py` (dev), [zha-device-handlers#5889](https://github.com/zigpy/zha-device-handlers/pull/5889)
- Two quick presses may arrive as one `double` instead of two `single` events. With no action on `double` they do nothing, so repeated micro-adjustments need a short pause between presses. Source: inferred from `snzb01m.py` (dev), not checked on the remote

### Shutters

- ZHA sets the cover state to `opening` or `closing` after an open or close command when the reported position is not already at that end. A stop command clears it. Source: zigpy/zha, `platforms/cover/__init__.py` (dev)
- One user got only 0% and 100% reported until the device was calibrated. Calibration starts from the "Configure cover limits" button in ZHA or by holding the device button for more than 10 s. Source: [zha-device-handlers#4422](https://github.com/zigpy/zha-device-handlers/issues/4422), `mini_zbrbs.py` (dev)
- One user saw opening and closing reported the wrong way round. The advice there was to swap the UP and DOWN wires. Source: [zha-device-handlers#4422](https://github.com/zigpy/zha-device-handlers/issues/4422)
- There is no tilt control for this device. The ZHA quirk has no tilt code and Zigbee2MQTT exposes lift only. Source: `mini_zbrbs.py` (dev), zigbee-herdsman-converters `sonoff.ts`
- One user with a lift and tilt shutter set the window covering type to tilt and lift. The write succeeded, but the device still reported Rollershade. Source: [Home Assistant community](https://community.home-assistant.io/t/configuring-sonoff-zbrbs-as-venetian-blind/986726)
- No source gives a minimum run time or confirms how accurate short open-then-stop movements are. Source: same thread, SONOFF calibration guide

### Repository

- Automations are written in YAML with an `id`, an `alias` and a `mode`. Only `outside_shutters_button_control` uses a cover or `zha_event`. Source: `configuration.yaml`

## Design

One automation in `configuration.yaml`, triggered by `zha_event` and filtered by the remote's `device_ieee`. All gestures use `zha_event`, not the event entities, because those entities do not cover the hold.

| Gesture | Event | Action on `cover.outside_shutters` |
|---|---|---|
| Single press 1 | `single`, endpoint 1 | `cover.stop_cover` if moving, otherwise a pulse: `cover.open_cover`, delay, `cover.stop_cover` |
| Single press 3 | `single`, endpoint 3 | `cover.stop_cover` if moving, otherwise a pulse: `cover.close_cover`, delay, `cover.stop_cover` |
| Hold 1 | `hold`, endpoint 1 | `cover.open_cover`, also while moving |
| Hold 3 | `hold`, endpoint 3 | `cover.close_cover`, also while moving |
| Release, double press, triple press | `stop`, `double`, `triple` | none |

- "Moving" means the cover state is `opening` or `closing`.
- Keep `mode: queued`, so a press during a pulse is handled after the pulse and is never dropped.
- The delay is a fixed 300 ms in the automation ([D6](#d6)).
- The automation has no triggers for `double`, `triple`, `step` and `stop`. A release must not stop the shutters, otherwise the full travel would not finish.

### Checks on the device

- Hold buttons 1 and 3 and release them. The full travel must continue after the release.
- Confirm that a hold sends only one `hold`, without an extra `single`, which would stop the shutters.
- Check the 300 ms pulse on the shutters and correct it in `configuration.yaml` if needed. Zigbee latency can make repeated pulses differ slightly.
- Confirm that the shutters are calibrated and that open and close move them in the right direction.

## Out of scope

- Buttons 2 and 4.
- Setting an exact slat angle. The device does not report it.
- Schedules and dashboard cards for the shutters.

## Decision log

<a name="d1"></a>
### D1: A short press of 1 or 3 starts the full travel. How should it be stopped halfway?

Round 1 · from Q1 · amended by [D4](#d4)

**Chosen: B, Press 1 or 3 again.** Pressing 1 or 3 during movement stops the shutters. Buttons 2 and 4 stay free, but it depends on ZHA reporting opening/closing correctly.

Why: Keeps buttons 2 and 4 free. Either button stops the movement, whatever its direction. The next press starts a new full travel.

<details>
<summary>Not chosen (2)</summary>

- **A, Button 2 = stop** (recommended). A short press of button 2 always stops the shutters. Simple and independent of the reported state, but uses up button 2.
- **C, No separate stop.** Exactly as described in the request. Movement can only be interrupted by holding and releasing 1 or 3, or from Home Assistant.

</details>

<a name="d2"></a>
### D2: What is the entity_id of the shutters (MINI-ZBRBS) in Home Assistant?

Round 1 · from Q2

**Chosen: Other.**

> Note: cover.outside_shutters is the shutters, button 1 is event.living_room_button_button_1 and button 3 is event.living_room_button_button_3.

Why: The automation controls `cover.outside_shutters`. The event entities identify the buttons, but the triggers use `zha_event` from the same remote, because the hold and the release are only available there.

<details>
<summary>Not chosen (2)</summary>

- **A, Provide it at implementation.** The spec records the entity_id as a missing value to fill in before the automation is deployed.
- **B, cover.sonoff_mini_zbrbs.** Likely default name, not verified.

</details>

<a name="d3"></a>
### ~~D3: MINI-ZBRBS has no slat angle control in ZHA, so the micro-adjustment after a single press is a short motor run and a stop. How should its size be set?~~

Round 2 · from Q3 · superseded by [D5](#d5)

**Chosen: A, Time from a slider, starting at 0.5 s** (recommended). A timed pulse from an input_number, adjustable in Home Assistant without editing YAML. Easy to tune the angle live, at the cost of one extra entity.

Why: The right pulse length depends on the motor and has to be found on the shutters, so it must be easy to change.

<details>
<summary>Not chosen (2)</summary>

- **B, Fixed 0.5 s in YAML.** Simplest, no extra entity. Every correction needs a file edit and an automation reload.
- **C, Position step of 1-2%.** Uses cover.set_cover_position instead of time. Needs calibration and accurate position reports, and 1% may be too large a step for the slats.

</details>

<a name="d4"></a>
### D4: What should a single press of 1 or 3 do while the shutters are in full travel after a double press?

Round 2 · from Q4 · amended by [D7](#d7), [D8](#d8) · amends [D1](#d1)

**Chosen: A, Stop the shutters** (recommended). As now: either button stops the movement and the next press makes a micro-adjustment. A double press during movement starts the full travel in the chosen direction.

Why: Keeps the stop from [D1](#d1). What changes is the gesture that starts the full travel (double press) and what the next single press does (micro-adjustment).

<details>
<summary>Not chosen (2)</summary>

- **B, Stop and make a micro-adjustment.** One press stops and corrects the angle in the button's direction at once. Faster, but a plain stop always changes the angle too.
- **C, Ignore.** The full travel always runs to the end. It can only be interrupted by holding and releasing 1 or 3, or from Home Assistant.

</details>

<a name="d5"></a>
### ~~D5: Can everything stay in `configuration.yaml` without adding `input_number.outside_shutters_pulse_duration`?~~

Round 3 · superseded by [D6](#d6)

**Chosen: A, Yes, fixed 500 ms in the automation** (recommended). No extra entity and no value to set by hand after the deployment. Every correction needs a file edit and an automation reload.

Why: The duration is tuned once and then stays the same, so a separate entity is not needed.

<details>
<summary>Not chosen (1)</summary>

- **B, No, keep the slider.** As in [D3](#d3).

</details>

<a name="d6"></a>
### D6: How long is the micro-adjustment pulse after a single press?

Round 4

**Chosen: A, 300 ms.** A fixed value in the automation instead of 500 ms.

> Note: Let the pulse be 300 ms.

Why: The user's decision, given in the request. The duration stays fixed in `configuration.yaml`, without a helper, as in [D5](#d5).

<a name="d7"></a>
### D7: What does a long hold of button 1 or 3 do?

Round 4 · amends [D4](#d4)

**Chosen: A, Open or close fully.** The movement runs to the end also after the button is released. A single press of 1 or 3 stops it.

> Note: A long hold is max open, max close.

Why: The user's decision, given in the request. It replaces the double press as the gesture for the full travel and the movement only while the button is held. The stop with a single press from [D4](#d4) stays.

<a name="d8"></a>
### D8: What do double and triple presses do?

Round 4 · amends [D4](#d4)

**Chosen: A, Nothing.** Both gestures stay without an action.

> Note: Double and triple presses are not set.

Why: The user's decision, given in the request. The hold takes over the full travel ([D7](#d7)).
