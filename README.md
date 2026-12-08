# nba-player-performace-analysis
An exploratory data analysis of NBA player performance, scoring efficiency, and positional trends using Python, SQL, Pandas, and Matplotlib.

# NBA Player Performance Analysis | 2025–26 Season

## Project Overview

This project examines NBA player performance, scoring efficiency, positional trends, and the relationship between playing time and offensive production during the 2025–26 NBA season.

Using Python, SQL, and statistical modeling, the project transforms raw player statistics into actionable insights through data cleaning, feature engineering, exploratory data analysis, visualization, and econometric analysis.

The objective is to demonstrate how quantitative analysis can support data-driven decision-making in sports analytics and player evaluation.

## Key Findings

| Metric | Result |
|---|---:|
| Players Analyzed | 582 |
| Original Variables | 32 |
| Missing Position Values Addressed | 57 |
| Duplicate Records Identified | 0 |
| Potential Underutilized Scoring Candidates | 9 |
| Regression Sample Size | 341 |
| Pearson Correlation | 0.8573 |
| OLS R-squared | 73.5% |
| Minutes per Game Coefficient | 0.7778 |

## Technical Skills and Tools

| Tool | Application |
|---|---|
| Python | Data processing and statistical analysis |
| Pandas | Data cleaning, manipulation, and feature engineering |
| SQL / SQLite | Database management, filtering, aggregation, and ranking |
| Matplotlib | Data visualization |
| Statsmodels | OLS regression and statistical inference |
| Google Colab | Interactive development environment |
| GitHub | Version control and project documentation |

## Research Questions

1. Which NBA players demonstrate the highest scoring production?
2. Which players exhibit the greatest scoring efficiency?
3. How does shooting efficiency vary across player positions?
4. Which players demonstrate strong scoring production relative to their playing time?
5. How strongly is playing time associated with scoring production?

## Dataset

The dataset contains season-level statistics for 582 NBA players across 32 original variables.

Key variables include:

- Games played and total minutes
- Points, rebounds, and assists
- Field goal and three-point percentages
- True shooting percentage
- Effective field goal percentage
- Usage rate
- Net rating
- Player age, team, and position

## Data Cleaning and Validation

The dataset was evaluated for completeness, consistency, and duplicate records before conducting analysis.

The cleaning process included:

- Examining dataset dimensions and data types.
- Identifying missing values across all variables.
- Classifying 57 missing position values as Unknown rather than assigning unsupported positions.
- Validating the absence of duplicate records.
- Creating a separate cleaned dataset to preserve the original data.

## Feature Engineering

Additional performance metrics were created to improve player comparisons and account for differences in playing time.

| Metric | Calculation |
|---|---|
| Minutes per Game | Total Minutes / Games Played |
| Points per 36 Minutes | (Total Points / Total Minutes) × 36 |
| Rebounds per 36 Minutes | (Total Rebounds / Total Minutes) × 36 |
| Assists per 36 Minutes | (Total Assists / Total Minutes) × 36 |
| True Shooting Percentage | Original TS Proportion × 100 |

These metrics provide additional context when evaluating players with different roles and levels of playing time.

## SQL Analysis

The cleaned dataset was transferred into a SQLite database for structured analysis.

SQL was used to:

- Rank players by scoring production.
- Identify highly efficient scorers using minimum participation thresholds.
- Compare scoring production per 36 minutes.
- Aggregate shooting efficiency by player position.
- Screen for potential underutilized scoring candidates.

The analysis incorporated filtering, aggregation, sorting, conditional criteria, and calculated performance metrics.

## Exploratory Data Analysis

### 1. Leading Scorers

![Top 10 NBA Scorers](top_10_scorers.png)

Luka Doncic led the dataset with approximately 33.48 points per game, followed by Shai Gilgeous-Alexander at approximately 31.13 points per game.

### 2. Scoring Efficiency

![Most Efficient NBA Scorers](efficient_scorers.png)

Players were evaluated using true shooting percentage, incorporating field goals, three-point shots, and free throws.

Minimum thresholds for games played, total minutes, and field goal attempts were applied to reduce the influence of limited participation.

Jakob Poeltl led the qualified sample with a true shooting percentage of approximately 69.8%.

### 3. Positional Shooting Efficiency

![Shooting Efficiency by Position](position_efficiency.png)

Centers recorded the highest average player-level true shooting percentage at approximately 62.30%, compared with approximately 57.39% for guards.

These differences may reflect positional responsibilities, shot selection, and offensive roles.

### 4. Playing Time and Scoring Production

![Minutes per Game vs Points per Game](minutes_vs_points.png)

The visualization demonstrates a strong positive relationship between minutes played per game and points scored per game.

Greater dispersion at higher playing times also suggests that minutes alone do not fully explain differences in scoring production.

## Identification of Potential Underutilized Scorers

A screening analysis was conducted to identify players demonstrating strong scoring production and shooting efficiency despite comparatively limited playing time.

Nine players met the selected screening criteria:

- Coby White
- Tristan Vukcevic
- Jonas Valanciunas
- Collin Sexton
- Brice Sensabaugh
- GG Jackson
- Keldon Johnson
- Bobby Portis Jr.
- Paul Reed

These results identify candidates for further evaluation rather than establishing that individual players should necessarily receive additional playing time.

## Statistical and Econometric Analysis

### Pearson Correlation

The statistical analysis included 341 players who appeared in at least 40 games and accumulated at least 500 total minutes.

The Pearson correlation coefficient between minutes per game and points per game was **0.8573**, indicating a strong positive linear relationship.

### Ordinary Least Squares Regression

An OLS regression model was developed to estimate the relationship between playing time and scoring production.

HC3 heteroskedasticity-robust standard errors were applied to improve statistical inference under potential unequal error variance.

Estimated regression equation:

**Predicted PPG = -6.9400 + 0.7778 × MPG**

| Regression Statistic | Result |
|---|---:|
| Observations | 341 |
| R-squared | 0.735 |
| Adjusted R-squared | 0.734 |
| Minutes Coefficient | 0.7778 |
| Robust Standard Error | 0.031 |
| Z-statistic | 25.376 |
| P-value | < 0.001 |
| 95% Confidence Interval | [0.718, 0.838] |
| F-statistic | 644.0 |

### Interpretation

An additional minute of playing time per game is associated with approximately 0.78 additional points per game within the analyzed sample.

The model explains approximately 73.5% of the observed variation in points per game.

The estimated relationship is statistically significant, although the results establish association rather than causation.

## Practical Applications

The analytical framework developed in this project can support:

- Player performance evaluation
- Talent identification and scouting
- Roster and rotation analysis
- Positional benchmarking
- Identification of potential undervalued players
- Data-driven sports decision-making

The same analytical techniques are transferable to business intelligence, operational analysis, financial analysis, and performance measurement.

## Limitations

- The regression does not control for player ability, usage rate, shooting efficiency, or coaching decisions.
- Playing time may be influenced by scoring ability, creating potential endogeneity.
- Minimum participation thresholds limit the generalizability of the findings.
- Per-36-minute statistics do not guarantee equivalent production at increased playing time.
- The model has not been validated as an out-of-sample forecasting tool.
- Missing position values limit the completeness of positional comparisons.

## Future Improvements

- Develop multiple regression models incorporating additional player characteristics.
- Conduct residual diagnostics and model specification tests.
- Compare player performance across multiple NBA seasons.
- Incorporate team-level and game-level statistics.
- Develop an interactive Tableau dashboard.
- Evaluate predictive performance using out-of-sample data.

## Repository Structure

```text
nba-player-performance-analysis/
├── Nba_analysis.ipynb
├── README.md
├── requirements.txt
├── top_10_scorers.png
├── efficient_scorers.png
├── position_efficiency.png
└── minutes_vs_points.png
```

## Reproducing the Analysis

1. Clone or download this repository.
2. Install the required Python libraries:

```bash
pip install -r requirements.txt
```

3. Obtain the original dataset: `2025-26-player-season-totals.csv`.
4. Place the dataset in your working directory and update the notebook's file path if necessary.
5. Open `Nba_analysis.ipynb` using Jupyter Notebook or Google Colab.
6. Run the notebook cells sequentially.

Dataset source attribution and redistribution permissions are pending verification.

## Author

**Mukesh Bhambhani**

Bachelor of Science in Managerial Economics  
Minor in Business Administration  
Illinois State University

Google Data Analytics Professional Certificate

Interests: Data Analytics, Business Intelligence, Econometrics, Consulting, and Sports Analytics.

[GitHub Profile](https://github.com/Bha-Kesh)
