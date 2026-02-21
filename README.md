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

- Clear dominance cycles exist across different Formula 1 eras.
- Pole position strongly correlates with race victory, but conversion efficiency varies by driver and constructor.
- Some drivers demonstrate exceptional pole-to-win efficiency.
- Team dominance shifts over decades, often aligned with regulatory and technological changes.
- The Portuguese Grand Prix analysis highlights location-specific performance trends.

## Tools Used

- Python
- Pandas
- Jupyter Notebook
- Relational data merging

---

This project demonstrates the ability to work with relational datasets, perform structured merges, create analytical metrics and extract performance insights from historical sports data.
