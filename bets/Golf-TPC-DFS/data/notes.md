# Data notes

Record gaps, anomalies, or questionable sources here.
[2026-03-11T14:01:39Z] URL ingest
- Source URL: https://www.pgatour.com/stats/detail/120
- Download: success -> data/raw/urls/pgatour-stats-detail-120.html
- Extraction: parsed embedded __NEXT_DATA__ JSON from HTML.
- Selected dataset: statDetails where tourCode=R, statId=120, year=2026, eventQuery=null.
- Output JSON: data/processed/pgatour-stat-120-scoring-average-2026.json (178 rows)
- Output CSV: data/processed/pgatour-stat-120-scoring-average-2026.csv
- Notes: Stat title = Scoring Average. Last processed marker from source: "Through the Arnold Palmer Invitational presented by Mastercard, Mar 8".
[2026-03-11T14:03:36Z] URL ingest
- User-provided birdies URL: https://www.pgatour.com/stats/detail/120
- Validation result: detail/120 = "Scoring Average" (not birdies).
- Resolved birdies URL: https://www.pgatour.com/stats/detail/156
- Download: success -> data/raw/urls/pgatour-stats-detail-156.html
- Extraction: parsed embedded __NEXT_DATA__ JSON from HTML.
- Selected dataset: statDetails where tourCode=R, statId=156, year=2026, eventQuery=null.
- Output JSON: data/processed/pgatour-stat-156-birdie-average-2026.json (179 rows)
- Output CSV: data/processed/pgatour-stat-156-birdie-average-2026.csv
- Notes: Stat title = Birdie Average.
[2026-03-11T14:03:57Z] Transform correction
- Corrected Birdie Average parser field names to match source stat labels: "# of Birdies" and "Total Rounds".
- Rewrote data/processed/pgatour-stat-156-birdie-average-2026.json and .csv with populated columns.
[2026-03-11T14:07:55Z] URL ingest
- Source URL: https://www.pgatour.com/stats/detail/352
- Download: success -> data/raw/urls/pgatour-stats-detail-352.html
- Extraction: parsed embedded __NEXT_DATA__ JSON from HTML.
- Selected dataset: statDetails where tourCode=R, statId=352, year=2026, eventQuery=null.
- Output JSON: data/processed/pgatour-stat-352-2026.json (179 rows)
- Output CSV: data/processed/pgatour-stat-352-2026.csv
- Notes: Stat title = Birdie or Better Percentage. Last processed marker: "Through the Arnold Palmer Invitational presented by Mastercard, Mar 8".
[2026-03-11T14:11:18Z] URL ingest
- Source URL: https://www.pgatour.com/stats/detail/142
- Download: success -> data/raw/urls/pgatour-stats-detail-142.html
- Extraction: parsed embedded __NEXT_DATA__ JSON from HTML.
- Selected dataset: statDetails where tourCode=R, statId=142, year=2026, eventQuery=null.
- Output JSON: data/processed/pgatour-stat-142-2026.json (179 rows)
- Output CSV: data/processed/pgatour-stat-142-2026.csv
- Notes: Stat title = Par 3 Scoring Average. Last processed marker: "Through the Arnold Palmer Invitational presented by Mastercard, Mar 8".
[2026-03-11T14:12:50Z] URL ingest
- Source URL: https://www.pgatour.com/stats/detail/153
- Download: success -> data/raw/urls/pgatour-stats-detail-153.html
- Extraction: parsed embedded __NEXT_DATA__ JSON from HTML.
- Selected dataset: statDetails where tourCode=R, statId=153, year=2026, eventQuery=null.
- Output JSON: data/processed/pgatour-stat-153-2026.json (228 rows)
- Output CSV: data/processed/pgatour-stat-153-2026.csv
- Notes: Stat title = Sub-Par Rounds. Last processed marker: "Through the Arnold Palmer Invitational presented by Mastercard, Mar 8".
[2026-03-11T14:15:35Z] Media ingest
- Source URL: https://www.cbssports.com/golf/news/players-championship-2026-picks-predictions-odds-favorites/
- Download: success -> data/raw/urls/cbssports-players-championship-2026-picks-predictions-odds-favorites.html
- Extraction: metadata + article body parsed from JSON-LD/HTML.
- Output JSON: data/processed/cbssports-players-championship-2026-picks-predictions-odds-favorites.json
- Output text digest: data/processed/cbssports-players-championship-2026-picks-predictions-odds-favorites.txt
- Parsed metadata: title="2026 Players Championship picks, odds: Expert predictions, favorites to win in betting field at TPC Sawgrass", author="Patrick McDonald", published="2026-03-10T20:27:08+00:00", text_chars=6741
[2026-03-11T14:21:16Z] Media ingest + OCR
- Source URL: https://betspertsgolf.com/golf-betting/the-players-championship-at-tpc-sawgrass-2026-preview
- Download: success -> data/raw/urls/betsperts-players-2026-preview.html
- API source: success -> /raw-forum/wp-json/wp/v2/article/?slug=the-players-championship-at-tpc-sawgrass-2026-preview
- Extracted article content and 17 embedded/related images.
- OCR attempt 1 (image URL mode): no usable text.
- OCR attempt 2 (file upload mode): 10/17 images returned text; 7 failed.
- Output JSON: data/processed/betsperts-players-2026-preview.json
- OCR structured extraction: data/processed/betsperts-players-2026-preview-ocr-extracted.json
- OCR summary: data/processed/betsperts-players-2026-preview-ocr-summary.md
- OCR raw per-image texts: data/processed/betsperts-players-2026-preview-ocr-raw/
[2026-03-11T14:26:27Z] Media ingest (Ceros)
- Source URL: https://view.ceros.com/golf-digest/expert-picks-1-1-2-1-1-1-1-1-1-1-1-1-1-1-1-1-1-1-1-1-1-2-1-1-1-1-1-1-1-2-1-1-1-1-1-1-1-1-1-1-2-1-1-1-1-1-2-1-1-1-1-1-1-1-1-1-1-1-1-1-1-1-1-2-1-1-1-1-1-1-1-1-1-1-1-1-1-2-1-1-2-1-1-1-1-1-1-1-1-1-1-108/p/1
- Download: success -> data/raw/urls/ceros-golf-digest-expert-picks-p1.html
- Parsed committed JSONP payload: data/raw/urls/ceros-experience-version-69b0c43c37c74.js
- Normalized JSON saved: data/raw/urls/ceros-experience-version-69b0c43c37c74.json
- Extraction method: structured text-component parsing (no OCR required).
- Output JSON: data/processed/ceros-golf-digest-expert-picks-p1.json
- Output CSV: data/processed/ceros-golf-digest-expert-picks-p1.csv
- Output text digest: data/processed/ceros-golf-digest-expert-picks-p1.txt
- Extracted 6 expert-pick rows from page 1 geometry.
[2026-03-11T14:28:22Z] Pasted data ingest
- Source: user-pasted article block ("Key Stats for TPC Sawgrass")
- Raw append: data/raw/paste.txt
- Parsed metric leaders: 20 rows across 4 sections
  - SG Approach (last 24)
  - SG Around-the-Green (last 24)
  - Fairways Gained (last 24)
  - Birdie-or-Better Gained %
- Parsed model ranking list: Top 10 names
- Parsed model weights: extracted weighted factors from narrative paragraph
- Output JSON: data/processed/pasted-key-stats-tpc-sawgrass.json
- Output CSV: data/processed/pasted-key-stats-tpc-sawgrass.csv
- Output summary: data/processed/pasted-key-stats-tpc-sawgrass.txt
[2026-03-11T14:29:08Z] URL ingest
- Source URL: https://www.pgatour.com/stats/detail/122
- Download: success -> data/raw/urls/pgatour-stats-detail-122.html
- Extraction: parsed embedded __NEXT_DATA__ JSON from HTML.
- Selected dataset: statDetails where tourCode=R, statId=122, year=2026, eventQuery=null.
- Output JSON: data/processed/pgatour-stat-122-2026.json (206 rows)
- Output CSV: data/processed/pgatour-stat-122-2026.csv
- Notes: Stat title = Consecutive Cuts. Last processed marker: "Through the Arnold Palmer Invitational presented by Mastercard, Mar 8".
[2026-03-11T14:33:44Z] Pasted media/news ingest
- Source: user-pasted Rory McIlroy status updates (Mar 7-10, 2026)
- Raw append: data/raw/paste.txt
- Parsed entries: 3 dated news items
- Output JSON: data/processed/pasted-news-mcilroy-status-2026-03.json
- Output summary: data/processed/pasted-news-mcilroy-status-2026-03.txt
- Risk tag for lineup logic: Rory McIlroy = Questionable/Injury-monitor (high volatility until final pre-lock confirmation)
