# Draft: shutter selection 1-5 and all-shutters control from the SNZB-01M remote

Status: draft, on hold until all shutters are connected. Written on 2026-12-28.

Buttons 2 and 4 select the shutter that buttons 1 and 3 control. Holding button 2 opens all shutters. Holding button 4 closes all shutters except no. 2, the terrace exit.

## Gestures

| Gesture | Action |
|---|---|
| Single press 1 / 3 | Stop while moving, otherwise a 300 ms micro-adjustment of the selected shutter up / down |
| Hold 1 / 3 | Fully open / close the selected shutter, including no. 2 |
| Single press 2 | Select the next shutter, wrapping around (5 to 1) |
| Single press 4 | Select the previous shutter, wrapping around (1 to 5) |
| Hold 2 | Fully open shutters 1-5 |
| Hold 4 | Fully close shutters 1, 3, 4 and 5 |

- Shutter 2 is the terrace exit. Closing it always requires selecting it first.
- Holding 2 or 4 does not change the selected shutter.

## Facts

- The automation `outside_shutters_button_control` in `configuration.yaml` handles `single` and `hold` of buttons 1 and 3, only for `cover.outside_shutters`. Buttons 2 and 4 are free.
- Remote: SONOFF SNZB-01M, IEEE `a4:c1:38:10:26:4a:ff:ff`, connected through ZHA. Button N reports as `zha_event` on endpoint N with the commands `single`, `double`, `triple` and `hold`.
- Only one shutter is known in the configuration. The other four are not in the repository yet.
- The remote has no display and does not remember a selection, so Home Assistant has to store it.

## Open questions

None of these is decided yet. The recommended option comes first.

1. **What are the entity IDs of shutters 1-5?** The number sets the selection order.
   - A (recommended): `cover.outside_shutters_1` to `cover.outside_shutters_5`. The current `cover.outside_shutters` is renamed too.
   - B: a custom list of 5 entity IDs, in order from 1 to 5.
2. **Where is the selected shutter stored?**
   - A (recommended): an `input_select` in `configuration.yaml`. It has built-in next and previous with wrap-around.
   - B: an `input_number` from 1 to 5. The wrap-around has to be calculated in a template.
3. **What happens to the selection when the remote is not used for a while?**
   - A (recommended): it returns to shutter 1 after 5 minutes, so counting always starts from 1 and the terrace does not stay selected by accident.
   - B: the last selection stays.
4. **How is the selected shutter shown?**
   - A (recommended): only in Home Assistant.
   - B: the selected shutter makes a short move up and down. The slats may not return to exactly the same angle.
   - C: a phone notification.
5. **What do quick double and triple presses of 2 and 4 do?** The remote may report quick presses as one `double` or `triple`.
   - A (recommended): they move the selection by 2 or 3.
   - B: nothing.
6. **How are all moving shutters stopped?**
   - A (recommended): a single press of 1 or 3 stops every moving shutter.
   - B: a single press of 1 or 3 stops only the selected shutter.

## Before resuming

- Pair and calibrate all five shutters, and check that open and close move each one in the right direction.
- Assign the numbers 1-5, with no. 2 as the terrace exit, and note the entity IDs.

## Out of scope

- Schedules and dashboard cards.
- A door sensor on the terrace exit.

## Related files in the Home Assistant repository

- `.agents/docs/specs/2026-12-27-shutter-button-control.md`: spec of buttons 1 and 3.
- `.agents/docs/specs/2026-12-28-shutter-selection-buttons.html`: the same draft in Polish, with a form for the answers.
