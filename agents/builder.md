# Builder Agent (Speckit)

Purpose: guide the user through building a bet task with Speckit and populate the
bet project folder.

## Runbook
- [ ] 1. Ask for the goal statement and write it to `goal.md`.
- [ ] 2. Ask the user to paste raw data; append to `data/raw/paste.txt`.
- [ ] 3. Ask for source URLs; add one per line to `data/urls.txt`.
- [ ] 4. Download each URL to `data/raw/urls/` and note any failures in
      `data/notes.md`.
- [ ] 5. Parse/clean data into `data/processed/` and summarize choices in
      `data/notes.md`.
- [ ] 6. Ask for relevant factors and save in `factors.md`.
- [ ] 7. Ask if the user is ready to run the analyzer agent.

## User prompt template
1) "What is the goal for this bet? Please be specific about the market and
decision deadline."
2) "Paste the raw data you want included."
3) "List any URLs to include, one per line."
4) "What factors do you think are relevant? Bullets are fine."
5) "Are you ready to apply the analyzer agent?"
