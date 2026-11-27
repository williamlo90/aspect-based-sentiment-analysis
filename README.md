# Aspect-Based Sentiment Analysis

Indonesian NLP research predicting disaster-response aspects and sentiment from YouTube and X opinions. Bachelor's thesis with separate IndoBERT classifiers and a combined prediction pipeline.

**Stack:** Python, PyTorch, IndoBERT, Hugging Face Transformers, scikit-learn, Optuna

## Results

| Task, same 365 held-out opinions | Macro-F1 |
| --- | ---: |
| Sentiment | **0.9812** |
| Aspect | **0.8702** |
| Joint aspect-sentiment | **0.8326** |

Dataset: 1,822 opinions; 1,238 train, 219 validation, 365 test. Scores come from saved thesis runs. Publishing this source package does not retrain the models.

## Quick verification

```sh
python scripts/check_repository.py
python scripts/check_repository.py
```

These commands verify source or recorded evidence without model downloads or retraining.

## Workflow

Prepare and label opinions; restore fixed splits; fine-tune separate IndoBERT models with Optuna; restore both checkpoints; run the combined aspect-sentiment pipeline.

## Data and dependencies

Social-media text and trained checkpoints are excluded. Supply the original fixed splits or your own authorized labeled data. Expected split counts: 1,238 train / 219 validation / 365 test. Labels are in `05_dataset_final/label_mapping.json`. Training notebooks expect `data_split` CSVs and Colab/Drive output paths; configure them before execution. New data or training produces a new evaluation rather than reproducing the recorded numbers automatically.

See [data instructions](data/README.md) and [dependencies](requirements.txt).

## Repository map

- `data/`: dataset and checkpoint setup.
- `results/`: measured results and scope.
- `tests/`: test entry points.
- `scripts/`: source-package validation.
- `docs/`: report screenshots and documentation.
- Original modules and phase folders retain their import paths for reproduction.

## Notebooks

- [03_preprocessing_dan_EDA/Exploratory_Data_Analysis_(EDA).ipynb](03_preprocessing_dan_EDA/Exploratory_Data_Analysis_(EDA).ipynb)
- [03_preprocessing_dan_EDA/Universal_Text_preprocessing.ipynb](03_preprocessing_dan_EDA/Universal_Text_preprocessing.ipynb)
- [04_modeling_dan_pipeline/00_split_data_universal.ipynb](04_modeling_dan_pipeline/00_split_data_universal.ipynb)
- [04_modeling_dan_pipeline/01_model_sentimen_indobert.ipynb](04_modeling_dan_pipeline/01_model_sentimen_indobert.ipynb)
- [04_modeling_dan_pipeline/02_model_aspek_indobert.ipynb](04_modeling_dan_pipeline/02_model_aspek_indobert.ipynb)
- [04_modeling_dan_pipeline/03_pipeline_gabungan_aspek_sentimen.ipynb](04_modeling_dan_pipeline/03_pipeline_gabungan_aspek_sentimen.ipynb)
