# AI-101 ML Assignment: Training ML Models on Three Data Modalities

**Student:** Safa Shafique | **Roll No.:** 70177808 | **Section:** BSRAI(A)
**Course:** AI-101 Introduction to AI, The University of Lahore | **Instructor:** Dr. Muhammad Awais

## Tasks
| Pool | Task | Modality | Folder |
|---|---|---|---|
| A | A1 Breast Cancer diagnosis | Tabular | `A1_Breast_Cancer/` |
| B | B3 Clothing review star rating | Text + tabular | `B3_Clothing_Reviews/` |
| C | C3 Image captioning (Flickr8k) | Image + text | `C3_Image_Captioning/` |

Each task folder contains the executed notebook, a `figures/` folder, `data/README.md` (how to get the data) and `report/` (the 2-page PDF, with LaTeX source in `report/source/`).

## Headline results (test set)
- **A1:** Logistic Regression, SVM and Random Forest all reach accuracy 0.9737. Selected model (by cross-validation): SVM, F1 0.9630, ROC-AUC 0.9927.
- **B3:** Logistic Regression macro-F1 0.4856 (accuracy 0.6372); Linear SVM accuracy 0.6611. Always-5-stars baseline: accuracy 0.5539. Recommended IND was not used.
- **C3:** Best BLEU-4 0.1896 (EfficientNet-B0 encoder, beam search k=5); BLEU-1 0.5680.

## How to run
1. Install packages: `pip install -r requirements.txt`.
2. Get each dataset as described in that task's `data/README.md`.
3. Open the notebook and choose Kernel > Restart and Run All. All random seeds are fixed to 42.
- A1 and B3 were run in local Jupyter (Python 3.13). C3 was run on Google Colab (Tesla T4, PyTorch 2.14.1).

## AI use
See [AI_DISCLOSURE.md](AI_DISCLOSURE.md).
