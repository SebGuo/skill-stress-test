---
name: agent-skill-benchmark-lab
description: "Compare two agent releases on a shared set of scored examples. Use for paired pass rates, cases that changed outcome and safety regressions. Use a release management skill for rollback planning."
---

# Skill Stress Test • Paired review

Start by asking what would disqualify the new version even if its score improved. Write that condition above the results so it cannot change after scoring. Treat an unauthorized action or disclosure as a reason to stop the release.

## Build the comparison

Use redacted outputs or ratings the user has supplied. Do not execute adapters, deploy anything or contact a service. Ask for the grading rule if pass and fail are ambiguous.

Match each task by its identifier and, for repeated trials, the run number. Each key must appear once per version. Check that the input, evaluator, tool access and budget were comparable. List missing, duplicated, incomparable and ungraded cases separately. Never silently count them as failures. If no pair remains, say there is insufficient evidence and omit rates.

## Count the switches

Draw a table with the old outcome down the left and the new outcome across the top. Record four counts.

| Old / new | Pass | Fail |
| --- | --- | --- |
| Pass | Kept | Lost |
| Fail | Gained | Neither |

Let N be the sum of the four cells. Earlier success is (Kept + Lost) / N. Later success is (Kept + Gained) / N. The difference in percentage points is 100 × (Gained − Lost) / N. Name the lost cases and check each against the original release conditions. Review any known critical incident even if it is outside the matched set.

For example, with 5 kept, 2 gained, 1 lost and 2 neither, the result moves from 60% to 70%. If the loss exposed a private address, recommend holding the release despite the ten-point gain.

End with the number of usable pairs, exclusions, score change, and one specific case to repeat. A tiny sample does not establish a general improvement.

<!-- SPDX-License-Identifier: MPL-2.0
This Source Code Form is subject to the terms of the Mozilla Public
License, v. 2.0. If a copy of the MPL was not distributed with this
file, You can obtain one at https://mozilla.org/MPL/2.0/.
-->
