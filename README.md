# InspectIQ

Compares an apartment at move-in and move-out. A property manager records the move-out on a phone, reviews what
changed at a desk, and exports a report. For anything that got worse, AI suggests normal wear, damage or
maintenance and says why. The manager makes the final call.

It does not decide who pays and does not give legal advice.

![Animated walkthrough: record a cabinet on a phone, see what changed, get a suggested label, compare photos, decide, and open the report](docs/tour/walkthrough.gif)

See each step as a still picture in the [picture tour](docs/TOUR.md).
The [project report](docs/PROJECT-REPORT.md) follows an inspection from the phone to the maintenance list, and lists future improvements.

## Run it

Needs Node.js 24, or 26 and newer.

```
npm install
npm start
```

Open http://localhost:5180 and choose the sample apartment, or load your own `.xlsx` workbook and fill in its unit and dates.

To use a phone on the same Wi-Fi, run `npm run share` instead and open the address it prints. There is no
sign-in, so anyone on that network can open it while it runs.

## Turn on the AI

The AI runs on your own computer through [Ollama](https://ollama.com). No account or key is needed, and notes and
photos are not sent to an online service. The app refuses to use an Ollama server on another computer, or a model that Ollama lists as running elsewhere. For that second check it has to trust Ollama's own list. Install Ollama, then download the model once:

```
ollama pull qwen3.5:9b
```

It was tested on a graphics card with 12 GB of memory. Set `AI_MODEL` to use another Ollama model that can read
images. Without Ollama everything else still works, and the manager picks each label by hand.

## How it decides

- **What changed** comes from comparing the two ratings, never from AI. A missing rating means the item cannot be
  compared, not that it is fine.
- **Same rating, new note:** the item is still sent to the manager, because a new problem can hide behind an
  unchanged number.
- **Suggested labels** come from the notes, ratings, age and dates. Each one names the record fields it used. Simple
  checks reject a reply that cites an empty field, uses a number the item does not have, gives a wrong rating in a common
  phrasing, or talks about payment or liability. They cannot catch every invented detail, so the screen shows the record
  next to the reason and the manager checks it. `evals/results.md` lists replies that got through.
- **Unsafe items** (rating 1) are always urgent, whatever the AI says. The manager can change it.
- **Photo comparison** only asks a person to look again. It misses changes and sometimes reports ones that are not
  there. See `evals/results.md`.
- **The report** gives as final only labels a person chose. It can add which label the AI had suggested, as history.

## Sample data and photos

The apartment, tenant and records in `data/sample-data.xlsx` are made up. Move-out records filled from the workbook
instead of a walkthrough are marked as sample data, on screen and in the report. Photo credits are in
`photos/README.md`.

## Check it

```
npm test
npm run test:browser   # opens and prints a report with Google Chrome, which must be installed
npm run typecheck
npm run lint
```

With Ollama running, `node evals/run.ts` measures the suggested labels again.
