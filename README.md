# Heart Failure: Probabilistic Analysis

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Cod4Nitish/heart-failure-probabilistic-analysis/blob/main/heart_failure_probabilistic_analysis.ipynb)

A coursework notebook (Machine Learning / AI) that applies probability and statistical estimation to a heart-failure clinical dataset.

## What it covers

- Dataset structure and statistical summary
- Marginal, joint and conditional probability of the death event (for example, death given age > 60)
- Maximum Likelihood Estimation of risk
- KL divergence between an assumed distribution and the observed data
- Short written answers on Markov models, Hidden Markov Models and generative AI in healthcare
- Visualisations: age distribution, death-event counts, serum creatinine vs death, age vs serum creatinine

## Dataset

[Heart Failure Clinical Data](https://www.kaggle.com/datasets/andrewmvd/heart-failure-clinical-data) on Kaggle (`andrewmvd/heart-failure-clinical-data`, file `heart_failure_clinical_records_dataset.csv`). It is a public, anonymised dataset of 299 patients. No data is stored in this repo; the notebook downloads it at run time.

## How to run

- **Colab:** click the badge above and run all cells.
- **Locally:**
  ```bash
  pip install pandas numpy matplotlib seaborn kagglehub
  jupyter notebook heart_failure_probabilistic_analysis.ipynb
  ```
  `kagglehub` may ask for Kaggle credentials; set them in your own environment, never in the notebook.

Note: some notebook comments are in Hinglish.

## License

MIT
