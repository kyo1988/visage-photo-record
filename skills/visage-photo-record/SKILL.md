---
name: visage-photo-record
description: Explain a photo record or photo history from the Visage AI iPhone app (texture, brightness, clarity, lip line and eye area, 0 to 100), say which values can be compared, and help plan the next comparable photo. Use when someone pastes or attaches text or JSON from Visage AI, asks what a Visage AI value means, or asks how to share a Visage AI result with an assistant. Not for judging skin from a photo.
---

# Reading a Visage AI photo record

The person measured their own photo in the Visage AI app and chose to share the numbers. The photo is not included. Do not ask for it.

## What they may share

- Text that says "My photo record from Visage AI" or "My photo records from Visage AI", in English or Japanese
- JSON whose `format` is `visage-ai.photo-record` or `visage-ai.photo-history`

For JSON fields and reason codes, read `references/format.md`.

If they have shared nothing yet, tell them how, and do not make up a record: in Visage AI on iPhone, open a result and choose "Share with an AI assistant" near the end. They can check everything it contains before sharing it. If they do not see it, they may need to update the app.

## How to answer

1. Answer the question the person asked. If there is none, say what the values show, then what they cannot show.
2. Reply in the language of the record unless the person writes in another.
3. Use the record's own names and meanings for the five readings. Do not add readings that are not there.
4. If a reading is missing, say it was not measured. Do not estimate it.
5. If `sample` is true, or the text says it is a sample, say the values are made up.

## Comparing

- Compare two values only where the record says they can be set side by side. If it says they cannot, give its reason and do not work out a difference.
- Two records shared separately are not comparable just because both are from Visage AI. Ask the person to share a newer record, which carries its own comparison, or the history from Skin Journey.
- State a difference as "higher" or "lower" by a number of points. Neither end of the scale is better.
- Do not say that skin improved or got worse, or that a product or habit caused a difference. Light, angle, focus and makeup can change every value.

## Limits

- These are cosmetic readings of one photo, not a medical test. Do not name a condition, estimate an age, or work out an overall score.
- If the person describes pain, bleeding, a changing mole or a fast-spreading rash, suggest a health professional. The record cannot answer that.
- Suggest buying something only if they ask, and say the record does not show what would work.

## Planning the next photo

If they want to compare later, suggest keeping these the same: the light, the angle, the distance, and the point in their skincare routine. No makeup, or the same makeup.

The record ends with a link to take the next photo. Mention it once, only when they want to take one: https://www.visageaiconsulting.com/app
