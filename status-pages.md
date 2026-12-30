<!--
Copyright © 2026 Michael Shields

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
-->

# Status pages

An operator opening a status page needs to know whether to trust the readings,
what needs attention, and why the system acted as it did.

## What to show first

- Put connection failures and current faults above the inventory. Report a
  shared outage once. Link each independent fault to its device or rule. Keep a
  device with no reports in the inventory.
- Give each device or rule a compact summary. Expand it in place for the
  evidence behind the summary, including raw readings, units, timestamps,
  identifiers, and decision inputs. Apply the same redaction to the initial page
  and every update.
- A diagnostic page observes the system. Opening it mustn’t run a rule, poll a
  device, or send a command.

## What a reading means

- Separate the last report, the controller’s accepted target, and the value an
  application wants. Acceptance says nothing about physical arrival. Label
  inferred values. Clear a pending request when it settles or expires.
- Distinguish zero, off, unknown, and cached. A successful poll can return the
  same value for hours. Label the time of the last successful observation
  separately from the time of the last change.
- Show a reported countdown as of its report. A local deadline can count down
  against the clock. A device’s remaining time needs another report.
- Use a bar only when the scale has meaningful bounds. Keep the number and unit
  visible. Fill to the reported value and mark the target on the same scale. If
  two targets coincide, show that they agree. Omit the bar when the reading or
  denominator is unknown.

## Live updates

Treat the browser’s connection separately from the service’s connections. On
stream loss, keep the last snapshot visible with a stale-data warning. Clear the
warning on a fresh snapshot. Preserve expanded details, filters, keyboard focus,
and scroll position across updates.

Follow the system color scheme without a page-level switch. Reserve alarm
styling for problems. Pair color with text or shape, including on plots.

## Browser checks

Drive the page with synthetic snapshots. Check a narrow phone and a desktop,
switch the system palette with the page open, and exercise a disconnect and
recovery while a detail is focused. Include a long raw payload, no report, zero,
both ends of a gauge, and a request that never takes effect.
