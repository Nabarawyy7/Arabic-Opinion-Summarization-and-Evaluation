# Arabic Opinion Summarization and Evaluation

An NLP course project on AOSED, a dataset of Arabic restaurant reviews with human-checked reference summaries. For each restaurant, the system turns all reviews into:

- a score from 0 to 100 for eight aspects: food, price, portion size, service, waiting time, delivery, cleanliness and place
- a short Arabic summary, in an extractive version (customers' own words) and an abstractive version (written by a fine-tuned model)
- an interactive dashboard that also accepts new reviews

![Dashboard](images/dashboard.png)

## How it works

1. Clean and normalize the reviews, then split them into clauses.
2. Tag the aspect of each clause with keyword rules and LaBSE embeddings.
3. Tag its sentiment with CAMeLBERT-DA.
4. Score each aspect by the share of positive reviews. At least three clear reviews are needed.
5. Select up to nine representative opinions and build both summaries. AraT5v2 is fine-tuned on 70 restaurants for the abstractive one.
6. Check the abstractive summary against the reviews and remove unsupported content.

## Results

Restaurant sentiment, on 30 held-out restaurants: 87% accuracy and 0.81 macro-F1. Always answering "positive" gives 77% accuracy.

Summaries, on 15 test restaurants:

| Method | ROUGE-L | BERTScore | Coverage |
|---|---|---|---|
| GPT-4o* | 0.325 | 0.734 | 0.830 |
| Claude 3 Sonnet | 0.136 | 0.648 | 0.665 |
| JAIS-30B | 0.091 | 0.605 | 0.563 |
| TextRank baseline | 0.060 | 0.585 | 0.479 |
| AraT5v2, not fine-tuned | 0.036 | 0.334 | 0.000 |
| Ours: extractive | 0.055 | 0.576 | 0.496 |
| Ours: AraT5v2, fine-tuned | 0.150 | 0.659 | 0.521 |
| Ours: AraT5v2 + evidence check | 0.131 | 0.638 | 0.469 |

\* GPT-4o wrote the first drafts of the reference summaries, which gives it an advantage.

**Main limitations:** the test set is small, clause-level accuracy was not measured, and the abstractive summaries are too positive (all 15 read as positive, although four of the restaurants are negative). The notebook's last section lists the rest.

## Files

| File | Content |
|---|---|
| `AOSED_complete_project_submission.ipynb` | Final notebook: the full project with its outputs |
| `AOSED_IEEE_Report.pdf` | Final report in IEEE format |
| `AOSED_Final_Deliverable.pptx` | Final presentation |
| `NLP_Project_Phase_1.ipynb` | Phase 1 notebook: exploration and preprocessing |
| `AOSED_Dataset_Exploration_Preprocessing.pptx` | Phase 1 slides |
| `data/` | Cleaned and tokenized reviews and reference summaries |

## How to run

1. Open `AOSED_complete_project_submission.ipynb` in Google Colab.
2. Choose *Runtime → Change runtime type → T4 GPU*.
3. Choose *Runtime → Run all*.

The notebook installs its libraries and downloads AOSED and the pretrained models itself. The dashboard opens in section 11. Fine-tuning runs again each time, so the abstractive summaries can differ slightly from the saved outputs.

## Team

Habiba Ahmed, Omar El Nabarawy, Rokaya Radwan and Jana Sherif, Egypt University of Informatics.

## Data and license

[AOSED](https://huggingface.co/datasets/bayandashnan/AOSED) was released by Aldashnan et al. under CC BY-NC-SA 4.0. The files in `data/` are processed versions of it, so the same license applies: non-commercial use, with attribution, shared under the same terms.
