# Investigating the Met's Collection

DS3000 Final Project: Anna Bennett, Zara Ceraj

Using 500 randomly sampled artworks from the Met's public API, we predict whether a work is on display (logistic regression, coded from scratch) and what historical period it comes from (random forest).

## Where to find things

- **Model 1:** [`model-1.ipynb`](model-1.ipynb). It produces Table 1 and Figure 1.
- **Model 2:** [`RFClassifier.ipynb`](RFClassifier.ipynb). It produces Table 2 and Figure 2.
- **Data collection and cleaning:** [`proof-of-concept.ipynb`](proof-of-concept.ipynb)
- **Data:** [`met_sample.csv`](met_sample.csv)

## How to run

Install the libraries with `pip install numpy pandas matplotlib scikit-learn`. Then keep `met_sample.csv` in the same folder as the notebooks and choose **Run All**.

--- 
AI usage: Claude was used to help write some of the cleaning code, refine the visualizations, and organize the notebooks.
