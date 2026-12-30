# InspectIQ project report

## The problem

A property manager checks an apartment when a tenant moves in and again when the tenant moves out. The manager must compare the two records to find changes.

A rating alone can hide a new problem. A sink can still have a good rating after someone chips its edge.

The age of an item also matters. In the sample apartment, the carpet was nine years old at move-in. At move-out, the note says the carpet has worn thin where people walk. The manager needs both records to assess the wear.

## What the app does

InspectIQ reads the move-in record from an Excel workbook. It groups items by room.

During the move-out inspection, the manager uses a phone to record a rating from 1 to 5. The manager can add a note and a photo. If the manager cannot inspect an item, the app requires a reason.

The desktop screen updates when the phone saves an entry. It shows which ratings fell, rose or stayed the same. It also lists items that the app cannot compare.

For each item whose rating fell, the manager can request a suggested label. The choices are normal wear, damage and maintenance. The manager accepts the suggestion or chooses another label.

The manager can then export a single HTML report that opens offline. It includes the records and photos from both dates. It lists urgent items first, followed by other maintenance work.

## What code does, what AI does, what a person does

The code compares the ratings and identifies items that need review. A move-out rating of 1 means unsafe. The code marks the item as urgent unless the manager changes the urgency.

The AI uses the ratings, notes, age of the item and dates to suggest a label and urgency. It gives a reason and identifies the information it used.

The code rejects replies that cite empty fields or use numbers it cannot match to the record. After two invalid replies, the manager must choose the label.

The AI checks photos separately. It first compares the photos without seeing the notes. It then checks whether its observations agree with the written record. If the photos and the record do not agree, the app asks the manager to look again.

Only the manager chooses the final label. The report can show the suggested label as part of the review history. The AI's explanation stays on the review screen.

## Sample output

The app made these from the sample apartment. The full report is available as a [PDF](../reports/maple-court-210.pdf) and as a [web page](../reports/maple-court-210.html).

**Maintenance list, most urgent first**

![Maintenance list with the missing smoke alarm and the loose balcony railing marked urgent at the top](../reports/screenshots/maintenance-list.png)

**Finished report, summary**

![First page of the report with the number of changes, the labels chosen and the urgent items](../reports/screenshots/report-summary.png)

**Finished report, a changed label and photos from both dates**

![Report rows where the manager changed the suggested label from damage to normal wear, followed by before and after photos of a window](../reports/screenshots/report-photos.png)

## Two difficult cases

### An unchanged rating with a new note

The sample sink has a rating of 4 at both inspections. The move-out note describes a new 1 cm chip on the edge.

The app asks the manager to review the sink. The manager can choose a label or decide that the item needs no label.

### A missing rating

Boxes blocked the bedroom walls at move-in. The move-out note describes three dents and a long scratch.

The app identifies the missing move-in rating and explains why it cannot compare the ratings. It asks the manager to review the note. The AI gives no suggested label.

## How saved work and photos are protected

The browser keeps unsaved entries on the device when browser storage is available. It restores them after a refresh and retries failed saves when the connection returns.

If another device changes the same record first, the manager chooses which version to keep. The server rejects AI replies about an older version.

A change to a move-out entry clears the suggestion, photo check and decision. Any photo change clears the photo check and the final decision. The suggested label remains because it uses only the written record.

The server saves photos as JPEG files without location or device details. The AI runs through Ollama on the same computer. The app rejects models that Ollama identifies as remote.

## Test results

### Suggested labels

The [recorded results](../evals/results.md) cover 53 fictional items outside the sample workbook. Eight items allow more than one label. One person chose the expected labels. A failed reply counts as wrong.

| Measure | gemma4:12b | qwen3.5:9b |
|---|---:|---:|
| Correct label | 53 of 53 | 51 of 53 |
| Incorrectly called damage | 0 | 0 |
| Correct urgency | 51 of 53 | 50 of 53 |
| Acknowledged an unknown cause | 5 of 9 | 8 of 9 |
| Needed a second attempt | 1 | 6 |
| Failed | 0 | 1 |
| Median time | 3.6 seconds | 4.2 seconds |

Gemma marked a cracked mirror as routine. The expected urgency was urgent or soon.

Qwen called a seized garbage disposal motor normal wear. The expected label was maintenance. It also gave no usable answer for a running toilet after two attempts.

### Photo checks

The tests used five versions of each of 15 photo pairs. Small changes to cropping or JPEG quality sometimes changed the result.

| Photo checks with qwen3.5:9b | Correct outcome | Checks with a false claim |
|---|---:|---:|
| All checks | 59 of 75 | 3 of 75 |
| Pairs used for tuning | 39 of 55 | 3 of 55 |
| Four easy pairs outside tuning | 20 of 20 | 0 of 20 |

For one pair, a cupboard was removed. In all five versions, Qwen answered that it could not compare the photos. For another pair, it twice reported a change to an open closet that had not changed.

The median check took 10.8 seconds. The longest took 25.9 seconds.

## Limits and what was not tested

InspectIQ holds one inspection at a time. It has no sign-in. Anyone on the same network can open the app when network sharing is active.

The photo tests checked which part changed, without checking every detail of the description.

The browser tests simulated a phone in Chrome. Testing did not cover a real phone, iPhone HEIC photos, Safari, Firefox, a screen reader, Mac or Linux.

## Data and photo sources

The sample workbook contains a fictional apartment, tenant and inspection records. The report identifies sample entries and simulated photos.

The eight [sample photos](../photos/README.md) show a real kitchen before and during renovation. They come from terri_bateman on Wikimedia Commons under [CC BY 2.0](https://creativecommons.org/licenses/by/2.0). The sample uses smaller, cropped copies.

## How to run it

Use Node.js 24 or version 26 or later.

1. Run `npm install`.
2. Run `npm start`.
3. Open <http://localhost:5180> and choose the sample apartment.

See the [README](../README.md) for phone access and optional AI setup.
