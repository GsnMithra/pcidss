<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/hero-dark.svg">
  <img alt="PCI DSS: find the right PCI DSS v4.0 self-assessment questionnaire, then fill it in." src=".github/readme/hero-light.svg">
</picture>

Merchants who take card payments have to complete a PCI DSS Self-Assessment Questionnaire (SAQ), and the first problem is knowing which one. This app walks through the eligibility criteria for SAQ A, B, C and P2PE, then the questionnaire itself, and ends with a report of where you stand and what to fix.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/how-it-works-dark.svg">
  <img alt="How it works: choose a questionnaire, check its eligibility criteria, answer it with autofill from association rules, then read a report scored per security domain with fixes for each gap." src=".github/readme/how-it-works-light.svg">
</picture>

1. **Choose:** the home page offers the four questionnaires.
2. **Check:** `/eligibility/[type]` lists that SAQ's eligibility criteria (`src/data/criteria.ts`). Confirm them all to go on.
3. **Answer:** `/questionnaire/[type]` asks each question with Yes, No or N/A. With autofill on, an answer is copied to related questions you have not answered yet. The related questions come from association rules (`src/server/data/*.csv`, 105,640 in all) served by a small Flask app.
4. **Score:** answers are grouped by security domain and scored, overall and per domain.
5. **Explain:** every gap lists its PCI DSS requirement, the issue it leaves and the remediation (`src/data/<saq>/answers.ts`).

Sign-in is through NextAuth with GitHub or Google.

## Run it

```bash
cp .env.example .env      # NextAuth secret, GitHub and Google OAuth apps (see the comments in the file)
docker compose up         # the app on :3000, the autofill server on :3001
```

Or without Docker:

```bash
npm install && npm run dev                                          # Next.js on :3000
cd src/server && pip install -r requirements.txt && python app.py   # Flask on :3001
```
