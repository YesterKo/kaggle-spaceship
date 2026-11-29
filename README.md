# Spaceship Titanic - who was transported to another dimension?

**Authors:** Jon Kristof Aasmäe, Uku Oliver Ahven
Course project for LTAT.02.002 Introduction to Data Science (University of Tartu, autumn 2026).

## Motivation and goal
In the Kaggle "Spaceship Titanic" competition, a passenger ship collides with a spacetime anomaly and about half of its passengers are transported to another dimension. Using the passengers' records (home planet, cryosleep, cabin, age, spending on board), we predict who was transported, so that a rescue crew would know where to search first. The data is synthetic and comes from Kaggle.

## Files
| File | Contents |
| --- | --- |
| `IDS2026_HW07.ipynb` | Business and data understanding (CRISP-DM steps 1-2) |
| `IDS2026_HW10.ipynb` | Data preparation, modelling, evaluation and graphs (steps 3-6) |
| `train.csv`, `test.csv` | Kaggle data (download from Kaggle, see below) |

## How to repeat the analysis
1. Clone this repository.
2. Download `train.csv` and `test.csv` from https://www.kaggle.com/competitions/spaceship-titanic/data (you have to join the competition) and put them in the same folder as the notebooks.
3. Install the packages: `pip install pandas numpy scikit-learn matplotlib`
4. Open `IDS2026_HW10.ipynb` and choose **Kernel > Restart & Run All**. The split and the models use `random_state=42`, so the numbers come out the same. With other library versions, the last digit can differ slightly.
