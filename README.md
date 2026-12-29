# Hold Short

**Dhruv Srivastav** | CodeChef-VIT AI/ML Recruitment 2027

A flight-delay model scored 100% in testing but kept missing delays once it went live. This project shows why, fixes the data and the test, and trains a new model that warns ground crews at JFK, LaGuardia and Newark before a delayed hour starts.

## Results

Tested on months the model had not seen, with alerts for at most 30% of airport-hours:

| Tested on | Alert share | Recall | F2 |
|---|---|---|---|
| July-August | 29.97% | 0.688 | 0.711 |
| September-October | 29.99% | 0.821 | 0.650 |

The full story, including what could still go wrong, is in [AUDIT.md](AUDIT.md).

## Files

| File | What it is |
|---|---|
| `notebook.ipynb` | The original result, the six fixes, the new model and the final predictions |
| `AUDIT.md` | What went wrong, how I proved it and what changed |
| `predictions.csv` | Risk score and alert for each airport-hour in November and December |
| `AI_USE.md` | How I used AI |

## Setup

You need Python 3 (I used 3.14.7).

1. Download this repository.
2. Download `roster.csv`, `messages.csv` and `outcomes.csv` from the [starter folder](https://drive.google.com/drive/folders/1pv1jpBLictXl0_69LoJtlNHYg-Xe93kr?usp=sharing) and put them in the same folder as the notebook.
3. In a terminal, inside that folder:

```
python3 -m venv .venv
source .venv/bin/activate
pip install pandas==3.1.2 numpy==2.5.5 scikit-learn==1.10.0 matplotlib==3.11.2 threadpoolctl==3.8.0 notebook==7.7.0
python -m notebook notebook.ipynb
```

On Windows, use `.venv\Scripts\activate` instead of the `source` line.

## Reproduce the results

In the notebook, choose **Kernel > Restart Kernel and Run All Cells**. It runs on a normal laptop and writes `predictions.csv`.
