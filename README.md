# NFL Season Simulator

**What is each NFL team's chance of making the 2026 playoffs and winning the Super Bowl?**

Final project for ADSP 31014, Statistical Models for Data Science (University of Chicago, MS in Applied Data Science).
By Misa Kasparcova.

## How it works

1. **Rate every team** in points better or worse than an average team.
2. **Simulate the rest of the season**, including the playoffs, 10,000 times.
3. **Count** how often each team makes the playoffs, reaches the Super Bowl and wins it.

I do this two ways and compare them:

| | Bayesian | Frequentist |
|---|---|---|
| Team ratings | Hierarchical model fit with MCMC in PyMC; last season informs the prior | Least squares on 2026 games only |
| Uncertainty | 95% credible intervals | 95% confidence intervals (formula and bootstrap) |
| Simulation | One season per posterior draw | Plug-in and bootstrap Monte Carlo |

## Results

Based on games through November 29, 2026 (the Bayesian model):

| Team | Make playoffs | Win Super Bowl |
|---|---|---|
| San Francisco | 99.9% | 18.3% |
| Buffalo | 100.0% | 17.3% |
| Jacksonville | 99.8% | 16.6% |
| Kansas City | 98.4% | 6.2% |
| LA Rams | 65.1% | 6.1% |

- **Interval coverage:** across 100 simulated seasons with known team strengths, each method's 95% intervals contained
  the true strength 94–95% of the time. The Bayesian intervals were narrower, partly because that model also uses 2025 games.
- **Unseen games:** on 42 held-out games the models missed the final margin by about 9 points on average. The Vegas
  spread did better, at 8.5.

## Files

| File | What it is |
|---|---|
| `NFL_Season_Simulator_Full_Project.ipynb` | The full analysis, from data to conclusions |
| `NFL_Presentation_Outline.pptx` | Presentation slides and technical appendix |
| `data/` | Saved game data and results |

## Run it

Uses Python 3.11.

```
pip install -r requirements.txt
jupyter notebook NFL_Season_Simulator_Full_Project.ipynb
```

The notebook uses the saved data by default. Set `REFRESH_DATA = True` near the top to download the latest games.

## Limitations

- The model doesn't know about injuries, trades or quarterback changes.
- Playoff tiebreakers are simplified.
- The coverage study treats the Bayesian estimates as the truth, which favors the Bayesian model.

## Data

Game data comes from [nflverse](https://github.com/nflverse), loaded with
[nflreadpy](https://github.com/nflverse/nflreadpy).
