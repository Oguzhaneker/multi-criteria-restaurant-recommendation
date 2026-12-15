
# Multi-Criteria Restaurant Recommendation System using Turkish Google Maps Reviews

BIM444 Graduation Project, Eskişehir Technical University, Department of Computer Engineering.
Presented at the 19th Project Fair and Competition (2026), BİL-15.

**Authors:** Oğuzhan Eker, Emine Nur Güçlü
**Advisor:** Asst. Prof. Dr. Ahmet Aydın

## Overview

Restaurant platforms usually rely on a single overall rating. This project recommends restaurants using multiple criteria (food, service, atmosphere, overall) extracted from Turkish Google Maps reviews.

The system combines:

- BERT-based missing value imputation for criterion-level ratings
- Neighborhood-based Multi-Criteria Collaborative Filtering (MCCF) with cosine similarity
- LLaMA-based review summarization
- A Flutter mobile application with recommendations, reviews, location and restaurant summaries

![Methodology pipeline](images/pipeline.png)

## Results

### Imputation (lower is better)

| Algorithm | RMSE 25% | MAE 25% | RMSE 50% | MAE 50% | RMSE 75% | MAE 75% |
|---|---|---|---|---|---|---|
| MICE | 0.905 | 0.646 | 1.055 | 0.761 | 1.271 | 1.034 |
| MissForest | 1.130 | 0.764 | 1.282 | 0.902 | 1.505 | 1.188 |
| GAIN | 1.998 | 1.401 | 1.914 | 1.304 | 2.431 | 1.876 |
| **BERT (ours)** | **0.710** | **0.494** | **0.735** | **0.523** | **0.769** | **0.534** |

Imputation raised recommendation coverage from 22.1% (~301 restaurants) to 43.8% (~597 restaurants), about a 98% increase.

### Top-k recommendation

Precision@k stayed around 0.79 for k = 1 to 5, and nDCG@k ranged from 0.886 to 0.939.

## Mobile app

![App screenshots](images/app.png)

## Poster

[Project poster (PDF)](docs/poster.pdf)

## Tech stack

Python, BERT, MICE, MissForest, GAIN, cosine-similarity MCCF, LLaMA, Flutter (Dart), Google Maps API

## Data

Turkish reviews from the Kaggle dataset "Gmaps 800k Reviews" (A. Kocak).

## References

1. Devlin et al., "BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding", NAACL-HLT 2019.
2. Göksel, Aydın, Batmaz, Kaleli, "A Novel Missing Value Imputation for Multi-Criteria Recommender Systems", Information Processing & Management, 62(3), 2025.

## Source code

The source code is kept private for academic reasons. Contact me if you would like to see it.
