---
created: 2026-12-03
updated: 2026-12-03
status: implemented
format: 2
---

# Going to office button

A heating dashboard button that sets only the office thermostat to 19°C when the user leaves for the office.

## Context

On office days the home office does not need heating, but the rest of the house does. "Leaving home" lowers every room, so the user needs a button that lowers only the office.

## Facts

- Heating buttons are `type: button` cards in the heating buttons grid. Each one calls a script with `perform-action`, has a `confirmation` text, `show_state: false` and `grid_options.columns: 6`. Source: `dashboards/heating.yaml` lines 35-91
- Each button has its own script in `scripts.yaml` with `alias`, `description`, `icon` and `mode: single`. Source: `scripts.yaml`
- `zuzia_home` is the closest pattern: one `climate.set_temperature` on one thermostat. Source: `scripts.yaml` lines 92-103, commit `8bb875b`
- The office thermostat is `climate.office_thermostat`, range 15-23°C. Source: `configuration.yaml`, Office Thermostat
- "Back home" restores scheduled temperatures for all rooms, including the office. Source: `scripts.yaml`, `back_home`

## Out of scope

- Restoring the office temperature automatically. The scheduler or "Back home" does it.
- Changing any other room.

## Decision log

<a name="d1"></a>
### D1: What label should the new button have?

Round 1 · topic: Dashboard

**Chosen: A, Going to office** (recommended). Short label that matches the other buttons ("Leaving home", "Back home", "Zuzia home").

Why: Consistent with the existing button labels.

<details>
<summary>Not chosen (2)</summary>

- **B, Off to the office.** Sounds more natural, but is longer.
- **C, Office away.** Shortest, but less clear.

</details>

<a name="d2"></a>
### D2: Which icon should the button have?

Round 1 · topic: Dashboard

**Chosen: A, mdi:briefcase-outline** (recommended). A briefcase, clearly associated with work.

Why: Clearly about work, distinct from the home icons.

<details>
<summary>Not chosen (2)</summary>

- **B, mdi:office-building-outline.** An office building. Less associated with the home office whose temperature is lowered.
- **C, mdi:car.** A car, meaning leaving. Easy to confuse with "Leaving home".

</details>
