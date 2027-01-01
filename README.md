# Decarbonizing Travel Analytics

A data-analytics case study focused on identifying high-carbon travel patterns and documenting the evidence needed to make travel-related analysis reproducible.

> **Project status:** documentation and submitted artifacts are present; the original analysis source and training data are not currently included. This repository is therefore not yet a fully reproducible ML project.

## Repository contents

| Path | Description |
|---|---|
| `submission.csv` | Tabular output with `TripID` and `HighCarbon` columns. |
| `Decarbonizing_Travel_Case_Study-1.pptx` | Case-study presentation. |
| `Decarbonizing_Travel_Case_Study-2.pptx` | Identical copy of the presentation currently tracked under a second filename. |
| `docs/REPRODUCIBILITY.md` | Current artifact audit, interpretation caveats, and steps required to reproduce the analysis. |
| `CONTRIBUTING.md` | Guidelines for proposing and validating changes. |
| `SECURITY.md` | Security and responsible disclosure guidance. |

## What the project is about

Travel decarbonisation analytics can help compare travel patterns, identify trips associated with higher emissions, and support evidence-based decisions. This repository currently preserves the case-study deliverables and a tabular submission output.

## Important limitations

- The original notebook/Python implementation and training dataset are not present in the current repository.
- The meaning and generation method of the `HighCarbon` column are not yet documented. Treat it as a numeric output field, not a verified probability.
- Model architecture, feature engineering, evaluation protocol, and performance metrics cannot be independently verified from the tracked files.
- No claim of production deployment or measured emissions reduction is made here.

See **[Reproducibility and project status](docs/REPRODUCIBILITY.md)** for the detailed audit and the checklist for completing the project.

## Getting started

You can inspect the presentation files and CSV directly on GitHub. Running the original analysis is not currently possible from this repository alone. Once the original source, permitted dataset, and dependencies are restored, this section should be replaced with tested setup and execution commands.

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request. Keep changes evidence-based and include the checks you actually ran.

## Security

Please follow [SECURITY.md](SECURITY.md) when reporting a vulnerability.

## License

No licence file is currently present. Do not assume reuse or redistribution rights until a licence is added by the project owner.
