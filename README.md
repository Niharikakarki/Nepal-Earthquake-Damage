# Predicting Earthquake Damage to Buildings: Nepal 2015 (Gorkha)

Analysis of the 2015 Gorkha earthquake building survey (about 762,000 buildings in 11 districts): what made buildings fail, and how well can damage be predicted from pre-earthquake building features?

## Data
Kaggle: "Earthquake Magnitude, Damage and Impact" by arashnic.
Download `csv_building_structure.csv` and `ward_vdcmun_district_name_mapping.csv` and place them in a `data/` folder (not included in this repo because of file size).

## How to run
1. Download the data (see above) into a `data/` folder.
2. Install the libraries: `pip install -r requirements.txt`
3. Run `Notebooks/01_eda.ipynb`, then `Notebooks/02_modeling.ipynb`. The tuned forest takes several minutes to train.


## Key findings from exploration
- 60% of surveyed buildings were in damage Grade 4 or 5; 36.2% were in Grade 5 (destruction).
- Reinforced concrete (RC) performed far better than other types: 1.6% of RC foundations reached Grade 5, versus 41.7% for mud mortar foundations. Engineered RC reached Grade 5 in only 0.89% of cases, versus 11.8% for non-engineered RC.
- Cement mortar was much safer than mud mortar with the same stone or brick.
- Age, number of floors, area, and height are all linked to construction type, so they should not be read as direct causes of damage.
- District mattered most: Grade 5 ranged from 80.5% in Sindhupalchok to 8.6% in Makwanpur.

## Modeling approach
- Target: damage grade (1 to 5). Features: 23 pre-earthquake building and location columns, one-hot encoded to 60 columns.
- 80/20 train/test split, stratified by damage grade.
- Four columns recorded after the earthquake were excluded to avoid data leakage (see limitations).

## Results
| Model | Accuracy | Macro-F1 | Within 1 grade | Avg error (grades) |
|---|---|---|---|---|
| Baseline (always Grade 5) | 0.362 | 0.106 | 0.603 | 1.357 |
| Decision tree (max_depth=8) | 0.466 | 0.365 | 0.819 | 0.779 |
| Random Forest (100 trees, max_depth=12) | 0.486 | 0.375 | 0.795 | 0.796 |
| Random Forest, class-weighted | 0.479 | 0.437 | 0.836 | 0.741 |
| **Random Forest, class-weighted and tuned** | **0.505** | **0.468** | **0.842** | **0.705** |

- Damage grades are an ordered scale, so besides accuracy I report how often a prediction is within one grade of the truth, and the average size of the error.
- Class weights traded about 1 point of accuracy for about 6 points of macro-F1 and raised recall on Grades 2, 3 and 4.
- Settings (max_depth=20, min_samples_leaf=1) were chosen on a validation split taken from the training data, so the test set was used only once for the final score.
- Grades 2 and 3 remain the hardest to identify (recall 0.261 and 0.342 for the tuned model).

## What drives the predictions
District was the most important feature (about a third of total importance), followed by building materials and foundation type. Construction-related features together made up more than half. Age, floors, height and area added little once construction type was known. Feature importance and SHAP were computed on the class-weighted forest (before tuning).

![Feature importance](figures/feature_importance.png)

SHAP analysis (300 test buildings, predicting Grade 5) shows direction: being in Sindhupalchok, Nuwakot or Dolakha raised predicted risk, as did mud mortar construction. RC ground floors, cement mortar brick and bamboo/timber foundations lowered it.

![SHAP summary](figures/shap_grade5.png)

## Data notes and limitations
- Four columns recorded after the earthquake (`condition_post_eq`, `count_floors_post_eq`, `height_ft_post_eq`, `technical_solution_proposed`) were excluded. Each one nearly determines the damage grade (for example, buildings with zero floors remaining were 100% Grade 5, and "No need" for repair was 98.9% Grade 1), so using them would have been data leakage.
- 304 buildings with a recorded height of 99 ft were removed: 98.4% of them were Grade 5, suggesting 99 is a code for collapsed buildings rather than a real height.
- Age 999 (3,144 buildings) was treated as missing and filled with the training-set median.
- The dataset has no information on ground shaking. District probably acts as a stand-in for it, so the model reflects where this earthquake hit hardest and would not transfer to a different earthquake.
- Feature importance and SHAP describe what the model uses, not what causes damage.
- Several models were compared on the same test set, which can make the best one look slightly better than it would on new data.
- The tuned forest scores higher on its training data (accuracy 0.604) than on the test set (0.505), so some memorization is present; the test score is the honest estimate.
- SHAP was computed on a sample of 300 buildings.

## Project structure
- `Notebooks/01_eda.ipynb`: exploratory data analysis
- `Notebooks/02_modeling.ipynb`: data preparation, models, feature importance, SHAP, tuning
- `figures/`: charts used in this README
- `requirements.txt`: Python libraries

## Status
Completed. Possible extensions: other model families (e.g. gradient boosting), per-district analysis, adding shaking-intensity data.