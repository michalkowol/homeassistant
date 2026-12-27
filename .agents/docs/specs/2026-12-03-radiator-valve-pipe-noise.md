---
created: 2026-12-03
updated: 2026-12-03
status: implemented
format: 2
---

# Pipe noise when radiator valve actuators switch

When the boiler runs for underfloor heating and the number of open radiators changes from 0 to 1 or from 1 to 0, the pipes vibrate and "trumpet" while the thermoelectric actuator opens or closes. Solution: during the actuator travel on a 0↔1 transition the boiler (and with it the pump) is turned off ([D1](#d1)).

## Context

Underfloor heating and radiators share one boiler. When only underfloor heating calls for heat, the boiler runs and all radiator valves are closed. Every 0↔1 transition of open radiators makes the pipes vibrate with a "trumpet" sound while the thermoelectric actuator moves. Transitions with more than one open radiator are quiet (user report).

Hypothesis: the actuator moves the valve slowly (3-5 min). When it is the only open valve on the radiator circuit, the full pump differential pressure goes through the gap of an almost closed valve plug, which starts to vibrate. With 1↔2 radiators the second valve provides flow. The boiler pump is inside the boiler, so turning the boiler off removes the pressure during the actuator travel.

## Facts

### Valves and thermostats

- Every room is a `generic_thermostat` that switches a valve actuator on a Tuya 8ch strip directly. Source: `configuration.yaml` lines 79-195
- There are 9 thermostats. They have `cold_tolerance: 0.2`, `hot_tolerance: 0.5` and no `min_cycle_duration`. Source: `configuration.yaml` lines 79-195
- Radiator valves: `listwa_gorna_switch` (bedroom), `listwa_dolna_switch_5` (Zuzia), `listwa_gorna_switch_3` (Madzia), `listwa_dolna_switch_3` (Piotrek), `listwa_dolna_switch_8` (bathroom ground floor), `listwa_dolna_switch_4` (bathroom 1st floor), `listwa_dolna_switch_7` (bathroom 2nd floor), `listwa_gorna_switch_2` (office), `listwa_dolna_switch_6` (small guest room), `listwa_dolna_switch_2` (large guest room). Source: user
- `listwa_dolna_switch_7`, `_6` and `_2` have no thermostat in the configuration. Source: `configuration.yaml` lines 79-195
- The guest room radiator heads (`listwa_dolna_switch_6`, `listwa_dolna_switch_2`) are often throttled to 2 (of 5), so they give little flow when open. Source: user
- The bathroom 2nd floor radiator head (`listwa_dolna_switch_7`) is often set to 2-3 (of 5). Source: user
- The bathroom thermostats control a group of underfloor loop + radiator. Ground floor: `listwa_gorna_switch_6` + `listwa_dolna_switch_8`. 1st floor: `listwa_gorna_switch_7` + `listwa_dolna_switch_4`. Max 25°C. Source: `configuration.yaml` lines 65-77, 171-195
- Underfloor heating: valves `listwa_gorna_switch_4` (kitchen), `_5` (vestibule), `_6`, `_7` (bathrooms), underfloor pump `listwa_gorna_switch_8`. Source: `configuration.yaml` lines 55-62, 222-256

### Boiler

- Automation `radiator_heating_pump_control` (`mode: restart`) turns on `listwa_dolna_switch` (boiler) 6 min after any radiator valve or the underfloor pump is `on`, and turns it off immediately when all of them are `off`. Source: `configuration.yaml` lines 258-320
- The underfloor pump starts 6 min after an underfloor valve opens, so the boiler starts about 12 min after underfloor demand. Source: `configuration.yaml` lines 222-256
- The 6 min delay was added so the actuators finish opening before the pump starts. Source: commit `6ce5503`
- The circulation pump is inside the boiler and does not run when the boiler is off (`listwa_dolna_switch` `off`). Source: user

### Physics (assumptions)

- NC thermoelectric actuators open in about 3 min and close (cool down) in about 4-5 min, so this is not classic water hammer but valve vibration at a small opening and high differential pressure. Source: typical thermoelectric actuator datasheets
- The configuration assumes NC actuators (`on` = open). Source: `configuration.yaml`, thermostat `heater`

## Out of scope

- Changes to the heating curve and flow temperature.
- Noise on the underfloor circuit.
- Changes to the hydraulic installation (overflow valve, pump settings) and a bypass radiator, see [D1](#d1) and [D6](#d6).

## Decision log

<a name="d1"></a>
### D1: Which way do we go?

Round 1 · from Q1 · topic: Direction

**Chosen: Other: pause the boiler on 0↔1.** Turn off the boiler while the actuator moves.

> Note: I'd like you to turn off the boiler when we have a 0 -> 1 and 1 -> 0 transition. The boiler has a pump. When it is off, the pump does not run.

Why: The pump is inside the boiler, so turning the boiler off removes the differential pressure from the valve while the actuator moves. It removes the cause of the noise without extra heat in any room and without an installer. The cost is a short break in the underfloor supply.

<details>
<summary>Not chosen (4)</summary>

- **D, Software now + hydraulics later** (recommended). A bypass radiator in HA removes the symptom right away, and an overflow valve / pump settings remove the cause. Costs some heat in one room until the installer visits.
- **A, Software only: bypass radiator.** One chosen radiator is always open while the boiler runs, so the circuit never has 0 open valves. No changes to the installation, but that room gets extra heat.
- **B, Software only: hold the last radiator.** When the last radiator should close and underfloor heating is still running, it stays open until the boiler stops. Fixes only 1→0, 0→1 is still noisy and the room overheats.
- **C, Hydraulics only.** Overflow (differential) valve on the radiator circuit, lower pump speed / constant differential pressure mode. Removes the cause with no HA changes, but needs an installer.

</details>

<a name="d2"></a>
### D2: Should we limit how often radiator valves switch?

Round 1 · from Q5 · topic: Thermostats

**Chosen: A, Yes, 10 min** (recommended). The actuator needs a few minutes for a full stroke anyway, shorter cycles only jerk the valve.

Why: Fewer 0↔1 transitions mean fewer boiler pauses from [D1](#d1).

<details>
<summary>Not chosen (2)</summary>

- **B, Yes, 20 min.** Even fewer switches, bigger temperature swings.
- **C, No.** Only the 0.2 / 0.5°C hysteresis stays.

</details>

<a name="d3"></a>
### D3: Which radiator should be the bypass?

Round 1 · from Q2 · topic: Bypass · outcome: dropped

Why: The bypass was not chosen in [D1](#d1).

<details>
<summary>Options (3)</summary>

- **A, Bathroom 1st floor (listwa_dolna_switch_4)** (recommended). Bathrooms have max 25°C and already heat with the radiator together with underfloor heating, so extra heat does not hurt there.
- **B, Bathroom ground floor (listwa_dolna_switch_8).** As above, but the ground floor also has an underfloor loop on the same group (listwa_gorna_switch_6), so it overheats more easily.
- **C, Radiator without a thermostat (listwa_dolna_switch_2/6/7).** These switches start the boiler but have no thermostat.

</details>

<a name="d4"></a>
### D4: When is the bypass open?

Round 1 · from Q3 · topic: Bypass · outcome: dropped

Why: The bypass was not chosen in [D1](#d1).

<details>
<summary>Options (2)</summary>

- **A, Always when there is boiler demand** (recommended). The bypass opens with the first valve and closes after the boiler stops.
- **B, Only when no other radiator is open.** Less extra heat, much more logic.

</details>

<a name="d5"></a>
### D5: What if the bypass room overheats?

Round 1 · from Q4 · topic: Bypass · outcome: dropped

Why: The bypass was not chosen in [D1](#d1).

<details>
<summary>Options (3)</summary>

- **A, Safety limit** (recommended). The bypass closes above a threshold.
- **B, Ignore.** The bypass is always open while the boiler runs.
- **C, Rotate two bathrooms.** The bypass moves to the other bathroom.

</details>

<a name="d6"></a>
### D6: What should the installer do?

Round 1 · from Q6 · topic: Hydraulics · outcome: out-of-scope

Why: Hydraulics were not chosen in [D1](#d1). Comes back if the boiler pause does not remove the noise.

<details>
<summary>Options (4)</summary>

- **A, Overflow (differential) valve on the radiator circuit** (recommended). The standard fix for this problem.
- **B, Lower pump speed / Δp-v mode** (recommended). Lower differential pressure across an almost closed valve.
- **C, Check valve presets and flow direction.** A valve mounted against the flow vibrates when closing.
- **D, Bleed the installation.** Air amplifies noise.

</details>

<a name="d7"></a>
### D7: How long does the boiler stay off on a 0↔1 transition?

Round 2 · from Q7 · topic: Boiler pause

**Chosen: A, 6 min for both directions** (recommended). Same as the current boiler start delay, which works and leaves margin for closing. One constant.

Why: One proven value that covers the slower closing stroke.

<details>
<summary>Not chosen (2)</summary>

- **B, 4 min for both directions.** Shorter break for underfloor heating, but closing may not fit.
- **C, Separate: 0→1 4 min, 1→0 6 min.** Matches actuator physics, two constants to maintain.

</details>

<a name="d8"></a>
### D8: What if another valve changes during the pause?

Round 2 · from Q8 · topic: Boiler pause

**Chosen: A, Restart the pause on every change** (recommended). The boiler starts only when no actuator is moving. Works like the current `mode: restart`. A series of changes can keep the boiler off longer.

Why: Matches the existing `mode: restart` automation and keeps the logic simple.

<details>
<summary>Not chosen (1)</summary>

- **B, New pause only on another 0↔1.** A 1↔2 change does not extend the pause. Shorter stops, but logic with two timers.

</details>

<a name="d9"></a>
### D9: Should `listwa_dolna_switch_2`, `_6`, `_7` count as radiators?

Round 2 · from Q9 · topic: Boiler pause

**Chosen: A, Yes, count them** (recommended). If they are radiator valves, opening them also changes the 0↔1 state. Safer to count them.

> Note: Radiators: listwa_gorna_switch (Bedroom), listwa_dolna_switch_5 (Zuzia), listwa_gorna_switch_3 (Madzia), switch.listwa_dolna_switch_3 (Piotrek), switch.listwa_dolna_switch_8 (Bathroom (ground floor)), switch.listwa_dolna_switch_4 (Bathroom (1st floor)), switch.listwa_dolna_switch_7 (Bathroom (2nd floor)), switch.listwa_gorna_switch_2 (Office), switch.listwa_dolna_switch_6 (Guest room (small)), switch.listwa_dolna_switch_2 (Guest room (large))

Why: All 10 switches are radiator valves, so all of them define the "0 open radiators" state. Narrowed in [D13](#d13).

<details>
<summary>Not chosen (1)</summary>

- **B, No, skip them.** If they are unused outputs or something other than radiator valves.

</details>

<a name="d10"></a>
### D10: Which thermostats get `min_cycle_duration: 10 min`?

Round 2 · from Q10 · topic: Thermostats

**Chosen: A, All 9** (recommended). One rule. Underfloor heating has high inertia, so 10 min does not hurt it.

Why: One consistent rule for every thermostat.

<details>
<summary>Not chosen (1)</summary>

- **B, Only those with a radiator (5 rooms + 2 bathrooms).** Kitchen and vestibule stay unchanged.

</details>

<a name="d11"></a>
### D11: Should we add a switch to disable the pause?

Round 2 · from Q11 · topic: Boiler pause

**Chosen: A, No** (recommended). Fewer entities. Disabling means turning the automation off in the UI.

Why: The automation can be turned off in the UI if needed.

<details>
<summary>Not chosen (1)</summary>

- **B, Yes, an input_boolean on the dashboard.** Easy to compare the noise with and without the pause.

</details>

<a name="d12"></a>
### D12: How does the boiler come back if Home Assistant restarts during the pause?

Round 3 · topic: Boiler pause

**Chosen: A, Re-evaluate demand on Home Assistant start** (recommended). Add a `homeassistant` `start` trigger to `radiator_heating_pump_control`, so the boiler turns on 6 min after start if any valve or the underfloor pump is `on`.

Why: The pause turns the boiler off while there is demand, and a restart kills the 6 min delay that would turn it back on.

<details>
<summary>Not chosen (1)</summary>

- **B, Do nothing.** The boiler stays off until the next valve change, possibly for hours.

</details>

<a name="d13"></a>
### D13: Should the guest room radiators (`listwa_dolna_switch_6`, `listwa_dolna_switch_2`) count toward the 0↔1 state?

Round 4 · topic: Boiler pause · amended by [D14](#d14)

**Chosen: A, No, leave them out of the count.** Their thermostatic heads are often throttled to 2 (of 5), so an open guest room valve gives little flow and does not protect the next valve from vibrating. They still count as boiler demand.

> Note: I'd like switch.listwa_dolna_switch_6 and switch.listwa_dolna_switch_2 not to be taken into account, because they are often throttled to 2 (of 5).

Why: A throttled valve does not relieve the differential pressure, so the count of open radiators uses only the other 8 valves. Changes to `_6` and `_2` do not pause the boiler, but still restart the 6 min start delay ([D8](#d8)).

<details>
<summary>Not chosen (1)</summary>

- **B, Yes, keep counting them.** As in [D9](#d9).

</details>

<a name="d14"></a>
### D14: Should the bathroom 2nd floor radiator (`listwa_dolna_switch_7`) count toward the 0↔1 state?

Round 5 · topic: Boiler pause · amends [D13](#d13)

**Chosen: A, No, leave it out of the count like the guest rooms.** Its thermostatic head is often set to 2-3 (of 5), so an open valve gives little flow and does not protect the next valve from vibrating. It still counts as boiler demand.

> Note: Add switch.listwa_dolna_switch_7 to the radiators that are often set to 2-3.

Why: Same reason as [D13](#d13): a throttled valve does not relieve the differential pressure. The count of open radiators uses the remaining 7 valves. Changes to `_7` do not pause the boiler, but still restart the 6 min start delay ([D8](#d8)).

<details>
<summary>Not chosen (1)</summary>

- **B, Yes, keep counting it.** As in [D9](#d9).

</details>
