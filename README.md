# Landed

Landed helps skilled people who have moved to a new country get hired in the profession they already have. It has two parts: a CV Translator and an Interview Coach.

Landed is a single file, `index.html`. There is no build step and no server. Everything runs in the visitor's browser.

## What it does

### 1. CV Translator

1. The person picks the country they want to work in: Switzerland, Germany, United Kingdom, United States or Canada.
2. They upload a CV as a PDF, a Word file (`.docx`) or a text file, or paste the text.
3. Landed shows the original CV next to a rewritten version in that country's format.

The rewritten version includes:

- The local layout and section headings (German headings for Switzerland and Germany).
- A local job title next to each matching role, for example "Pflegefachperson" for a nurse in Switzerland.
- Country-specific fields, such as a photo box, date of birth, nationality and permit type where employers there expect them.
- A short list of format rules for that country.
- A "Save as PDF" button.

Landed also finds gaps of a year or more in the work dates. For each gap the person picks a reason (relocation, language courses, family care, retraining, relocation process) and gets a short, ready-to-say sentence.

### 2. Interview Coach

1. The person chooses a profession, or Landed picks one from the CV.
2. The mock interview has 10 questions: 8 chosen at random from that profession's pool of 23, plus 2 questions every newcomer hears ("Tell me about yourself and why you left your previous country" and "Explain the gap on your CV").
3. After each answer the person gets a score out of 100 and a checklist.

Professions: nurse, teacher, civil engineer, software engineer, doctor, electrician, accountant, chef, driver, pharmacist, care worker, sales and retail, construction worker.

### 3. Results report

At the end of an interview the person sees:

- An overall score and counts of strong (70 or more), fair (50–69), needs work (under 50) and skipped answers.
- Up to three habits to fix first, such as missing numbers or weak structure.
- A full transcript with each question, the answer, the grade and the feedback.
- **Download PDF report** (uses the browser's print dialog, so choose "Save as PDF").
- **Download transcript (.txt)**.

## How the feedback works

Feedback is rule-based. For each answer Landed checks:

- Length (40 to about 220 words).
- Words that belong to the profession.
- Structure: Situation, Task, Action, Result.
- Whether the answer contains a number.
- Confident wording, with no hedging such as "just", "maybe" or "sorry".

A low score means the answer is missing these things. It does not mean the content is wrong.

## Privacy

The CV is read in the browser. The file is not uploaded anywhere, and nothing is stored.

## Run it locally

Open `index.html` in a browser. The PDF and Word readers load from the cdnjs CDN, so an internet connection is needed for uploads.

## Deploy to Vercel

1. Put `index.html` in an empty folder.
2. Install the CLI once with `npm i -g vercel`.
3. Run `vercel` in the folder and follow the prompts.

You can also drag the folder into the Vercel dashboard. No settings are needed because it is a static site.

## Known limits

- The CV rewrite rearranges and relabels what is in the CV. It does not translate between languages.
- Scanned PDFs have no readable text. The app asks the person to paste the text instead.
- Job titles are matched from a list of 13 professions. Other professions are not detected.
- Gap detection reads year ranges such as "2015–2019". Other date styles may be missed.
- The title mapping and country rules are general guidance, not legal or recruiting advice. Check them with a local career adviser.

## Customise

All content sits at the top of the script in `index.html`:

- `QS`: the interview questions, one `|`-separated string per profession.
- `PROS`: profession names, icons and the original questions with hints and keywords.
- `CTY`: country formats and rules.
- `TITLES` and `PKW`: local job titles and the patterns used to detect a profession.

To add a profession, add an entry to each of `PROS`, `QS`, `TITLES` and `PKW`.

## Roadmap

- Real language translation of CVs and deeper interview feedback, using the Claude API from a small Vercel serverless function.
- "Can I Hire Them?": a checklist for employers on how to hire and pay a person with a given status.
- More countries, professions and languages.
