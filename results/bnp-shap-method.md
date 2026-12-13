# Archived BNP SHAP ranking

Source evidence for the BNP entries is transcribed in [the archived rank CSV](bnp-shap-ranks.csv). The archived audit ties the seven individual positions and two consensus positions to the original ranking heatmap. The preserved workflow ranked features within each model by descending mean absolute SHAP contribution, with minimum rank for ties. It averaged each feature's available ranks across the members of the model set and ordered the features by ascending mean rank.

| Models | BNP within-model ranks in the original heatmap | BNP's mean member rank | BNP's ordinal position in the archived consensus |
|---|---|---:|---:|
| XGBoost, LightGBM, CatBoost, and random forest | 6, 6, 5, 6 | 5.75 | 5 |
| Those four models plus logistic regression, support vector machine, and multilayer perceptron | 6, 6, 5, 6, 23, 48, 41 | 19.285714 (19.29 rounded) | 7 |

Positions 5 and 7 are positions among features after ordering the aggregation scores. The means 5.75 and 19.29 summarize BNP's member-model ranks. The rank CSV supports recalculation of BNP's means. The complete, version-matched matrix of the other features and the associated split remain unavailable, so the two ordinal positions are traceable to the archival heatmap rather than reconstructable from the BNP row alone.
