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
