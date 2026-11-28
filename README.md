# Moby-Dick on Pangram 4.1

Full verbatim text and Pangram 4.1 AI-detection scores for Herman Melville's *Moby-Dick* (Project Gutenberg [#2701](https://www.gutenberg.org/ebooks/2701), public domain).

![Moby-Dick on Pangram 4.1](charts/mobydick_pangram_social.png)

## Summary

All **138 natural sections** of *Moby-Dick* (*Etymology*, *Extracts*, Chapters 1–135, and *Epilogue* — **212,058 words**) were sent verbatim, line breaks preserved, to Pangram's `pangram-4` bulk API (model version `4.1`) on November 27, 2026.

- **Sections flagged as AI or Mixed:** `0 / 138`
- **Internal Pangram windows flagged:** `0 / 460` (highest window score: `1.47 × 10⁻¹¹`)
- **Word-weighted whole-book `fraction_ai`:** `5.67 × 10⁻¹⁷` (`0.000000%`)
- **Highest-scoring section:** *Extracts (Supplied by a Sub-Sub-Librarian)* at `2.83 × 10⁻¹⁵`

## Files

| File | Description |
|---|---|
| [`data/mobydick_pg2701_scores.jsonl`](data/mobydick_pg2701_scores.jsonl) | All 138 sections with exact verbatim `text`, document-level Pangram 4.1 scores, and all 460 internal `windows` |
| [`data/mobydick_pg2701_summary.csv`](data/mobydick_pg2701_summary.csv) | Flat 138-row CSV summary (one row per section, without text or window arrays) |
| [`charts/mobydick_pangram_social.png`](charts/mobydick_pangram_social.png) | Proportional chapter-by-chapter chart of the full scan |

## Schema (`data/mobydick_pg2701_scores.jsonl`)

Each line is a JSON object for one section in reading order:
- `section_id`, `order`, `title`: section identifier and heading from PG #2701
- `words`: whitespace-delimited word count sent
- `pangram_version`: `"4.1"`
- `prediction`, `headline`: Pangram verdict (`"Human"` / `"Human Written"`)
- `fraction_ai`, `fraction_ai_assisted`, `fraction_human`: document-level Pangram 4.1 scores
- `peak_window_score`: highest `ai_assistance_score` across that section's internal windows
- `num_windows`, `windows`: Pangram's internal window-level segments (`label`, `ai_assistance_score`, `confidence`, `word_count`, `token_length`, `start_index`, `end_index`)
- `text`: exact unmodified text sent to the API

## License

The text of *Moby-Dick* (`PG #2701`) is in the public domain. The score dataset and chart are released for open verification and reuse.

## AI Disclosure

I made this with Google Gemini 4 Neon.
