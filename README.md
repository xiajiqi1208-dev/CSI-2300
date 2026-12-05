# Mini Data-Analysis Project: Canadian Wildfires

This repository contains my Mini Data-Analysis project for CSI 2300. It uses the `wildfire` data set from the `diversedata` package to explore whether temperature is related to relative humidity at wildfire reports, and whether that relationship differs across fuel types.

## Files and folders

- `MiniDataAnalysis1-selected/MiniDataAnalysis1.qmd` / `.md`: Deliverable 1 (choosing the data set, research questions, missing data, tidying)
- `mini-data-analysis-deliverable-2.qmd` / `.md`: Deliverable 2 (summary tables, plots, linear model, reading and writing data)
- `mini-data-analysis-deliverable-2_files/`: figures generated when rendering Deliverable 2
- `output/`: files created by Deliverable 2 (`fuel_summary.csv` and `humidity_model.rds`)
- `README.md`: this file

## How to use this repository

Clone the repository and open it as an RStudio project. Install `tidyverse`, `moderndive`, `here`, and `diversedata` (with `pak::pak("diverse-data-hub/diversedata")`), then render each `.qmd` file. Rendering Deliverable 2 recreates everything in the `output` folder.

## Generative AI Statement

Generative AI (Grok, and Claude by Anthropic) was used to help me complete this assignment in the following ways.

1. I used Grok to look up how to use the `moderndive2` functions from earlier in the course.

2. I used Claude to explain the approach for each task and which functions apply (for example `group_by()` with `summarise()`, `after_stat(prop)` for proportions, `facet_wrap()`, `lm()`, `get_regression_table()`, `here()`, and `saveRDS()`/`readRDS()`).

3. I used Claude to review my draft of Deliverable 2. It pointed out that my secondary-question discussion mentioned an interaction model that I did not fit in Task 3.2, that saying the simple regression shows "how strong" the relationship is was inaccurate, that `geom_smooth()` printed a formula message in the rendered output, and that my file name contained a space before `.qmd`.

4. I used Claude to help organize the repository: it moved my Deliverable 2 file into the project folder, removed the space from its file name, created the `output` folder, corrected the file paths in the README's file list, added the `author` field to the Deliverable 2 YAML header, and added `.DS_Store` to `.gitignore`. It also explained how to remove relic files with `git rm --cached`, commit, push, and tag a release, and checked my `git status` before committing.

5. Claude drafted the wording of this statement based on my description of how I used Generative AI.
