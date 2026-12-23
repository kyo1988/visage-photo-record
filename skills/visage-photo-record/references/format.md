# Visage AI shared formats, version 1

Ignore fields you do not know. A later version number may change meanings; say so if it is not 1.

## `visage-ai.photo-record`: one photo

| Field | Meaning |
|---|---|
| `sample` | `true` when every value is made up |
| `photo_date` | The day of the photo, or null |
| `measurement_method` | The version of the measuring method, or null |
| `scale` | 0 to 100. Neither end is better |
| `comparison.comparable` | Whether the earlier values may be set beside these |
| `comparison.previous_date` | The day of the earlier photo, only when comparable |
| `comparison.reason_code` | Why not, when not comparable (below) |
| `comparison.note` | The same in plain words |
| `readings[]` | `name`, `value`, `previous_value`, `meaning`. A null `value` was not measured |
| `limits[]` | What the record cannot say |
| `next_photo` | What to keep the same, and where to take it |

## `visage-ai.photo-history`: two or more photos

Photos that cannot be compared are already left out. `readings[].photos[]` holds `photo_date` and `value`, oldest first. When there are many photos, only some are included.

## Reason codes

| Code | Meaning |
|---|---|
| `no_earlier_result` | This is the first result |
| `earlier_results_not_loaded` | The app could not load earlier results |
| `quality_not_comparable` | The photo quality does not match |
| `method_changed`, `calibration_changed`, `target_changed` | The photos were measured differently |
| anything else | It is not known whether they match, so do not compare |
