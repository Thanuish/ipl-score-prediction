# IPL Win Predictor 🏏

A Streamlit app that predicts a team's live win probability during an IPL match, based on the current match state (score, overs, wickets, target).

## How it works

- Historical ball-by-ball data (2008-2021) is used to engineer match-state features: runs left, balls left, wickets in hand, current run rate, and required run rate.
- A logistic regression model (`pipe.pkl`) trained on this data outputs a win probability for the batting side.
- `IPL_Predictor.ipynb` covers the data cleaning and model training; `main.py` is the Streamlit front end.

## Running it

```bash
pip install -r requirements.txt
streamlit run main.py
```

Pick the batting team, bowling team, venue, and current match state (target, score, overs, wickets), and the app returns each side's win probability.

## Files

| File | Purpose |
|---|---|
| `IPL_Predictor.ipynb` | Data cleaning + model training |
| `main.py` | Streamlit app |
| `pipe.pkl` | Trained logistic regression pipeline |
| `IPL Matches 2008-2020.csv`, `dataset.csv`, `final_data.csv` | Source and processed match data |
