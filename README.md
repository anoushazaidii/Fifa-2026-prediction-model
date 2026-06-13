# FIFA World Cup 2026 Prediction System

## Overview

This project was built for a FIFA World Cup 2026 prediction competition.

The objective is to generate predictions for all 104 tournament matches, including:

* Match score
* Match winner
* Corners
* Yellow cards
* Red cards
* Knockout matchups
* Penalty shootouts

Rather than relying on manual predictions, the project combines multiple football datasets with simulation-based modeling to generate tournament-wide forecasts.

---

## Data Sources

The model combines information from multiple sources:

### Historical Results

International football matches from recent years.

### Elo Ratings

World Football Elo ratings used as a measure of team strength.

### FIFA Rankings

Official FIFA rankings and ranking points.

### Squad Market Values

National team market values collected from Transfermarkt.

### Betting Odds

World Cup outright winner odds used as an external estimate of team quality.

---

## Project Pipeline

### 1. Data Cleaning

The largest challenge in the project was data preparation.

Several datasets used different names for the same team:

* USA vs United States
* Cabo Verde vs Cape Verde
* Côte d'Ivoire vs Ivory Coast
* Iran vs IR Iran

A normalization layer was created to ensure all datasets could be merged correctly.

---

### 2. Feature Engineering

For each team, the project generates:

* Elo-based strength metrics
* FIFA ranking features
* Squad value features
* Betting market features
* Recent form statistics
* Host nation advantage

These features are combined into a unified team strength index.

---

### 3. Match Modeling

Expected goals are estimated using differences in team strength.

The model then calculates:

* Score probabilities
* Match outcome probabilities
* Likely scorelines

Additional heuristics are used to estimate:

* Corners
* Yellow cards
* Red cards

---

### 4. Tournament Simulation

Monte Carlo simulations are used to model:

* Group stage standings
* Qualification probabilities
* Knockout matchups
* Tournament progression

This allows the model to predict not only match outcomes but also who reaches each knockout round.

---

## Key takeaways

The biggest lesson from this project was that most machine learning work happens before the model itself.

The majority of development time was spent on:

* Data cleaning
* Feature engineering
* Debugging
* Validation

Modeling represented only a small portion of the total effort.

Another key takeaway was that improving data quality often produced larger gains than changing the prediction algorithm.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Monte Carlo Simulation
* Probability Modeling
* Sports Analytics

---

## Future Improvements

Potential future enhancements include:

* Match-level betting odds
* Player availability and injuries
* FIFA ranking history
* Advanced expected-goals calibration
* Tournament scenario analysis
* Backtesting against historical World Cups

