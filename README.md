# advanced-math-project

## Research question
How well does genome size predict the number of protein-coding sequences in a sample of 30 bacterial genomes?

## Results
The [regression graph](genome_regression.pdf) shows a positive relationship: larger genomes generally contain more protein-coding sequences. The fitted line captures this overall trend, although individual genomes can fall above or below it.

The [residual graph](genome_residuals.pdf) shows the five largest gaps between observed and predicted counts. For example, Escherichia coli has about 800 more protein-coding sequences than predicted, while Candidatus Sodalis pierantonius has about 1,450 fewer. Genome size helps estimate the count, but it does not determine it exactly.

For each additional million base pairs, the model predicts about 811 more protein-coding sequences (slope = 811.1). Genome size explains 96.6% of the variation in protein-coding sequence counts across the 30 genomes in this sample (R² = 0.966).

Project website: [Does genome size predict gene count?](https://steckaadara-ui.github.io/advanced-math-project/)

## Data source
The [dataset](Bacterial_genomes.xlsx) contains 30 bacterial genomes. For each species or strain, it lists the genome size in base pairs and the number of protein-coding sequences. The workbook cites this [Oxford Academic table](https://academic.oup.com/view-large/111099390) as its source.

## Repository structure

| File | What it contains |
|---|---|
| [Bacterial_genomes.xlsx](Bacterial_genomes.xlsx) | The dataset used in both analyses: 30 bacterial genomes, their sizes in base pairs, their protein-coding sequence counts, and a source link for each entry. |
| [bacterial_genome_analysis.ipynb](bacterial_genome_analysis.ipynb) | The Python notebook that fits the regression line, calculates the prediction errors, and generates the graphs. |
| [genome_regression.pdf](genome_regression.pdf) | A scatterplot showing the observed sequence count for each genome and the fitted regression line. |
| [genome_residuals.pdf](genome_residuals.pdf) | A bar chart showing the five genomes with the largest differences between observed and predicted counts. |
| [index.html](index.html) | The source code for the project website. |
| README.md | The research question, data source, main findings, and instructions for reproducing the analysis. |

## How to reproduce the analysis

1. Download `Bacterial_genomes.xlsx` and open `bacterial_genome_analysis.ipynb` in Google Colab.
2. Run the notebook cells in order. When prompted to upload a file, select `Bacterial_genomes.xlsx`.
3. Check the regression output: the slope should be about 811.1 protein-coding sequences per million base pairs, and R² should be about 0.966.
4. The residual chart shows where the predictions missed most. A positive residual means the genome had more protein-coding sequences than predicted; a negative residual means it had fewer.
