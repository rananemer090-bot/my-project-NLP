# Rupert: Football Referee Decision Analysis

CS 463 Natural Language Processing - Final Project
Rana Nemer Alharbi (4451912) - Taibah University

Rupert checks a referee's decision. You give it a video clip (or a short description) of an incident and the referee's decision (English or Arabic), and it says if the decision is correct, if it is wrong and what it should have been, or if there is not enough information. It covers Law 11 (Offside) and Law 12 (Fouls and Misconduct).

## How to run
Open `Rupert_Final_Project (5).ipynb` in Google Colab and click Runtime > Run all. The notebook downloads the data, trains the models, tests the rules and opens a demo at the end.

## Data
Real live text commentary from SoccerNet-Caption (Mkhallati et al., 2023), in the version shared with MatchTime (Rao et al., 2024) on Hugging Face: `im1-23/MatchTime` (license CC BY-SA 4.0). The notebook downloads it automatically.
- 10,395 different comments from 471 games
- 640 comments labelled with keyword patterns into 5 types: offside, handball, holding, tripping, tackle
- split by game: 453 train / 89 validation / 98 test
- the keywords are replaced by `[MASK]` so the models must use the rest of the sentence
- the labelled data is in `incidents_real.csv` (the notebook also creates it again when it runs)

## Main results (test games, masked text)
| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Majority class | 0.551 | 0.110 | 0.200 | 0.142 |
| TF-IDF + Logistic Regression | 0.990 | 0.990 | 0.996 | 0.993 |
| BiGRU (PyTorch) | 0.969 | 0.959 | 0.989 | 0.972 |

Rules on the 96 test comments with a decision in the text: 95 "not enough information", 1 marked wrong (a mistake of the decision rules). Real commentary reports the decision but not the facts the law needs.

## Files
- `Rupert_Final_Project (5).ipynb` - all the code (data, models, rules, video and demo)
- `incidents_real.csv` - the labelled data (640 comments: game, split, label, text, masked text)
- `README.md` - this file
