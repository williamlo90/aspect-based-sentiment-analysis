# Thesis reproduction

Social-media text and trained checkpoints are excluded. Supply the original fixed splits or your own authorized labeled data. Expected split counts: 1,238 train / 219 validation / 365 test. Labels are in `05_dataset_final/label_mapping.json`. Training notebooks expect `data_split` CSVs and Colab/Drive output paths; configure them before execution. New data or training produces a new evaluation rather than reproducing the recorded numbers automatically.

Prepare and label opinions; restore fixed splits; fine-tune separate IndoBERT models with Optuna; restore both checkpoints; run the combined aspect-sentiment pipeline.

Notebook outputs are cleared. Recorded metrics and report images remain in `results/` and `docs/screenshots/`. Training is opt-in; trained checkpoints are not bundled.
