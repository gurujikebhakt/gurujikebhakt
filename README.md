<p align="center"><code>Python</code> &nbsp; <code>NumPy</code> &nbsp; <code>FastAPI</code> &nbsp; <code>Jupyter</code></p>

<h1 align="center">Machine learning &amp; backend development</h1>

<p align="center">I work with signals, text and scanned documents. I like building models from scratch so I can check how they learn and where they fail.</p>

### 🫀 Featured project · [ECG classification](https://github.com/gurujikebhakt/godswork)

Can a model distinguish ECGs labeled for myocardial infarction from normal tracings? I built a **1D CNN–RNN in NumPy** for 12-lead signals and a separate classifier for written ECG reports.

| Eligible ECGs | Held-out ECGs | Waveform ROC AUC |
| :---: | :---: | :---: |
| **14,565** | **1,466** | **0.951** |

The waveform model missed 148 of 550 positive cases at the default threshold. The [error breakdown](https://github.com/gurujikebhakt/godswork#full-ecg-evaluation) shows why this remains a research exercise.

[Training code](https://github.com/gurujikebhakt/godswork/blob/main/train.py) &nbsp; · &nbsp; [Gradient checks](https://github.com/gurujikebhakt/godswork/blob/main/checks.py) &nbsp; · &nbsp; [Offline tests](https://github.com/gurujikebhakt/godswork/blob/main/test_offline.py)

### 🧰 More projects

| Project | What to explore |
| --- | --- |
| [SmartDocChain](https://github.com/gurujikebhakt/sms-ps1-) | Search scanned university records with offline OCR, document classification and role-based access. |
| [Sudoku solver](https://github.com/gurujikebhakt/solver) | Follow a recursive search as it tests digits and backtracks through a 9×9 grid. |
| [ML fundamentals](https://github.com/gurujikebhakt/ML-learning-project) | Explore ten guided notebooks on regression, NLP, recommendations and time series. |
