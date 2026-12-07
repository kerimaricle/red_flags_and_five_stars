# Red Flags & Five Stars: What Dark Romance Reviews Reveal About Reader Ratings

Author: Keri Maricle

## Overview

This project examines whether themes from dark romance book reviews can be used to predict star ratings. This involved a two-step process:

1.  **Unsupervised machine learning (Python):** Latent Dirichlet Allocation (LDA) to identify latent topics in the review text.
2.  **Statistical modeling (R):** An ordinal logistic regression to test whether topics predicted star ratings.

The full write-up for this work is in `KM_RFFSproject_writeup.md` (rendered as `KM_RFFSproject_writeup.html`)

## Data

Reviews come from the UCSD Goodreads Book Graph (romance subset) by Wan & McAuley (2018) and Wan et al. (2019). Since "dark romance" was not a Goodreads genre, reader's shelf tags were used to isolate books belonging to this genre instead.

The raw files from UCSD are too large to include, so running the Python script will import them to a local `data/` folder. Analyses can be run from there.

As a validity check, the final analysis set should be 71,687 English reviews across 4,378 books.

## Project Structure

- `KM_RFFSproject_python_ipynb`: Data download, cleaning, LDA, and CSV exports. Also rendered as `html`.
- `KM_RFFSproject_r_script.qmd`: Descriptive statistics, ordinal regression, figures, and tables. Also rendered as `html`.
- `KM_RFFSproject_writeup.md`: Written report of entire project. Also rendered as `html`.
- `data/`: CSV files from Python script and raw data imported from UCSD database
- `output/`: Figures and tables created by R script

## How to Run

Run the Python notebook first, then the R script.

**1. Python Notebook** (`KM_RFFSproject_python.ipynb`)

- Install the requirements: pip install numpy pandas scikit-learn langdetect
- Run the cells in order from Step 1 to 10.

**2. R script** (`KM_RFFSproject_r_script.qmd`)

- Install the R packages: install.packages(c("tidyverse", "knitr", "ordinal", "gt", "ggtext", "webshot2"))

- Open the project folder as the working directory, then run the script from top to bottom.
