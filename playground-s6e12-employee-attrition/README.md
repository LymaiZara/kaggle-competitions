## Predicting Employee Attrition
### Kaggle Playground Series - Season 6 Episode 12

###### 1. Goal: predict the probability of employee attrition (evaluation: ROC AUC)
###### 2. Workflow:
>- checked class imbalance (~18% attrition) and set a DummyClassifier baseline
>- built a LogisticRegression pipeline (OneHotEncoder, StandardScaler) and tuned hyperparameter C
>- built a HistGradientBoostingClassifier pipeline (native categories, TargetEncoder on numerical features) and tuned it with RandomizedSearchCV
>- built an XGBClassifier pipeline on the same preprocessing
>- compared all models with a stratified 5-fold roc_auc cross validation
>- blended HistGradientBoostingClassifier and XGBClassifier predictions, with a weight chosen on out-of-fold predictions
>- evaluated the final models on a 10% hold-out set
>- submitted attrition probabilities on the test dataset
###### 3. Results:
>- LogisticRegression: ~0.831 cv roc_auc
>- HistGradientBoostingClassifier: ~0.835 cv roc_auc
>- XGBClassifier: ~0.836 cv roc_auc
>- Kaggle public score: 0.83738

###### Author: Helene Dupont
###### AI Credits: systematic review by _Claude Code Anthropic_, debugging and guidance, partial code proposals
