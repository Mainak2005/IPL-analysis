# IPL Winner Prediction Using Machine Learning

This project predicts the potential winner of the Indian Premier League (IPL) using historical match data and machine learning techniques.

The model is trained on previous IPL seasons and uses simulation techniques to estimate each team's probability of winning the tournament.

---

## Project Overview

The goal of this project is to analyze historical IPL match data and predict the championship probability of each team for the upcoming season.

Key features of the project:

- Data preprocessing and cleaning
- Machine learning model for match prediction
- Monte Carlo simulation to estimate championship probability
- Data visualization for insights

---

## Dataset

The dataset was obtained from Kaggle and contains historical IPL match information including:

- Team 1
- Team 2
- Toss winner
- Toss decision
- Venue
- Match winner

These features are used to train the prediction model.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Bar Chart Race

---

## Machine Learning Model

A classification model is trained on historical match results to predict the winning team of a match.

Steps followed:

1. Data cleaning and preprocessing
2. Encoding categorical features
3. Training the model
4. Evaluating prediction accuracy
5. Simulating tournament outcomes

---

## Monte Carlo Simulation

To estimate the probability of each team winning the IPL:

- 1000 simulated seasons were generated
- Match winners were predicted using the trained model
- The champion for each simulated season was recorded
- Final probabilities were calculated from simulation results

---

## Visualizations

The project includes several visualizations:

- Line plot of team championship probability
- Bar chart of winning probability
- Probability race chart
- Team vs Team win probability heatmap

These visualizations help in understanding team dominance and prediction patterns.

---

## Example Output

Example predicted probabilities:

| Team | Winning Probability |
|-----|-----|
| Mumbai Indians | 25% |
| Chennai Super Kings | 22% |
| Rajasthan Royals | 18% |
| Kolkata Knight Riders | 14% |
| Royal Challengers Bangalore | 10% |

---

## How to Run the Project

1. Clone the repository
