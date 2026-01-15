# MLB Hitter–Pitcher Reach Base Probability

This project explores how pitcher tendencies and hitter profiles interact to influence
the probability that a hitter reaches base against a specific pitcher.

Using MLB Statcast pitch-level data, the analysis builds an interpretable matchup score
that is translated into a probability of reaching base.

---

## Project Motivation
Traditional baseball statistics often evaluate hitters and pitchers independently.
This project focuses on **contextual performance** — how specific hitter skill sets
match up against specific pitcher tendencies.

The goal is not to predict a single at-bat outcome, but to estimate **expected on-base
success over a meaningful sample of matchups**.

---

## Data
- Pitch-level Statcast data accessed via the `pybaseball` library
- Covers MLB regular season games
- Raw data is pulled programmatically and is not stored in this repository

---

## Approach
1. **Exploratory Data Analysis**
   - Pitch usage distributions by pitcher
   - On-base outcomes by hitter and pitch type
   - Sample size filtering for statistical reliability

2. **Feature Engineering**
   - Pitcher pitch usage rates
   - Hitter reach-base rates by pitch type
   - Weighted matchup score reflecting stylistic interactions

3. **Matchup Scoring**
   - Combines pitcher tendencies with hitter strengths
   - Produces a continuous matchup score per hitter–pitcher pair

4. **Probability Calibration**
   - Maps matchup scores to an empirical probability of reaching base
   - Designed for interpretability rather than black-box prediction

---

## Key Insights
- Pitchers with narrow pitch mixes can be disadvantaged against hitters who perform
  well against their primary offerings
- Matchup context adds meaningful signal beyond aggregate hitter or pitcher metrics
- Even modest feature sets can produce interpretable, actionable insights

---

## Tools & Technologies
- Python
- pandas
- numpy
- scikit-learn
- pybaseball
- Jupyter Notebook

---

## Repository Structure
```text
mlb-hitter-pitcher-reach-base/
│
├── data/
│ └── README.md
├── notebooks/
│ └── 01_eda_hitter_pitcher_matchups.ipynb
├── .gitignore
├── README.md
├── requirements.txt
```
## Future Work
- Incorporate count and handedness effects
- Add temporal weighting for recent performance
- Evaluate calibration against held-out seasons
- Extend to expected run value or wOBA-based outcomes
