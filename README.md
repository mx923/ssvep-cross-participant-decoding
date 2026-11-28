# SSVEP decoding across unseen participants

An offline study of cross-participant steady-state visual evoked potential (SSVEP) decoding on Nakanishi2015, using data downloaded through MOABB. A training-free CCA baseline is compared with a small spectral logistic regression model under within-participant and leave-one-subject-out (LOSO) evaluation.

## Report and notebook

- [English report](报告/SSVEP_Unseen_Participants_Report.docx)
- [Executed, self-contained Jupyter notebook](代码/SSVEP_unseen_participants.ipynb)
- [Saved results and verification records](数据/)
- [Figures in PNG and SVG](报告/图表/)

The three folders retain the supplied project organization: `代码` contains code, `数据` contains derived data, and `报告` contains the report and figures.

## Main results

| Model and evaluation | Test accuracy |
| --- | ---: |
| CCA, no personal calibration | 83.33% |
| Logistic regression, within-participant | 56.17% |
| Logistic regression, LOSO | 44.94% |
| Logistic regression, LOSO with matched training size | 36.26% |

The mean paired LR loss from within-participant to LOSO evaluation is 11.22 percentage points. Accuracy decreases for 8 of 10 participants. Matching the LOSO training size to 144 trials gives a 19.91-point paired gap. Errors vary more across participants than across frequencies; their concentration depends on the decoder.

![Accuracy across participants](报告/图表/01_participants.png)

## Reproduce the analysis

The recorded analysis environment uses Python 3.12.14. Package pins are provided in [requirements-lock.txt](代码/requirements-lock.txt), matching the versions recorded in `数据/run_metadata.json`.

From the repository root on Windows:

```powershell
cd 代码
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements-lock.txt
```

Open `SSVEP_unseen_participants.ipynb` in Jupyter or VS Code, select this environment, and restart the kernel and run all cells. Start the notebook with `代码` as the working directory. The notebook embeds all analysis routines and does not require separate Python source files. The saved outputs can also be read without running the experiment.

On first execution, MOABB downloads approximately 155 MB of source EEG data. Internet access is required. The notebook creates `代码/data/` for the cache and `代码/outputs/` for fresh results. The `数据/` folder contains the supplied result snapshot, not the original EEG recordings.

The saved audits document the original analysis run. `run_metadata.json` includes hashes of the original modular source files; this compact delivery instead provides their analysis routines embedded in the notebook.

## Scope

The dataset contains 10 participants, 12 known target frequencies, 15 recording blocks per participant, and 1,800 trials. The study uses eight EEG channels and two-second, zero-phase-filtered windows. Results concern unseen participants within the same dataset and recording setup; they do not establish cross-device, clinical, or real-time online performance.

## Sources

- Nakanishi et al. (2015), *PLOS ONE*: https://doi.org/10.1371/journal.pone.0140703
- Author dataset and format specification: https://github.com/mnakanishi/12JFPM_SSVEP
- MOABB: https://github.com/NeuroTechX/moabb
