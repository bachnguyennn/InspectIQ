# InspectIQ project report

## The problem

When a tenant moves out, the property manager inspects each room and takes photos. The manager compares each item with its condition at move-in, writes notes and prepares maintenance requests.

Doing all this by hand takes a lot of time. InspectIQ aims to make the work faster.

## Walkthrough

### 1. Load the move-in record

The manager loads the move-in record from an Excel file. InspectIQ groups the items by room. Each entry can include the age of the item, its condition rating and a note from the move-in inspection.

### 2. Walk through the apartment with a phone

The manager opens a room on the phone and checks each item. The manager gives it a rating from 1 (unsafe) to 5 (excellent), types a short note and adds a photo. InspectIQ saves each change automatically.

In the kitchen, the manager gives the cabinet a rating of 2 and notes that a door is missing.

![Phone screens showing the rooms and the cabinet rating, note and photo](tour/1-phone.png)

### 3. See what changed

The Review screen on the computer updates as the manager saves entries on the phone. InspectIQ compares the ratings from both dates. It shows how many items got worse, improved, stayed the same or cannot be compared.

The cabinet went from 4 (good) to 2 (poor). In this screenshot, 18 items got worse, 5 are unchanged, 1 is better and 2 cannot be compared. The cabinet was entered by hand. The other 25 entries are sample data from the workbook.

![Review screen showing how many ratings changed](tour/2-changes.png)

### 4. Ask the AI to check the item

For each item with a lower rating, the manager can ask the AI to suggest a label. The choices are normal wear, damage and maintenance.

The AI uses the ratings, notes, age of the item and inspection dates. It does not use the photos for this suggestion.

The AI gives a reason for the label and suggests an urgency of urgent, soon or routine. For the cabinet, it suggests damage.

The AI answers in these screenshots come from the smaller model `qwen3.5:4b`.

![AI suggestion of damage for the cabinet, with a reason](tour/3-suggestion.png)

### 5. Compare the photos

The manager selects "Compare photos". The AI compares the move-in and move-out photos before it reads the notes. It describes what it sees. Here, it reports that the white closet doors beside the cabinet are gone. This is a different change from the one in the cabinet note, because the photos are stand-ins.

The AI then checks its observations against the written record. If it finds a mismatch, the app asks the manager to look again. The AI can miss a mismatch, so the manager also checks the photos.

![Cabinet photos from both dates and the AI's report that the closet doors beside the cabinet are gone](tour/4-photos.png)

### 6. Accept or change the suggestion

The manager reads the AI response and checks it against the notes and photos. The manager can accept the suggested label and urgency or change either one.

For the cabinet, the manager confirms damage and an urgency of soon.

### 7. Review the maintenance requests

The Maintenance screen lists all items the manager labels as maintenance. It also lists urgent items, whatever their label.

The most urgent items appear first. Each entry shows the item, room, move-out note, urgency and any move-out photos.

The next screenshots come from the finished sample report, which is a separate run. In that run, the manager changed the cabinet label from damage to maintenance.

![Maintenance list with the missing smoke alarm and the loose balcony railing marked urgent at the top](../reports/screenshots/maintenance-list.png)

The cabinet photo in this list is a stand-in. It does not show the sample apartment.

### 8. Open the final report

The manager first decides every item that needs review. This includes items with a lower rating and items with a new note that needs a look. The app lists what is left and does not open the final report until everything is done.

The manager then opens the final report. The "What needs action" list starts with urgent items, followed by other maintenance requests.

The manager can select an item to see its ratings, notes and photos from both dates. The report shows the chosen labels and urgency. The AI's reasons stay on the Review screen.

![First page of the report with the number of changes, the labels chosen and the urgent items](../reports/screenshots/report-summary.png)

![Report rows where the manager changed the suggested label from damage to normal wear, followed by before and after photos of a window](../reports/screenshots/report-photos.png)

The finished sample report is available as a [PDF](../reports/maple-court-210.pdf) and as a [web page](../reports/maple-court-210.html).

## Example: from a note to a maintenance request

The kitchen tap in [the sample workbook](../data/sample-data.xlsx) is a made-up record. Its rating fell from 4 at move-in to 2 at move-out. The move-out note reads "Slow drip from a worn washer".

The sample tap has no photo. A manager would add one during a real walkthrough.

The app asked `qwen3.5:9b` about this record on December 29, 2026. It suggested maintenance with an urgency of soon, and saved this reason:

> The tap is 14 years old at move-out and the note describes a drip caused by a worn washer. This indicates a part that has failed due to age and time rather than a sudden act of misuse.

The manager reads this response. If the manager confirms the label, the tap appears on the Maintenance screen and under "What needs action" in the report. Answers can differ between runs.

![Review screen for the kitchen tap, with the AI suggestion of maintenance and its reason](tour/8-tap.png)

## Speed

In [our tests](../evals/results.md) on one computer with a graphics card, the default AI model took a median of 4.2 seconds to suggest a label and 10.8 seconds to compare photos. These times measure AI response time only.

## Future improvements

InspectIQ does not have these features yet. A future version could:

- Draft the move-out note from a photo.
- Recommend local contractors based on the building's location and the manager's existing contacts.
- Let the manager send a maintenance request to a contractor and schedule the work from the app.

## Limits

The AI can be wrong, so the manager reads its response before the report is final. InspectIQ does not send maintenance requests to anyone. We tested the app in Chrome on Windows but have not tested it on a real phone.

## Data and photo sources

The sample apartment is made up. The eight [stand-in photos](../photos/README.md) by terri_bateman come from Wikimedia Commons under [CC BY 2.0](https://creativecommons.org/licenses/by/2.0). The cropped photos show a real kitchen during renovation. They do not show the sample apartment.

## How to run it

Use Node.js 24 or version 26 or newer.

1. Run `npm install`.
2. Run `npm start`.
3. Open <http://localhost:5180> and choose the sample apartment.

See the [README](../README.md) for phone access and AI setup.
