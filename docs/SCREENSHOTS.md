# Screenshots

Project 7 - Aspect-Based Sentiment Analysis

Application images are preserved captures from the recorded local runs. Evaluation images render actual saved notebook outputs; capture does not execute training or inference.

## Shared labeled dataset split

Final model notebook: 1,238 train, 219 validation and 365 test opinions. Its recorded class counts match the included final CSV splits.

![Shared labeled dataset split](screenshots/01-data-split.png)

Source: [04_modeling_dan_pipeline/02_model_aspek_indobert.ipynb](../04_modeling_dan_pipeline/02_model_aspek_indobert.ipynb) · saved output cells 6 (zero-based) · [readable output](screenshots/reports/01-data-split.html)

## Sentiment classification

Saved thesis evaluation: sentiment classification report and confusion matrix on 365 held-out opinions.

![Sentiment classification](screenshots/02-sentiment-results.png)

Source: [04_modeling_dan_pipeline/01_model_sentimen_indobert.ipynb](../04_modeling_dan_pipeline/01_model_sentimen_indobert.ipynb) · saved output cells 40, 41 (zero-based) · [readable output](screenshots/reports/02-sentiment-results.html)

## Aspect classification

Saved thesis evaluation: four disaster-response aspects, with per-class performance and confusion matrix.

![Aspect classification](screenshots/03-aspect-results.png)

Source: [04_modeling_dan_pipeline/02_model_aspek_indobert.ipynb](../04_modeling_dan_pipeline/02_model_aspek_indobert.ipynb) · saved output cells 40, 41 (zero-based) · [readable output](screenshots/reports/03-aspect-results.html)

## Joint aspect–sentiment evaluation

Joint macro-F1 is 0.8326; separate sentiment/aspect scores measure different tasks.

![Joint aspect–sentiment evaluation](screenshots/04-joint-evaluation.png)

Source: [04_modeling_dan_pipeline/03_pipeline_gabungan_aspek_sentimen.ipynb](../04_modeling_dan_pipeline/03_pipeline_gabungan_aspek_sentimen.ipynb) · saved output cells 9, 11 (zero-based) · [readable output](screenshots/reports/04-joint-evaluation.html)

## Sentiment training curves

Training curves embedded in the original thesis notebook. No training or predictions are rerun by screenshot capture.

![Sentiment training curves](screenshots/05-training-curves.png)

Source: [04_modeling_dan_pipeline/01_model_sentimen_indobert.ipynb](../04_modeling_dan_pipeline/01_model_sentimen_indobert.ipynb) · saved output cells 32 (zero-based) · [readable output](screenshots/reports/05-training-curves.html)

## Recreate the documentation images

From the project root, with Node.js 22 or later:

```powershell
npm install --prefix docs/tools
npx --prefix docs/tools playwright install chromium
node docs/tools/capture.cjs
```

Saved notebook outputs are the inputs. No Python environment, model weights or GPU is required. Original UI captures are copied byte-for-byte when available; otherwise the retained copies are checksum-verified against [the manifest](screenshots/manifest.json). Fresh live application capture uses the project's demo guide.

Verify screenshot hashes, source bindings and local documentation links with standard-library Python:

```powershell
python docs/tools/verify_docs.py
```
