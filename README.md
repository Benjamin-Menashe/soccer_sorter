# Soccer Team Sorter (Streamlit)

A lightweight Streamlit web app built for weekly pickup games that partitions **21 players into 3 balanced 7-a-side teams** based on skill ratings.

## How It Works
- **Input:** Paste a newline-separated player roster (automatic numbering cleanup) and assign numeric skill ratings.
- **Optimization (`Eval_loss`):** Starts from a random 3×7 partition and runs 1,000 stochastic pairwise-swap iterations, accepting swaps that minimize the combined L2 dispersion across team **means** and team **standard deviations** (`||μ_team − μ_all||₂ + ||σ_team − σ̄||₂`).
- **Output:** Displays the 3 balanced lineups alongside each team's mean and standard deviation.

## Run Locally
```bash
pip install -r requirements.txt
streamlit run app.py
```
