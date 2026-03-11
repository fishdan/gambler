# Factors

## Objective
Build a 6-golfer DraftKings lineup for THE PLAYERS (TPC Sawgrass) maximizing expected fantasy points under the $50,000 salary cap.

## Core weighting framework (for lineup decisions)
- Birdie scoring upside (30%): prioritize golfers with strong Birdie Average and Birdie-or-Better % signals because DK scoring rewards birdies (+3) and streak bonuses.
- All-around scoring baseline (20%): use Scoring Average and Par Breakers to capture stable round-by-round point production.
- Sawgrass fit / course-context stats (20%): emphasize positional-golf signals from pasted/model inputs (approach, around-the-green, fairways gained, bogey avoidance proxies, Pete Dye course fit).
- Cut-making + finish-position equity (20%): target players with realistic top-10/top-20 ceiling and less WD/injury downside to preserve 4-round scoring access.
- Sentiment + expert/model agreement (10%): use cross-source consensus as a tie-breaker, not as primary signal.

## Player-level priority signals
- Strong across multiple quantitative sources: Scottie Scheffler, Rory McIlroy, Collin Morikawa, Si Woo Kim, Matt Fitzpatrick, Hideki Matsuyama.
- Birdie/BoB standouts from processed PGA data: Scheffler, McIlroy, Jacob Bridgeman, Ludvig Aberg, Collin Morikawa, Min Woo Lee, Akshay Bhatia.
- Model/top-list overlap from pasted article and media consensus: McIlroy, Fleetwood, Scheffler, Fitzpatrick, Si Woo Kim, Morikawa, Matsuyama, Alex Noren.
- Value/contrarian names repeatedly appearing in media inputs: CoreY Conners, Jake Knapp, Chris Gotterup, Adam Scott, Daniel Berger, Sepp Straka.

## Risk controls
- De-weight uncertain health/availability flags from media narratives unless confirmed active close to lock.
- Avoid over-concentrating on one archetype (all bombers or all short-game specialists); require mixed win paths.
- Prefer at least 4 golfers with strong cut-probability profiles to preserve weekend volume.

## Lineup construction rules
- Include at least 2 high-floor anchors (elite scoring baseline + finish equity).
- Include at least 2 high-birdie-ceiling players (top Birdie Avg / BoB profiles).
- Include 1-2 leverage/value plays with credible top-10 paths.
- Keep salary utilization high (generally leave <= $700 unless intentionally contrarian).
- Break final ties with multi-source agreement and matchup confidence from Ceros expert picks.

## Data caveats
- Some OCR-derived media fields are noisy; use them as directional context only.
- Ceros extraction is page-1 only; treat as partial expert panel coverage.
