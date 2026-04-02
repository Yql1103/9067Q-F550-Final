# F550 Final Project — Supplementary Repository
**Candidate: 9067Q**  
**Assessment: 2026**

---

## Overview

This repository contains the supplementary data, processed transcripts,
sentiment scores, prompt templates, and figures supporting the F550 Final
Project submission.

**The main deck (9067Q.pptx) is fully self-contained.**  
This repository is provided as supporting material only.

---

## Repository Structure

```
9067Q-F550-Final/
├── 01_raw_transcripts/          64 files — raw earnings call transcripts
│   └── {TICKER}_{DATE}_secondary_public_raw.txt
├── 02_clean_transcripts/        64 files — cleaned (boilerplate removed)
│   └── {TICKER}_{DATE}_clean.txt
├── 03_outlook_sentences/        64 files — forward-looking sentences only
│   └── {TICKER}_{DATE}_outlook.txt
├── sentiment_scores_master.csv  64 rows — firm-call LM + FinBERT scores
├── sector_quarter_sentiment.csv  8 rows — sector-quarter aggregation
├── prompts/
│   ├── prompt_A_without_sentiment.txt   Exercise 2, Agent A
│   └── prompt_B_with_sentiment.txt      Exercise 2, Agent B
└── figures/
    ├── fig1_IT_LM_sentiment.png
    ├── fig2_Industrials_LM_sentiment.png
    ├── fig3_IT_FinBERT_sentiment.png
    ├── fig4_Industrials_FinBERT_sentiment.png
    ├── fig5_sector_comparison_LM_vs_FinBERT.png
    ├── fig6_company_ranking.png
    ├── fig7_FinBERT_probability_decomposition.png
    ├── fig8_IT_individual_trajectories.png
    └── fig9_Industrials_individual_trajectories.png
```

---

## Sample Coverage

| Sector | Firms | Calls per firm | Total calls |
|--------|-------|---------------|-------------|
| Information Technology | 8 (AAPL NVDA MSFT AVGO AMD QCOM TXN INTC) | 4 | 32 |
| Industrials | 8 (CAT HON GE DE ETN EMR RTX PH) | 4 | 32 |
| **Total** | **16** | **4** | **64** |

All calls have dates within calendar year 2024 (1 Jan – 31 Dec 2024).

---

## Sentiment Scoring Methods

### Method 1: Loughran-McDonald Lexicon (LM)
- Dictionary: Loughran & McDonald (2011), finance-specific word lists
- Positive words: 149 | Negative words: 137
- Formula: `LM Score = (Pos − Neg) / (Pos + Neg + 1)`
- Range: −1 to +1
- Applied at: outlook-extracted text level (not full transcript)

### Method 2: FinBERT
- Model: ProsusAI/finbert (BERT fine-tuned on financial text)
- Applied at: sentence level
- Formula: `FinBERT Score = mean(P_pos,j − P_neg,j)` across all outlook sentences
- Range: −1 to +1
- Normalisation for Exercise 2: `normalised = (raw + 1) / 2` → range 0–1

---

## Aggregation

1. **Firm-call level**: one LM score and one FinBERT score per firm-call observation
2. **Sector-quarter level**: equal-weight average within each sector × calendar quarter
3. Output: two quarterly sentiment time series (IT and Industrials)

---

## Key Results

| Sector | Quarter | LM Mean | FinBERT Mean |
|--------|---------|---------|--------------|
| IT | Q1 2024 | 0.591 | 0.111 |
| IT | Q2 2024 | 0.607 | 0.178 |
| IT | Q3 2024 | 0.609 | 0.123 |
| IT | Q4 2024 | 0.610 | 0.121 |
| Industrials | Q1 2024 | 0.338 | 0.204 |
| Industrials | Q2 2024 | 0.526 | 0.315 |
| Industrials | Q3 2024 | 0.434 | 0.369 |
| Industrials | Q4 2024 | 0.457 | 0.282 |

---

## Exercise 2 — NVDA Valuation Agent

Two decision windows as specified in the assignment:
- **Window 1**: 05/02/2024 – 10/02/2024 | Decision date: 2024-02-09
- **Window 2**: 05/08/2024 – 10/08/2024 | Decision date: 2024-08-09

Agent variants:
- **Agent A**: TTM multiples + 5-day prices only (no sentiment)
- **Agent B**: Same inputs + FinBERT sentiment score (normalised 0–1)

See `prompts/` folder for full prompt text.

---

## Data Sources

- Earnings call transcripts: company IR websites (primary); Motley Fool,
  Seeking Alpha (secondary where IR unavailable)
- Price data: Yahoo Finance (adjusted close, daily)
- NVDA TTM multiples: computed from public financial data

---

## Notes

- All transcript files follow naming convention: `{TICKER}_{YYYY-MM-DD}_{type}.txt`
- The three-layer pipeline (raw → clean → outlook) is illustrated in Appendix 1
  of the main deck
- Sentiment scores are reproducible from the outlook sentence files using the
  formulas above
