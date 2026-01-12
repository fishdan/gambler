# Gambler Assistant

A Codex + Speckit driven workspace for building betting tasks and generating analysis
with an "analyze" agent once the data set is complete.

## Goals
- Capture betting tasks with clear specs and evidence requirements.
- Collect structured data and context in a repeatable workflow.
- Run an analyze agent to synthesize insights and produce betting advice.

## Workflow (high level)
1. Define the betting task with Speckit (what market, time window, rules).
2. Capture data inputs and sources as the task progresses.
3. When data collection is complete, run the analyze agent to produce advice.

## Project layout (initial)
- bets/         One Speckit project per bet, with a data folder.
- specs/        Speckit specs and task definitions.
- agents/       Builder/analyzer agent prompts.
- analysis/     Agent outputs and final advice.
- scripts/      Helper scripts for data collection and runs.

## Agents
- builder: uses Speckit to build and update betting task specs.
- analyzer: waits for data completion and produces final advice.

## Safety note
This project is for informational purposes. Always validate outputs and adhere to
local laws and platform terms.

## Next steps
- Add a Speckit task template under `specs/`.
- Define bet folder template under `bets/`.
- Implement the analyzer agent prompt and output format.
