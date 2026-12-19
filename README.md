# DLC Assignment 1: MLP vs classical baselines on CIC-IDS2017

Authors: Ramazan, Tomiris

## Run
    python3 -m venv .venv && . .venv/bin/activate
    pip install -r requirements.txt
    DLC_DATA_DIR=./MachineLearningCVE jupyter nbconvert --to notebook --execute --inplace DLC_Assignment1_CICIDS2017.ipynb

Put the eight CIC-IDS2017 MachineLearningCVE CSV files in `MachineLearningCVE/` (not stored in Git).
Tables and figures are written to `outputs/`.

## AI acknowledgement
Generative AI (Claude) was used to help write and comment the notebook code, run the experiments, and check and correct the report, including its wording. The authors wrote the report and reviewed the code, all results and the final decisions. The dataset was previously selected by Tomiris for their diploma.
