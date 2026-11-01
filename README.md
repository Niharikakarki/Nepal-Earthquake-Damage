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

# Predicting Earthquake Damage to Buildings: Nepal 2015 (Gorkha)

Analysis of the 2015 Gorkha earthquake building survey (about 762,000 buildings in 11 districts): what made buildings fail, and how well can damage be predicted from pre-earthquake building features?

## Data
Kaggle: "Earthquake Magnitude, Damage and Impact" by arashnic.
Download `csv_building_structure.csv` and `ward_vdcmun_district_name_mapping.csv` and place them in a `data/` folder (not included in this repo because of file size).

## Key findings from exploration
- 60% of surveyed buildings were in damage Grade 4 or 5; 36.2% were in Grade 5 (destruction).
- Reinforced concrete (RC) performed far better than other types: 1.6% of RC foundations reached Grade 5, versus 41.7% for mud mortar foundations.
- Cement mortar was much safer than mud mortar with the same stone or brick.
- Age, number of floors, area, and height are all linked to construction type, so they should not be read as direct causes of damage.
- District mattered most: Grade 5 ranged from 80.5% in Sindhupalchok to 8.6% in Makwanpur.

## Modeling approach
- Target: damage grade (1 to 5). Features: 23 pre-earthquake building and location columns, one-hot encoded to 60 columns.
- 80/20 train/test split, stratified by damage grade.
- Columns recorded after the earthquake were excluded to avoid data leakage.

## Results
| Model | Accuracy | Macro-F1 |
|---|---|---|
| Baseline (always Grade 5) | 0.362 | 0.106 |
| Decision tree (max_depth=8) | 0.466 | 0.365 |
| Random Forest (100 trees, max_depth=12) | 0.486 | 0.375 |
| Random Forest, class-weighted | 0.479 | 0.437 |

Class weights traded about 1 point of accuracy for about 6 points of macro-F1, and raised recall on Grades 2, 3 and 4 (Grade 2: 5% to 21%). Grades 2 and 3 remain the hardest to identify.

## What drives the predictions
District was the most important feature (about a third of total importance), followed by building materials and foundation type. Construction-related features together made up more than half. Age, floors, height and area added little once construction type was known.

![Feature importance](figures/feature_importance.png)

SHAP analysis (300 test buildings, predicting Grade 5) shows direction: being in Sindhupalchok, Nuwakot or Dolakha raised predicted risk, as did mud mortar construction. RC ground floors, cement mortar brick and bamboo/timber foundations lowered it.

![SHAP summary](figures/shap_grade5.png)

## Data notes and limitations
- Columns recorded after the earthquake (e.g. `condition_post_eq`) were excluded to avoid data leakage.
- 304 buildings with a recorded height of 99 ft were removed: 98.4% of them were Grade 5, suggesting 99 is a code for collapsed buildings rather than a real height.
- Age 999 (3,144 buildings) was treated as missing and filled with the training-set median.
- The dataset has no information on ground shaking. District probably acts as a stand-in for it, so the model reflects where this earthquake hit hardest and would not transfer to a different earthquake.
- Feature importance and SHAP describe what the model uses, not what causes damage.
- Models were compared on the same test set; SHAP was computed on a sample of 300 buildings.

## Project structure
- `Notebooks/01_eda.ipynb`: exploratory data analysis
- `Notebooks/02_modeling.ipynb`: data preparation, models, feature importance, SHAP
- `figures/`: charts used in this README

## Status
Work in progress.