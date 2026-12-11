# SkillPulse AI

### Intelligent IT Job Market Analysis & Automatic Skill Extraction

**Academic Project — Text Mining & Social Media Analysis**

- **University:** Université Sultan Moulay Slimane
- **Faculty:** Faculté des Sciences Appliquées — Béni Mellal
- **Program:** Master Intelligence Artificielle et Cybersécurité — S3
- **Academic Year:** 2026–2027
- **Module:** Text Mining & Social Media Analysis

---

## 1. Project Overview

SkillPulse AI is an intelligent platform designed to analyze the IT job market using Natural Language Processing (NLP), Text Mining, Machine Learning, and Deep Learning.

The platform processes job descriptions collected from public job platforms and transforms unstructured text into structured and actionable information.

It aims to identify professional domains, extract technical skills, classify job opportunities, and discover emerging technologies and market trends.

## 2. Main Objectives

- Collect thousands of IT job postings from public sources.
- Explore and preprocess textual data.
- Experiment with different text representation techniques.
- Train and compare multiple NLP classification models.
- Automatically classify IT job descriptions.
- Extract and normalize technical skills.
- Identify the most demanded technologies.
- Analyze IT employment market trends.
- Provide an interactive dashboard for data exploration.

## 3. Data Sources

### Corpus A — Collected Data

Real-world, generally unlabeled IT job postings.

Planned sources:

| Source | Description |
|---|---|
| Arbeitnow | Public Job Board API |
| Greenhouse | Public Job Board API |
| Lever | Public Postings API |

Target volume: 5,000–15,000 job postings, depending on source availability.

Collected information includes:

- Job ID
- Job title
- Job description
- Company
- Location
- Publication date
- Job type
- Skills and tags
- Original URL
- Collection source

### Corpus B — Labeled Reference Dataset

Used for model training, validation, and evaluation.

Main dataset:

https://huggingface.co/datasets/djinni89/it-job-dataset-2023-2025

Complementary dataset:

https://huggingface.co/datasets/lang-uk/recruitment-dataset-job-descriptions-english

The original labels, class distribution, data quality, and compatibility with Corpus A must be examined before modeling.

## 4. Target Classification Categories

The initial candidate taxonomy includes:

1. AI / Machine Learning
2. Data Science / Data Engineering
3. Software Engineering
4. Cloud Computing / DevOps
5. Cybersecurity
6. Quality Assurance / Testing

The final mapping will be validated after dataset exploration.

## 5. Text Representation Techniques

The project will experiment with:

- Bag of Words (BoW)
- TF-IDF
- Word2Vec
- GloVe
- FastText
- Doc2Vec
- BERT
- Sentence-BERT (SBERT)
- ELMo

Each representation will be studied and evaluated according to its characteristics, dimensionality, advantages, and limitations.

## 6. Machine Learning & Deep Learning Models

### Classical Machine Learning

- Multinomial Naive Bayes
- Logistic Regression
- Support Vector Machine (SVM)
- Random Forest

### Sequential Models

- RNN
- LSTM
- GRU

### Transformers

- BERT
- DistilBERT

The experiments will use coherent combinations of representations and classification architectures.

## 7. Automatic Skill Extraction

SkillPulse AI will include a module for identifying technical skills in job descriptions.

Example input:

> We are looking for an AI Engineer with experience in Python, PyTorch, LangChain, RAG, AWS and Docker.

Expected output:

- Python
- PyTorch
- LangChain
- RAG
- AWS
- Docker

Planned approaches:

- Dictionary-based extraction
- Phrase matching
- Skill normalization
- Named Entity Recognition (spaCy)
- Semantic matching using Sentence-BERT

## 8. System Architecture

The project is organized into the following layers:

1. Data Collection Layer
2. Data Exploration & Processing Layer
3. Text Representation Layer
4. Machine Learning & Deep Learning Layer
5. Skill Extraction Layer
6. Evaluation Layer
7. Market Analysis Layer
8. Application Layer
9. Storage Layer

## 9. Technology Stack

| Area | Technologies |
|---|---|
| Programming | Python |
| Dependency management | Poetry |
| Data collection | Requests, REST APIs |
| Data manipulation | Pandas, NumPy |
| NLP preprocessing | NLTK, spaCy |
| Classical ML | Scikit-learn |
| Deep Learning | PyTorch |
| Transformers | Hugging Face |
| Embeddings | Gensim, Sentence-Transformers |
| Visualization | Matplotlib, Seaborn, Plotly |
| Database | PostgreSQL |
| Backend | FastAPI |
| Dashboard | Streamlit |
| Experimentation | Jupyter Notebook, Google Colab |

## 10. Project Structure

```text
skillpulse-ai/
├── data/
│   ├── raw/
│   │   ├── corpus_a/
│   │   └── corpus_b/
│   ├── processed/
│   ├── splits/
│   └── predictions/
│
├── notebooks/
│
├── src/
│   ├── collection/
│   ├── preprocessing/
│   ├── representations/
│   ├── classification/
│   ├── extraction/
│   ├── evaluation/
│   ├── analysis/
│   └── utils/
│
├── configs/
│
├── models/
│   ├── classifiers/
│   ├── embeddings/
│   ├── vectorizers/
│   └── checkpoints/
│
├── backend/
│   └── app/
│       ├── api/
│       ├── schemas/
│       └── services/
│
├── dashboard/
│   ├── pages/
│   └── components/
│
├── reports/
│   ├── figures/
│   ├── tables/
│   ├── results/
│   └── final_report/
│
├── .env.example
├── .gitignore
├── pyproject.toml
└── README.md
```

## 11. Experimental Workflow

| Phase | Description |
|---|---|
| 01 | Data collection |
| 02 | Data exploration |
| 03 | Text preprocessing |
| 04 | Text representations |
| 05 | Labeled dataset preparation |
| 06 | Classical ML experiments |
| 07 | Sequential model experiments |
| 08 | Transformer fine-tuning |
| 09 | Model comparison |
| 10 | Automatic skill extraction |
| 11 | Corpus A classification |
| 12 | Market analysis and visualization |

## 12. Evaluation Metrics

Classification:

- Accuracy
- Precision
- Recall
- F1-score
- Macro F1-score
- Confusion Matrix

Performance:

- Training time
- Inference time

Skill extraction:

- Extraction Precision
- Extraction Recall
- Extraction F1-score

## 13. Methodological Considerations

Two separate corpora will be maintained:

- Corpus A: Real-world collected job postings.
- Corpus B: Labeled reference dataset.

The classification models will be trained and evaluated using Corpus B.

After model comparison, the selected model will be applied to Corpus A.

To prevent data leakage:

- Remove duplicates before splitting.
- Split data before fitting transformations.
- Fit TF-IDF only on training data.
- Use validation data for hyperparameter selection.
- Keep test data for final evaluation.

All collection procedures, data sources, licenses, and experimental parameters must be documented.

## 14. Expected Final Result

The final SkillPulse AI platform will provide:

- Automated job collection.
- Text preprocessing and analysis.
- IT job domain classification.
- Automatic technical skill extraction.
- Technology demand analysis.
- Interactive market analytics dashboard.
- Model performance comparison.

The objective is to build a reproducible, documented, scientifically evaluated, and practical Text Mining application.

---

**Project:** SkillPulse AI  
**Academic Year:** 2026–2027  
**Field:** Artificial Intelligence, NLP & Text Mining