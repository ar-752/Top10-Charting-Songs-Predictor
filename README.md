# What Makes a Billboard Top 10 Hit?

**DATA 443 Group Project** by Hassan Adnan, Abdur Rafay, Aryan Kalia, and Mirza Baig.

## Project description

This project uses machine learning to explore whether a song that enters the Billboard Hot 100 will eventually reach the Top 10. It asks whether a song’s Spotify audio characteristics—such as danceability, energy, tempo, and valence—can predict a Top 10 result, and whether adding context about the artist, genre, and charting year improves predictions.

The analysis combines weekly Billboard chart records from 1958–2021 with Spotify audio features. It cleans and joins the data, creates a binary Top 10 outcome and features for artists’ prior songs and hits, and compares logistic regression, a decision tree, and a random forest. Model performance is evaluated with stratified cross-validation and test-set metrics, including AUC, precision, recall, and F1.

The main finding is that context improves prediction: the random forest achieved a test AUC of **0.717** using audio and context features, compared with **0.587** using audio features alone. The results suggest that charting era, genre, and an artist’s prior success are more informative than audio characteristics by themselves. The models are imperfect and identify many non-hits as potential hits, so the results should be read as predictive patterns rather than proof of what causes a song to succeed.

## Project file

- `Billboard_Top10.ipynb` — data preparation, exploratory analysis, model training, evaluation, visualizations, and conclusions.

## Requirements

- Python 3
- Jupyter Notebook, JupyterLab, or Google Colab
- `numpy`, `pandas`, `matplotlib`, and `scikit-learn`

Install the Python packages with:

```bash
pip install numpy pandas matplotlib scikit-learn
```

## Run the notebook

1. Open `Billboard_Top10.ipynb` in Jupyter or Google Colab.
2. Install the required packages if they are not already available.
3. Run the cells from top to bottom. The notebook downloads the Billboard and Spotify feature tables from the TidyTuesday GitHub repository, so an internet connection is needed.

## Data sources

- [TidyTuesday Billboard dataset (September 14, 2021)](https://github.com/rfordatascience/tidytuesday/tree/main/data/2021/2021-09-14)
- Billboard Hot 100 chart data collected by Sean Miller (Data.World); Spotify audio features sourced from the Spotify API.
