# SmartCX: AI-Powered Customer Feedback Analyzer

> Zero-shot classification pipeline that transforms unstructured customer feedback into structured, actionable intelligence — with zero manual labeling.

![Dashboard](assets/dashboard.png)

---

## Overview

Product teams waste dozens of hours manually reading feedback entries, delaying critical bug fixes and slowing down triage. **SmartCX** is an end-to-end AI data pipeline that automates this entirely.

It ingests raw, multi-source customer feedback, runs it through a large language model to classify sentiment and product themes, applies deterministic urgency scoring, and surfaces everything in a real-time executive dashboard with a live Emergency Feed for high-priority complaints.

**Estimated time reduction for manual triage: 95%**

---

## Pipeline Architecture

```
Raw CSV (Kaggle)
      |
      v
[Step 1] Data Cleaning — Python / Pandas
         - Remove missing rows
         - Strip HTML & corrupted characters
         - Deduplicate comments
      |
      v
[Step 2] AI Classification — Hugging Face BART
         - Zero-shot Sentiment: Positive / Negative
         - Zero-shot Theme: Onboarding / Checkout / Support / Bug / Feature
         - Rule-based Urgency: High / Low
      |
      v
[Step 3] Export — Google Sheets
         - Structured 8-column schema
         - Bridge to visualization layer
      |
      v
[Step 4] Dashboard — Google Looker Studio
         - Scorecard row (3 KPI tiles)
         - Brand Sentiment pie chart
         - Customer Pain by Product Area bar chart
         - High Urgency Emergency Feed table
```

---

## Tech Stack

| Layer | Tool |
|-------|------|
| Language | Python 3.10 |
| Data Processing | Pandas |
| AI Model | `facebook/bart-large-mnli` (Hugging Face) |
| Compute | Google Colab (T4 GPU) |
| Storage Bridge | Google Sheets |
| Visualization | Google Looker Studio |

---

## Key AI/PM Decisions

**Zero-Shot Strategy** — Deployed zero-shot classification to eliminate the time and financial overhead of manual data labeling, cutting time-to-market for the MVP to hours instead of weeks.

**Deterministic Urgency Logic** — The LLM's scope was deliberately restricted to abstract text understanding (Sentiment/Theme). Urgency scoring uses rule-based logic combining churn signals, operational failure patterns, and strong emotional language — maximizing triage accuracy while keeping compute costs low and logic fully auditable.

**Schema Enforcement** — Strict classification labels prevent AI output drift from breaking downstream dashboards, ensuring data integrity across the pipeline.

---

## Repository Structure

```
SmartCX/
├── README.md
├── PRD.md
├── requirements.txt
├── SmartCX_CustomerFeedbackAnalysis.ipynb
├── data/
│   └── sentiment-analysis.csv
└── assets/
    └── dashboard.png
```

---

## How to Run

### Prerequisites
- Google Colab account (free tier works; T4 GPU recommended)
- Google account (for Sheets + Looker Studio)

### Steps

1. **Clone the repo**
   ```bash
   git clone https://github.com/YOUR_USERNAME/SmartCX.git
   ```

2. **Open the notebook in Google Colab**
   - Go to [colab.research.google.com](https://colab.research.google.com)
   - File → Open notebook → GitHub → paste your repo URL
   - Select `SmartCX_CustomerFeedbackAnalysis.ipynb`

3. **Enable GPU** *(recommended)*
   - Runtime → Change runtime type → T4 GPU → Save

4. **Run all cells top to bottom**
   - Cell 1 will prompt you to upload `sentiment-analysis.csv`
   - The AI pipeline will classify all reviews automatically
   - Final cell downloads `customer-feedback-enriched.csv`

5. **Upload to Google Sheets**
   - Go to [sheets.google.com](https://sheets.google.com) → New sheet
   - File → Import → Upload `customer-feedback-enriched.csv`

6. **Connect to Looker Studio**
   - Go to [lookerstudio.google.com](https://lookerstudio.google.com)
   - Create → Report → Google Sheets → select your sheet
   - Rebuild the three dashboard views following Step 4 in the notebook

---

## Dashboard Views

| View | Chart Type | Purpose |
|------|-----------|---------|
| KPI Scorecard | 3 number tiles | Total reviews, % negative, high urgency count |
| Overall Brand Sentiment | Pie chart | Positive vs Negative split |
| Customer Pain by Product Area | Stacked bar | Which theme drives most complaints |
| High Urgency Complaints | Filtered table | Real-time emergency feed |

---

## Limitations & Future Work

- **Sarcasm:** Zero-shot models misclassify sarcastic reviews (e.g., *"Love it when the app crashes!"* scores as Positive). A sarcasm pre-filter would improve accuracy.
- **Dataset scope:** The Kaggle dataset spans multiple industries (restaurants, hotels, retail). In production, a single-product ticket dataset would yield tighter theme clustering.
- **Scale:** Google Sheets has a 10M cell limit. At scale, replace with BigQuery + Looker Studio native connector.
- **Urgency model:** Rule-based urgency could be replaced with a fine-tuned classifier trained on labeled support tickets.

---

## Skills Demonstrated

`Natural Language Processing` `Zero-Shot Classification` `Hugging Face Transformers` `Python` `Pandas` `Google Colab` `Looker Studio` `Data Visualization` `ETL Pipeline` `AI Product Management` `Customer Experience (CX)` `Business Intelligence`

---

## License

MIT License — free to use, adapt, and build on.
