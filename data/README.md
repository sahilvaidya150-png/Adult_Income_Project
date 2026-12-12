# Dataset

## Source

The project is based on the [UCI Adult dataset](https://archive.ics.uci.edu/dataset/2/adult), which contains census-derived demographic and employment information and a binary income target.

## Repository artifact

The notebooks use `data/clean_income_data.csv`. It is a preprocessed derivative, not an untouched UCI download. The repository's earlier cleaning notebook shows that `?` markers in work class, occupation, and native country were replaced with each column's mode before this CSV was written. Those original unknown values and their counts cannot be recovered from the available derivative. Income labels were also renamed from the source convention.

The original CSV was moved from the legacy uppercase `Data/` directory to the requested lowercase `data/` directory without changing its contents. This avoids case-sensitive path issues on Linux and macOS. The notebooks locate it relative to the project root and do not require a machine-specific path. No new copy of the dataset was added. A second byte-identical copy remains at `src/clean_income_data.csv`.

## Reproducibility and redistribution

The analysis reports the dimensions, nulls, unknown markers, and duplicate rows that are observable in the checked-in file; it does not present them as raw-UCI statistics. Consult the UCI page for dataset documentation, citation, and usage terms. The repository does not download the source files automatically or add another raw dataset copy.
