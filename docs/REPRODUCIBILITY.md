# Reproducibility and project status

## What is available in this repository

The current default branch contains:
- `submission.csv`, with columns `TripID` and `HighCarbon`.
- Two PowerPoint files: `Decarbonizing_Travel_Case_Study-1.pptx` and `Decarbonizing_Travel_Case_Study-2.pptx`. GitHub reports the same blob SHA for both paths, so they are identical copies.
- Project documentation.

## What is not currently available

The repository does not currently contain the original analysis notebook, Python source, training dataset, feature definitions, preprocessing pipeline, or dependency lock/list. Therefore, a reader cannot reproduce model training or independently verify reported model metrics from this repository alone.

## Interpreting the CSV

The CSV contains a trip identifier and a numeric `HighCarbon` field. The exact meaning of that field (for example, probability, score, or label encoding), its threshold, and the model that produced it are not documented in the tracked files. Do not interpret the values as calibrated probabilities without the original methodology.

## Checklist to make the project reproducible

- [ ] Add the original notebook or source code used to create the submission.
- [ ] Add a data dictionary describing every input feature and the target.
- [ ] Document dataset origin, licence/permission, and any privacy restrictions.
- [ ] Record preprocessing, train/validation split strategy, random seed, and leakage checks.
- [ ] Document the model, hyperparameters, evaluation metrics, and validation protocol.
- [ ] Add a dependency file with tested versions.
- [ ] Provide a small, permitted sample dataset or a script that obtains the data lawfully.
- [ ] Add a command that regenerates the submission from documented inputs.

## Responsible reporting

Only publish metrics that can be reproduced from the supplied code and data. Clearly distinguish validation results from leaderboard or external evaluation results. Never commit private travel records, credentials, or personally identifiable information.
