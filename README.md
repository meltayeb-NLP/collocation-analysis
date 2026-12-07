# Finding Collocations: Comparing Association Measures

Which words belong together? This project extracts **collocations** (*high school, make a decision, do business*) from the one-million-word **Brown Corpus**, implements the four standard association measures from scratch, and shows how much the choice of measure changes what you find.

> *"You shall know a word by the company it keeps."* (J. R. Firth)

## What the notebook covers

1. **Why raw frequency fails**: the most frequent word pairs are grammar (*of the, in the*), not collocations
2. **Four association measures**, implemented from a 2×2 contingency table and checked against NLTK (they agree to within 10⁻¹⁵): PMI, t-score, Dunning's log-likelihood (G²) and chi-squared
3. **Comparing the measures**: what each one prefers and how far they agree
4. **Part-of-speech filtering** (adjective + noun, noun + noun), following Justeson & Katz (1995)
5. **Case study, *make* vs *do***: which nouns each verb takes, ranked by keyness
6. **Genre comparison**: characteristic collocations in news, fiction and academic prose

## Key findings

![Spearman correlation between association measures](images/measure_correlation.png)

- **The measures split into two families.** t-score and log-likelihood share 79 of their top 100 pairs, and so do PMI and chi-squared. Between the two families, the overlap is at most 5.
- **PMI ignores frequency** (ρ ≈ 0 with raw counts). Without a frequency threshold, its top results are pairs seen only once, mostly names.
- **A POS filter plus a frequency threshold turns noise into real collocations**: log-likelihood finds everyday expressions (*high school, real estate, great deal*), and PMI finds technical terms (*carbon tetrachloride, cubic centimeters*).
- ***Make* and *do* divide nouns systematically**: *make* a decision / mistake / difference / effort / sense, but *do* the work / a job / business / harm.
- **Collocations depend on genre**, and in a corpus this size a single document can produce an apparent collocation. That is a reminder to check how widely a pair is spread across documents.

## Running it

```bash
git clone https://github.com/meltayeb-NLP/collocation-analysis.git
cd collocation-analysis
pip install -r requirements.txt
jupyter notebook collocation_analysis.ipynb
```

The Brown corpus and the universal tagset are downloaded automatically by NLTK on first run.

## Tools

Python · NLTK · pandas · NumPy · SciPy · Matplotlib · Jupyter

## Author

**Mohamed Eltayeb**, NLP & AI Trainer, Linguist and Data Scientist
[GitHub](https://github.com/meltayeb-NLP) · [LinkedIn](https://www.linkedin.com/in/economicslinguisticsdatascience/)
