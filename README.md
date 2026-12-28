# NFC emergency card

Flagging heart failure patients at high risk of death from their medical record.

Mini project for Special Topics in Artificial Intelligence, Assoc. Prof. Dr. Seda Karateke
Djeneba Diallo, 262168023, December 2026

## The idea

A person collapses and cannot speak. A responder scans the NFC card or bracelet they wear, and a model reads the medical record and says "high risk" or "lower risk". This project is the model. The card and the phone screens are the application I imagine. They were not built.

## Files

| File | Content |
|---|---|
| `nfc_emergency_risk.ipynb` | Full code with outputs |
| `report.pdf` | Three page report |
| `presentation.pptx` | Slides |
| `data/` | The dataset (299 patients, no names) |
| `figures/` | Figures made by the notebook |

## Results on 60 test patients

| Method | Balanced accuracy | Sensitivity | Specificity |
|---|---|---|---|
| Majority dummy | 0.500 | 0.000 | 1.000 |
| Logistic regression | 0.629 | 0.526 | 0.732 |

Over 20 repeats of cross-validation, balanced accuracy averages 0.697. The `time` column (length of follow-up) is left out because nobody could know it when scanning a card.

The patients were followed for 4 to 285 days, so this is not emergency data. The model is a course project and must not be used for medical decisions.

## How to run

```
pip install -r requirements.txt
jupyter notebook nfc_emergency_risk.ipynb
```

Then choose Restart Kernel and Run All. It also runs in Google Colab, where the notebook downloads the data by itself.

## Sources and tools

- Heart Failure Clinical Records, UCI Machine Learning Repository: https://archive.ics.uci.edu/dataset/519/heart+failure+clinical+records
- D. Chicco, G. Jurman (2020), BMC Medical Informatics and Decision Making 20:16
- A. Y. Ng, M. I. Jordan (2002), On Discriminative vs. Generative Classifiers, NeurIPS
- AI tool used: Claude Opus 5.6 (Anthropic). The NFC card idea is mine.
