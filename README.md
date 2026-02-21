# Formula 1 Relational Data Analysis

This project presents an exploratory data analysis of historical Formula 1 data using a multi-table relational dataset.

## Project Objective

The goal of this analysis was to explore:

- Historical dominance patterns across drivers and constructors
- The relationship between pole positions and race victories
- Pole-to-win conversion efficiency
- Country-specific performance analysis (Portugal case study)

## Dataset Structure

The dataset consists of multiple relational tables including:

- results (race results)
- races (race metadata)
- drivers (driver information)
- constructors (team information)
- circuits (circuit and country information)

These tables were merged using shared keys such as `raceId`, `driverId`, `constructorId`, and `circuitId`.

## Key Insights

- Lewis Hamilton shows one of the highest pole-to-win conversion efficiencies in modern F1, and we can also see in the graphs the 6 years of the Mercedes dominance where they won all titles between 2014 to 2020.
- Ferrari achieved significant dominance in the early 2000s during the "Schumacher era", marking one of the most successful periods in the team's history.
- Pole position strongly correlates with race victory, but does not guarantee success.
- In the Portuguese Grand Prix, when it was raced in Estoril, Williams emerged as the most successful constructor. Ayrton Senna and Nigel Mansell share the record for most wins at this location.

## Tools Used

- Python
- Pandas
- Jupyter Notebook
- Relational data merging

---

This project demonstrates the ability to work with relational datasets, perform structured merges, create analytical metrics and extract performance insights from historical sports data.
