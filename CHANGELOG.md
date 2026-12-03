# Changelog

## 0.2.4

For Home Assistant 2026.12.

- **Period totals no longer clutter the new meter list.** Home Assistant 2026.12 lists energy meters that are not on the Energy dashboard yet under **Settings → Energy**. It offered every daily, weekly, monthly and annual total as a meter of its own, up to four per source. Each period total now names its source's kWh total in a `source` attribute, as a utility meter does, so Home Assistant leaves it out once that total is on the dashboard. The attribute follows the total if its entity ID is renamed.
- **Protected totals can be added from that list.** A Protected source's total now appears there with an **Add** button, so you no longer have to find it yourself. The README explains what appears and why.
- `DeviceInfo` is imported from `homeassistant.helpers.device_registry`, its own module, ahead of the device info changes in Home Assistant 2026.11 and 2026.12.

## 0.2.3

From the HACS review.

- **Moving a built-in source no longer changes a helper you made yourself.** Moving a source to another power sensor pointed its Integral helper at the new sensor, even when that helper was one you or the Energy dashboard had made and this integration had only reused. It may be in use elsewhere (another dashboard, an automation, a utility meter), so it now stays as it is, and the new sensor gets a helper of its own: an existing one for it, or a new one, as when you add a source. A helper this integration created is still repointed and keeps its total.
- **Period totals don't jump when a source switches helper.** They counted the difference between the new helper's total and the old one's last reading, so moving to a helper with a larger total added that difference to the day, month and year at once. They now count on from the new helper's current value.

## 0.2.2

- **A gap is no longer filled with days of usage when a standby takes over.** On a Home Assistant install whose database is days behind, such as a standby taking over while the main install restarts, the meter counter's last recorded reading can be days old. Home Assistant's history returns it as if it were read just before the gap, so a five-minute gap was credited with the counter's rise since then: 231 kWh across six P1 phase sensors in one case. Gap filling now starts from the counter reading the sensor saved with its total. It never takes a reading carried in from before the look-back window. It also rejects a fill above the source's maximum plausible power over the gap.

## 0.2.1

- **Move a source to another power sensor and keep its history.** When a plug is replaced (or the same plug turns up through another integration), open the source's **Edit** dialog and pick the new power sensor. It keeps its entities, entity IDs, stored total, period totals and Energy dashboard history, and counts from the new sensor from then on. Before, the only way was to delete it and add the new sensor, which started a new total under a new entity.
  - **Protected sources** carry on from their stored total. Time since the old sensor was last read is not counted, so weeks of the new sensor's history don't land in a single update.
  - **Built-in sources** point their Integral helper at the new sensor; it is the same helper with the same total.
## 0.2.0

Works with Home Assistant 2026.11's own power-to-energy feature instead of competing with it. The Energy dashboard now offers to create an Integral helper for a device that only has a power sensor, and only ever reuses Integral helpers, so this integration now builds on those helpers.

- **New sources use a Home Assistant Integral helper for their kWh total (Built-in).** When you add a power sensor, an Integral helper that already integrates it, for example one the Energy dashboard made, is reused. Otherwise one is created with the dashboard's own settings (left Riemann sum, 5-minute maximum sub-interval, kWh). Period totals, price add-ons and the grid total build on it. The Energy dashboard recognises the helper, so it no longer offers to create a duplicate.
- **Protected calculation.** This integration's own calculation stays available per source, for meters that report glitches or drop out: the spike cap, gap filling from the meter's counter and the never-backwards total only apply there. **Existing sources keep it, with their history; nothing changes for them.**
- **Built-in constant loads publish a power sensor** (rated watts while the switch is on), and an Integral helper turns it into kWh. The Energy dashboard can then show their live power too.
- **Helpers are tidied up with their source.** Deleting a built-in source removes the helper this integration created, unless the Energy dashboard uses it. A helper it reused is never removed.

## 0.1.5

Security fix from the HACS review.

- **Export and import can no longer reach files outside their own folder.** Both took a file path from the caller and joined it to the config directory without checking it, so an absolute path or `../` could overwrite any file Home Assistant can write (`configuration.yaml`, for example) or read any file on the system. They now only accept a plain file name ending in `.json`, kept in the `energy_sensor_generator_backups` folder of the config directory. Absolute paths, sub-folders, `..` and symlinks are refused.
- **Services that change stored totals are for administrators only.** Export, import, reset, adjust, copy from previous hour, reset statistical tracking and entity ID migration now refuse calls from non-admin users. Automations and scripts can still call them.

**Upgrading:** move any existing backup you want to import into `<config>/energy_sensor_generator_backups/` and give the file name only, for example `energy_backup.json`.

## 0.1.4

- **No more false "stored total is behind the last recorded" warnings at start-up.** 0.1.3 compared the stored total with the recorded state, which is rounded to 4 decimals, so a total that merely rounded up was reported as lagging (with both numbers looking identical). Only a difference over 1 Wh counts now. Totals were not affected.

## 0.1.3

Fixes for energy that should never have been counted. Found on a heat pump fed by a cloud-polled power sensor (panasonic_cc).

- **Impossible power readings are ignored.** One bad cloud value of 183,051 W from a heat pump drawing about 720 W was held for 15 minutes and added 44.65 kWh. A reading above the limit is now treated as a glitch: the last plausible reading is held instead, and a warning is logged (at most once an hour per sensor). The limit is 50 kW by default, set under **Settings → Maximum plausible power** (0 turns the check off). Each energy sensor can set a lower limit of its own in its Edit dialog, for example 3000 W for a 3 kW heat pump. Ignored readings are counted in the sensor's `rejected_readings` attribute.
- **A stalled recorder no longer feeds stale readings into the total.** When the recorder stopped writing for nearly 10 hours while Home Assistant kept running, the statistical method kept integrating the last recorded value: 15.16 kWh against 12.68 kWh measured by the device. When history is missing a change the live sensor already has, or its latest value differs from the live one, that window is now calculated from live readings, and the statistical method takes over again once the recorder catches up.
- **The total never goes backwards on start-up.** If stored data is behind the last state Home Assistant recorded (a save lost in a crash, or a failed write), the sensor now continues from the recorded state instead of dropping back, which the Energy dashboard showed as a large negative hour.

Gaps from restarts or an offline source were already skipped, and since 0.1.2 they can be filled from the meter's own kWh counter.

## 0.1.2

- **Gaps can be filled from the meter's own kWh counter.** When a power sensor goes offline, or Home Assistant is down, for more than 10 minutes, that time used to be skipped so no energy was guessed. On a meter reader that drops out for hours, the missing energy adds up (one home lost about 340 kWh over four months). An energy sensor can now name the meter's cumulative kWh counter (**Meter energy counter**, when adding or editing it). The counter's rise across the gap is then credited instead of skipped. Sources sharing one counter, such as the three phases of a P1 meter, split it by their power either side of the gap. The fill is added once the counter reports after the gap, and is checked against the spike limit. Without a counter, gaps are skipped as before.

## 0.1.1

- **Adding, editing or deleting a source no longer touches the others.** Each change used to reload the whole integration, so every generated sensor went unavailable for a moment. Helpers that sum them (groups) dipped, and the Energy dashboard recorded a meter reset followed by a large spike. Now only the changed source's sensors are rebuilt. Changing Settings still reloads everything, since it affects every sensor.

## 0.1.0

Configuration rewrite. The old Configure dialog with one long checkbox list of every power sensor is gone.

**New layout**

- **Each source is its own entry** on the integration page, added with **Add energy sensor**, **Add constant load** or **Add price add-on**. Each one can be edited or deleted on its own.
- **Searchable picker.** The power sensor field only lists sensors that report W or kW and are not tracked yet. Battery, percent, voltage and already-tracked sensors no longer appear.
- **Setup picks sensors straight away**, instead of creating an empty entry you then have to configure.
- **Period totals per source.** Daily / weekly / monthly / annual can now differ per sensor.
- **Settings** (the gear icon) is a single form for the calculation and diagnostic options.
- Price add-on picker offers sensors priced per kWh or MWh, falling back to all sensors.
- **Each source has a device of its own**, named after the source and placed in the source's area. Home Assistant 2026.10 lets a device belong to one source only, so sources that shared a meter's device (for example the three phases of a P1 meter) kept deleting each other's entities.
- Devices left empty by older versions, including the "Integration" device, are removed.

**Fixes**

- **Period totals missed the first reading** after every restart or reload, and stayed at 0 for a source whose total was exactly 0 kWh. They now start from the main sensor's current value.
- Period sensors use the source's custom name.

**Upgrading**

Existing selections migrate automatically on first start. Unique IDs and storage keys are unchanged, so totals and Energy dashboard history are kept. Requires Home Assistant 2025.3 or later.

## 0.0.88

- **Back on the Integrations page.** 0.0.86 marked the integration as a *helper*, so Home Assistant listed it under Settings → Devices & services → Helpers instead of Integrations. It is now a regular integration again. Existing setups and sensors are unchanged.

## 0.0.87

Bug sweep and UX polish.

**Fixes**

- **Power sensors page crashed** for most setups: the device-grouped list used nested option groups, which Home Assistant's selector rejects. Grouping is now shown in the label (`Meter › L1`).
- **Services did nothing:** most services were registered as lambdas, which Home Assistant runs in a thread without awaiting. All services now run, validate their input, and show errors in the UI.
- **Adjust / reset / import / copy-from-hour were undone** on the sensor's next save, because they edited storage behind the live entity. They now update the entity directly.
- **Sampling interval setting was ignored** (always 60 s).
- **Period sensors stayed at 0** when the main sensor's entity ID came from its friendly name, or after it was renamed. They now find the main sensor by unique ID.
- **Missed period resets:** if Home Assistant was off at midnight, the daily/weekly/monthly/annual total kept the previous period's energy. The reset now catches up on start.
- **Synthetic grid total spikes:** a source that was briefly unavailable (e.g. on restart) made the total dip and jump back, which the Energy dashboard records as a reset plus a spike. Sensors named `*_power_<n>` were also left out of the total.
- **`*_power_<n>` sensors** could lose their main energy entity on restart and have it recreated under a different ID.
- **Data loss on restart/reload:** up to a minute of pending writes could be lost at shutdown, and reloads could wait up to a minute. A fresh install could also drop early writes.
- **Unavailable sensors were dropped** (and their energy sensors deleted) when saving the Power sensors page while the source was offline. They are now listed as "(unavailable)" and kept.
- Device actions now pass their fields (e.g. the sensor name for Diagnose).
- Power sensor detection no longer picks up `%`, data, or water "usage" sensors by name.
- Minimum Home Assistant version corrected to 2024.11 (the Configure dialog needs it).
- HACS/hassfest validation: brand icon moved to `custom_components/energy_sensor_generator/brand/`, and `recorder` declared as an after-dependency.

**Behaviour changes**

- Saving the Configure dialog reloads the integration instead of running a separate generate step, and no longer posts a "sensors created" notification.
- With no power sensors ticked, no power-based sensors are created. Previously every detected power sensor got one, and those were orphaned after the next restart.
- `generate_sensors` now reloads the integration.
- On the constant device and price add-on pages, submitting without picking an entity returns to the menu. The menu shows when there are unsaved changes.

## 0.0.86

- **Options UI:** Configure is now a short menu (power sensors, constant loads, price add-ons, advanced, save) instead of one form with a wall of help text.
- **Sensor list:** Power sensors are grouped by device as a checkbox list with compact labels, so dozens of devices stay scannable instead of overflowing chips.
- **Options save:** Submitting the main form no longer resets advanced settings (lookback, spike cap, statistical flags) back to defaults.
- **Point sampling:** Energy for an interval is `pending segments + held-power tail` from the current last-update anchor, so a state change during a history lookup cannot double-count the window.
- **HACS packaging:** Added `hacs.json`, `issue_tracker`, brand icon, hassfest/HACS GitHub Actions, and `strings.json`. Minimum Home Assistant version is 2024.4.

## 0.0.85

- Removed the post-restart audit and its persistent notification. The audit could roll back legitimate energy, and the rollback itself was recorded as a negative delta in long-term statistics.
- Gap guard for restarts/offline sources: if the time since the last calculation anchor exceeds `max(sample_interval × 3, 10 minutes)`, the window restarts from now.
- Fixed systematic under-read (~17%) in statistical calculation: each window now includes the final segment up to the window end (left Riemann sum, matching Home Assistant's integration helper).
- Point sampling no longer loses energy between ticks: state changes accumulate into a pending bucket.
- Calculation anchors are persisted on every interval; storage writes are atomic via a shared lock.
- Pure energy maths extracted to `energy_math.py`; period sensors share `PeriodEnergySensor`; stale generated devices can be deleted from the UI.

## 0.0.47

- Statistical calculation uses `recorder.get_instance(hass).async_add_executor_job()` so history access is async and non-blocking.

## 0.0.34

- kW power sensors are detected and converted with factor 1 (not divided by 1000 again).

## 0.0.23

- Energy calculations run on interval timers only, to stop double-counting from overlapping state-change and interval paths.

Earlier versions are in the git history.
