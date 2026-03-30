# NFL MVP Predictor

## Overview
This project builds a simple predictive analytics model to estimate NFL MVP winners using historical player and team performance data. The goal is to identify which statistics are most associated with MVP selection and test whether a model trained on past seasons can rank candidates in a new season.

## Project Goal
The main objective was to:
- compile historical NFL MVP candidate data
- use player and team statistics to model MVP selection
- evaluate how well the model performs on an unseen season
- interpret which features most influence predictions

## Dataset
The dataset contains season-level observations for NFL MVP winners and top candidates from multiple seasons. Each row represents one player-season and includes:

- season
- player
- position
- team
- team wins
- passing yards
- passing touchdowns
- interceptions
- rushing yards
- rushing touchdowns
- receiving yards
- receiving touchdowns
- MVP winner label

The target variable is:

- `mvp_winner = 1` if the player won MVP
- `mvp_winner = 0` otherwise

## Tools Used
- Python
- pandas
- numpy
- matplotlib
- scikit-learn
- Jupyter Notebook

## Methodology
### 1. Data Collection
Historical MVP winners and top candidates were manually compiled into a CSV using season-level player statistics and team win totals.

### 2. Data Cleaning
Missing offensive stat values were filled with 0 where appropriate, and the dataset was prepared for modeling.

### 3. Feature Selection
The model used the following features:
- team wins
- passing yards
- passing touchdowns
- interceptions
- rushing yards
- rushing touchdowns
- receiving yards
- receiving touchdowns

### 4. Model
A logistic regression model was trained using:
- `StandardScaler` for feature scaling
- `class_weight="balanced"` to help account for the class imbalance between winners and non-winners

### 5. Evaluation
Instead of using only a random row-based split, the final project trained on past seasons and tested on the 2024 MVP candidate pool. This created a more realistic prediction setting by evaluating the model on a full unseen season.

## Results
When tested on the 2024 candidate pool, the model ranked candidates by predicted probability of winning MVP. The model captured general historical MVP patterns, especially strong quarterback passing production and team success, but it did not correctly rank Josh Allen as the top candidate.

This suggests that:
- historical box-score patterns are useful for modeling MVP outcomes
- quarterback performance and team wins are important signals
- MVP voting is influenced by factors beyond raw statistics alone, including context and narrative

## Example Outputs
The project includes:
- logistic regression coefficient analysis
- a ranked table of 2024 MVP candidate predictions
- visualizations of feature importance
