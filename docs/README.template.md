# Aspect-Based Sentiment Analysis

**Case study · Bachelor's thesis · Indonesian NLP**

## Problem
An opinion can identify a disaster-response issue and express sentiment about it. This thesis predicts both the discussed aspect and its sentiment from Indonesian YouTube and X opinions.

## Approach
1. Collect, label and preprocess 1,822 opinions; check annotator agreement.
2. Use one shared split: 1,238 train, 219 validation and 365 test opinions.
3. Fine-tune separate IndoBERT classifiers with Optuna hyperparameter search.
4. Combine predictions and evaluate individual tasks and joint aspect–sentiment labels.

## Results
| Task · 365 held-out opinions | Macro-F1 |
| --- | ---: |
| Sentiment | **0.9812** |
| Aspect | **0.8702** |
| Joint aspect–sentiment | **0.8326** |

Aspect classes cover mitigation, emergency response, recovery and other topics. These are saved thesis-run results; screenshot generation does not retrain the models.

**Stack:** Python, PyTorch, IndoBERT, Hugging Face Transformers, Optuna.

![Held-out aspect classification report and confusion matrix](docs/screenshots/03-aspect-results.png)

[Screenshots and evidence](docs/SCREENSHOTS.md) · [Notebook workflow and reproduction](ENGINEERING.md) · [Combined pipeline](04_modeling_dan_pipeline/03_pipeline_gabungan_aspek_sentimen.ipynb)

Source notebooks, final CSV splits and saved results are included. The reproduction guide covers Colab/Drive setup and checkpoint prerequisites.
