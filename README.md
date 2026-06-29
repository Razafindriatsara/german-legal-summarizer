# German Legal Document Summarizer

> Automatic extraction and summarization of German contracts using NLP — Mietvertrag, Arbeitsvertrag, Kaufvertrag.

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![scikit-learn](https://img.shields.io/badge/scikit--learn-TF--IDF-F7931E?logo=scikit-learn)
![Plotly](https://img.shields.io/badge/Plotly-Visualization-3F4F75?logo=plotly)
![NLP](https://img.shields.io/badge/NLP-Legal%20Text-green)

---

## Project Overview

German legal contracts are dense and complex. This project builds an NLP pipeline that:

1. **Summarizes** contracts automatically using TF-IDF extractive ranking
2. **Extracts** structured entities: parties, amounts, dates, deadlines, and paragraphs
3. **Exports** results as structured JSON ready for downstream systems
4. **Visualizes** findings with interactive Plotly charts

**Business value:** Automate first-pass contract review — useful for LegalTech, HR systems, and compliance tooling.

---

## Results

| Contract | Words | Summary Words | Compression | Parties | Amounts | Dates |
|---|---|---|---|---|---|---|
| Mietvertrag | 157 | 38 | 24% | Thomas Bauer, Sandra Klein | 5 | 2 |
| Arbeitsvertrag | 162 | 34 | 21% | Markus Hoffmann, Jean Martin Razafindriatsara | 2 | 2 |
| Kaufvertrag | 151 | 37 | 25% | Anna Müller, Peter Schmidt | 5 | 2 |

---

## Pipeline

```
Raw German Contract Text
        │
        ▼
Sentence Tokenization (regex)
        │
        ▼
TF-IDF Vectorization (scikit-learn)
        │
        ▼
Cosine Similarity Scoring
        │
        ├──► Top-N Sentences → Extractive Summary
        │
        └──► Regex Entity Extraction
                 ├── Parteien  (Herrn/Frau + Name)
                 ├── Beträge   (EUR amounts)
                 ├── Daten     (DD.MM.YYYY)
                 ├── Fristen   (N Wochen/Monate/Jahre)
                 └── Paragraphen (§N Titel)
                          │
                          ▼
                  Structured JSON Output
```

---

## Sample JSON Output

```json
{
  "dokument": "Arbeitsvertrag",
  "wortanzahl": 162,
  "kompressionsrate": "21.0%",
  "entitaeten": {
    "betraege": ["4.500,00", "54.000,00"],
    "daten": ["21.06.1981", "01.10.2026"],
    "parteien": ["Markus Hoffmann", "Jean Martin Razafindriatsara"],
    "fristen": [["6", "Monate"], ["2", "Wochen"], ["4", "Wochen"]],
    "paragrafen": ["Beginn und Art der Tätigkeit", "Arbeitszeit", "Vergütung"]
  }
}
```

---

## Visualizations

| File | Description |
|---|---|
| `chart1_compression.html` | Original vs summary word count per contract |
| `chart2_entities.html` | Entity counts by type per contract |
| `chart3_amounts.html` | Monetary amounts distribution (log scale) |

---

## Tech Stack

- **Python** — pipeline orchestration
- **scikit-learn** — TF-IDF vectorization + cosine similarity scoring
- **regex** — entity extraction (amounts, dates, parties, deadlines)
- **Pandas** — result aggregation and tabular output
- **Plotly** — interactive HTML visualizations

---

## Getting Started

```bash
git clone https://github.com/Razafindriatsara/german-legal-summarizer
cd german-legal-summarizer
pip install scikit-learn pandas plotly
jupyter notebook legal_doc_summarizer.ipynb
```

---

## Extensions

- Swap TF-IDF for a **German LLM** (e.g., `deepset/gbert-large`) for abstractive summaries
- Add **Streamlit UI** so non-technical users can upload contracts
- Integrate **LangChain** for Q&A over contract collections (→ Project 3: PDF Knowledge Assistant)
- Deploy as a **REST API** with FastAPI (→ Project 5: ML API)
- Build a **contract risk scorer** using a fine-tuned classifier
