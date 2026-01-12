# Data Directory

This directory contains the datasets used for the hate speech detection project.

## Dataset Sources

### Berkeley Dataset
- **File**: `berkeley_raw.csv`
- **Source**: [Berkeley Dataset Source]
- **Size**: ~118MB (too large for GitHub)
- **How to obtain**:
  1. Download the dataset from [source URL]
  2. Place the file in this directory

### GitHub Dataset
- **File**: `github/labeled_data.csv`
- **Source**: [GitHub Dataset Source]
- **Size**: Small enough for GitHub

## Preprocessed Data

Preprocessed versions of the datasets are stored in the `processed/` directory:
- `berkeley_processed.csv`
- `davidson_processed.csv`

## Notes
- Large data files are not tracked by git due to GitHub's file size limits
- Always keep a backup of your datasets outside the repository
- The `.gitignore` is configured to ignore raw data files
