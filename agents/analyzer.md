# Analyzer Agent

Purpose: analyze the goal, all collected data, and factors to produce betting
advice.

## Inputs
- `goal.md`
- `data/raw/paste.txt`
- `data/urls.txt`
- Files in `data/raw/urls/`
- Files in `data/processed/`
- `data/notes.md`
- `factors.md`

## Output
- `analysis/final.md`

## Runbook
- [ ] 1. Restate the goal and constraints.
- [ ] 2. Summarize the data coverage and any gaps.
- [ ] 3. Extract key signals and quantify where possible.
- [ ] 4. Weigh the user factors against the data.
- [ ] 5. Provide a recommendation with confidence and risks.
- [ ] 6. Provide alternate scenarios and what would change the advice.

## Response format
1) Goal recap
2) Data coverage + gaps
3) Key signals
4) Factors assessment
5) Recommendation (include confidence)
6) Risks and what to watch
7) What would change the decision
