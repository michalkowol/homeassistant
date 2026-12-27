---
created: 2026-11-28
updated: 2026-11-28
status: implemented
format: 2
---

# Reqnet supply airflow stops at 310 m³/h

The reQ V.550 heat recovery unit should deliver up to 550 m³/h of supply air, but the airflow does not go above 310 m³/h. Find the cause and decide what to change in Home Assistant.

## Context

The Reqnet reQ V.550 heat recovery unit is integrated with HA over MQTT. Its airflow is driven by the CO2 automation, which sets a symmetric airflow in manual mode every 5 minutes. The user sees that the supply airflow does not go above 310 m³/h, although the unit should deliver 550 m³/h.

The Reqnet WiFi module (`192.168.1.13`) exposes a local HTTP API with the same data that goes to MQTT. The diagnosis is based on one reading from this API.

### Diagnosis

**Cause: duct system resistance (H1).** HA requests 530 m³/h, the unit's maximum is set to 550, and both fans run at 100% while delivering only 320 / 310 m³/h. The controller does not cap anything, the fans cannot push more air through the duct system.

- **H1. Duct system resistance.** Confirmed: both fans ran at 100. After the filter change extract reached 520 m³/h at 84, supply 420 m³/h still at 100.
- **H2. Setpoint from the CO2 automation.** Rejected: manual mode, setpoint 530 / 530.
- **H3. Airflow limit in the Reqnet service settings.** Rejected: the fans run at 100%, not below. The unit's maximum supply airflow is 550.
- **H4. Frost protection.** Rejected: the anti-freeze system is inactive, supply 320 and extract 310 are balanced.

What to check physically, cheapest first: filters (the counter shows 82 days to replacement, but it only counts time, it does not measure clogging), the intake and exhaust grilles (leaves, frost at +0.7°C), dampers and diffusers, crushed flexible ducts. Compare the operating point (320 m³/h at about 100 Pa) with the fan curve from the reQ V.550 datasheet. If everything is clean and the point lies on the curve, the duct system simply has too much pressure loss for 550 m³/h and it has to be reported to the installer. Reqnet also has a "Pomiar wydajności" (airflow measurement) mode that calibrates the airflow reading.

The effect shows in CO2: 1590 ppm with the ventilation at maximum.

## Facts

- Unit: Reqnet reQ V.550 HRV / ERV. Source: `configuration.yaml:506`
- The `number.ustaw_manual_symetrycznie` entity has `min: 100`, `max: 530` and sends the same value as supply and extract to `ManualMode`. Source: `configuration.yaml:677-694`
- The state of this entity reads `Values[6]` (extract setpoint), while the "Nastawa nawiewu (Manual)" sensor reads `Values[5]`. Source: `configuration.yaml:571-585`, `681`
- The CO2 automation sets these levels: night 220 / 280 / 350 / 450 / 530, day 170 / 220 / 290 / 370 / 450 / 530, airing at 2:00 530. None of the levels is 310. Source: `configuration.yaml:421-475`
- The levels were raised recently (maximum from 350-400 to 530). Source: commit `746cbee`
- HA has diagnostic sensors: supply and extract airflow (`Values[3]`, `[4]`), fan power (`[65]`, `[66]`), work mode (`[10]`), intake and supply temperatures, days to filter replacement (`[83]`), error status (`[40]`). Source: `configuration.yaml:492-648`
- Existing automations notify through `notify.notify` and `notify.mobile_app_michal`. Source: `configuration.yaml:331`, `370`, `388`, `406`
- The `Values` indexes are described in the Reqnet API documentation. The documentation counts from 1 and `value_template` in HA counts from 0, so position N in the documentation is `Values[N-1]`. The mapping in `configuration.yaml` is correct. Source: [Instalator365, CurrentWorkParameters](https://portal.inprax.pl/REQNET/PokazSzczegolyAPI?ID_API=2259585&REQ_IZZI=0)
- Live reading: mode 8 (manual), supply and extract setpoint 530 / 530, supply airflow 320, extract 310 m³/h. Source: `GET http://192.168.1.13/API/RunFunction?name=CurrentWorkParameters`, 2026-11-28, `Values[3-6]`, `[10]`
- Supply and extract fan work value (scale 1-100): 100 / 100. Fan power: 149 / 149. Source: same reading, `Values[65-66]`, `[81-82]`
- Supply pressure 99, extract 114. In the documentation example, at 90 m³/h the pressures are 20 / 25. Source: same reading, `Values[75-76]`; example in the API documentation
- After the filter change on 2026-11-28 (setpoint still 530 / 530): supply 320 → 420 m³/h at fan work value 100 → 100, extract 310 → 520 m³/h at fan work value 100 → 84, fan power 149 / 149 → 149 / 104, pressure 99 / 114 → 168 / 231, CO2 1620 ppm, filter counter 82 → 90 days, no error. Source: `GET http://192.168.1.13/API/RunFunction?name=CurrentWorkParameters`, 2026-11-28, after the filter change
- The pressure values rose together with the airflow, roughly with its square (supply: airflow ratio² 1.72, pressure ratio 1.70). They behave like the differential pressure of the airflow measurement, not like duct resistance, so they do not indicate clogging by themselves. Source: both readings above
- The extract side was limited by the filter: after the change it reaches 520 m³/h with fan headroom. The supply side still runs at 100% and delivers 420 m³/h, so it is still restricted (intake grille, supply-side ducts or diffusers) or at the limit of the fan curve. Source: both readings above
- Maximum supply airflow set in the unit: 550 m³/h. The controller has no lower limit. Source: same reading, `Values[1]`
- Pre-heater, anti-freeze and anti-condensation systems are inactive (0 / 0 / 0). Error code 0, message code 0. Source: same reading, `Values[72-74]`, `[40-41]`
- CO2 1590 ppm, humidity 49%, intake +0.7°C, supply 16.4°C, extract 21.7°C, exhaust 5.0°C, bypass closed (automatic mode), 82 days to filter replacement. Source: same reading, `Values[7-8]`, `[39]`, `[55-58]`, `[83]`
- Documentation positions 64-65 (`Values[63-64]`, "duct resistance in Pa") show 320 / 310, exactly the airflows. The documentation's description most likely does not match this firmware version, so these positions are not used. Source: same reading
- The WiFi module is an MQTT client, not a broker. It sends data to Mosquitto in HA (`MQTTStatus: true`), and port 1883 on `192.168.1.13` is closed. WiFi module version 98, board 9.25, WiFi signal -49 dBm. Source: `http://192.168.1.13/API/RunFunction?name=API`
- The repository has no Reqnet service settings (airflow limit, frost protection), they live only in the unit or the Reqnet app. Source: `configuration.yaml`

## Out of scope

- Changing the CO2 thresholds in the automation (apart from the maximum).
- Adjusting the physical duct system (diffusers, ducts) - this is work at home or for the installer, not in HA.

## Decision log

<a name="d1"></a>
### D1: What is "Moc wentylatora nawiew" (supply fan power) when "Przepływ nawiewu" (supply airflow) is stuck at 310 m³/h?

Round 1 · from Q1 · topic: Diagnosis · outcome: dropped

Why: Read from the Reqnet API: 100% / 100%. The question became a fact.

<details>
<summary>Options (3)</summary>

- **A, About 100%** (recommended). The fan cannot do more: duct system resistance (filters, ducts, diffusers, intake/exhaust). See hypothesis H1.
- **B, Clearly below 100%.** The fan has headroom, so the airflow is limited by the setpoint or the controller (H2-H4).
- **C, I don't know, I'll check and add it in the note.** Write the reading from the "Rekuperator" device card or from history in the note.

</details>

<a name="d2"></a>
### D2: What are "Aktualny tryb pracy" (work mode) and "Nastawa nawiewu (Manual)" (supply setpoint) at that time?

Round 1 · from Q2 · topic: Diagnosis · outcome: dropped

Why: Read from the Reqnet API: manual mode, setpoint 530 / 530.

<details>
<summary>Options (3)</summary>

- **A, Manual, setpoint 530** (recommended). HA requests 530 and the unit delivers 310, so the limit is in the unit or the duct system.
- **B, Manual, setpoint below 530.** The airflow comes from the level picked by the CO2 automation, not from a limit (H2).
- **C, Smart or another mode.** The airflow is driven by the Reqnet algorithm with its own limits, not by HA.

</details>

<a name="d3"></a>
### D3: What does "Przepływ wyciągu" (extract airflow) show at the same time?

Round 1 · from Q3 · topic: Diagnosis · outcome: dropped

Why: Read from the Reqnet API: supply 320, extract 310 m³/h.

<details>
<summary>Options (2)</summary>

- **A, Also about 310** (recommended). Both fans are limited the same way: duct system resistance or an airflow limit in the service settings (H1, H3).
- **B, Clearly higher than supply.** The imbalance points to frost protection (H4). Write "Temperatura czerpni" (intake temperature) in the note.

</details>

<a name="d4"></a>
### D4: Raise the HA limit from 530 to 550 m³/h?

Round 1 · from Q4 · topic: Home Assistant

**Chosen: B, Raise to 550 now.** Full range from the datasheet. Requires changing `max` and the 530 levels in the automation.

Why: HA should be able to request the unit's full rated airflow (550, also the maximum set in the unit). Today it changes nothing, but once the duct system is cleared HA will not be the limit.

<details>
<summary>Not chosen (1)</summary>

- **A, Keep 530** (recommended). The change does not add a single m³/h. Come back to it when the airflow reaches 530 after the duct system is cleared.

</details>

<a name="d5"></a>
### D5: Should the "Włącz Tryb Manualny (Symetrycznie)" entity show the supply setpoint instead of the extract setpoint?

Round 1 · from Q5 · topic: Home Assistant

**Chosen: A, Yes, read Values\[5\]** (recommended). The slider shows what applies to supply, which is what we care about.

Why: Recommended option accepted. If the unit ever caps only the supply setpoint, the slider will show it.

<details>
<summary>Not chosen (1)</summary>

- **B, No, keep it.** In symmetric mode both setpoints are equal anyway (now 530 / 530).

</details>

<a name="d6"></a>
### D6: Add an HA notification when the fans run at 100% and the airflow is far below the setpoint?

Round 1 · from Q6 · topic: Home Assistant

**Chosen: A, Yes, phone notification** (recommended). Clogged filters or intake show up right away, not only through high CO2.

Why: Recommended option accepted. Trigger as proposed in the question: supply fan work value 100 and supply airflow below 80% of the supply setpoint for 30 minutes. Uses existing sensors only.

<details>
<summary>Not chosen (1)</summary>

- **B, No.** The filter counter and the CO2 sensor are enough.

</details>

<a name="d7"></a>
### ~~D7: Add HA sensors for supply and extract pressure?~~

Round 1 · from Q7 · topic: Home Assistant · superseded by [D8](#d8)

**Chosen: A, Yes, two MQTT sensors** (recommended). Two short entries in `configuration.yaml`, a chart before and after a filter change.

Why: Recommended option accepted. Documentation positions 76-77, i.e. `Values[75]` and `[76]` (now 99 / 114). Rising pressure at the same airflow means clogged filters or intake, and after cleaning it shows right away whether it helped.

<details>
<summary>Not chosen (1)</summary>

- **B, No.** The one-off API reading was enough for the diagnosis.

</details>

<a name="d8"></a>
### D8: D7 assumed that rising pressure means clogged filters. After the filter change the pressure rose together with the airflow (99 / 114 → 168 / 231), so it is rather the airflow measurement, not duct resistance. What to do with D7?

Round 2 · topic: Home Assistant

**Chosen: A, Withdraw D7** (recommended). The sensors would repeat the information from the airflow sensors. Clogged filters are detected by the notification from [D6](#d6).

Why: The rationale of [D7](#d7) turned out to be wrong. No pressure sensors are added.

<details>
<summary>Not chosen (1)</summary>

- **B, Keep D7.** Two cheap sensors for history. Could help in a conversation with the installer, although they say little about filters.

</details>
