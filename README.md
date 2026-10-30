# Predicting Earthquake Damage to Buildings: Nepal 2015 (Gorkha)

Analysis of the 2015 Gorkha earthquake building survey (about 762,000 buildings in 11 districts), with the goal of understanding and predicting building damage.

## Data
Kaggle: "Earthquake Magnitude, Damage and Impact" .
Download `csv_building_structure.csv` and `ward_vdcmun_district_name_mapping.csv` and place them in a `data/` folder (not included in this repo because of file size).

## Key findings so far (exploratory analysis)
- 60% of surveyed buildings were in damage Grade 4 or 5; 36.2% were in Grade 5 (destruction).
- Reinforced concrete (RC) performed far better than other types: 1.6% of RC foundations reached Grade 5, versus 41.7% for mud mortar foundations.
- Cement mortar was much safer than mud mortar with the same stone or brick.
- Age, number of floors, area, and height are all linked to construction type, so they should not be read as direct causes of damage.
- District mattered most: Grade 5 ranged from 80.5% in Sindhupalchok to 8.6% in Makwanpur.

## Project structure
- `Notebooks/01_eda.ipynb`: exploratory data analysis
- 'Notebooks/02_modeling.ipynb:modeling

## Status
Work in progress. Modeling is next.

## Data notes and limitations
- Columns recorded after the earthquake (e.g. `condition_post_eq`) were excluded to avoid data leakage.
- 304 buildings with a recorded height of 99 ft were removed: 98.4% of them were Grade 5, suggesting 99 is a code for collapsed buildings rather than a real height.
- Age 999 (3,144 buildings) was treated as missing and filled with the training-set median.

## Results so far
| Model | Accuracy | Macro-F1 |
|---|---|---|
| Baseline (always Grade 5) | 0.362 | 0.106 |
| Decision tree (max_depth=8) | 0.466 | 0.365 |

The tree predicts Grades 1, 4 and 5 reasonably but rarely identifies Grades 2 and 3 (recall about 6% and 5%).
