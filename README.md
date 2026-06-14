# IEEE-CIS Fraud Detection:  Ensemble pipeline

An end-to-end Machine Learning pipeline developed to detect fraudulent credit card transactions in the IEEE-CIS Fraud Detection dataset. This project focuses heavily on advanced feature engineering, memory optimization, and a robust ensemble architecture designed to balance high fraud recall with minimal customer friction (low false positives).

## Business objective
Fraud prevention is a highly imbalanced classification problem. The primary goal of this project is to maximize the detection of fraudulent behavior (True Positives) while strictly controlling the False Positive rate to avoid blocking legitimate customers and causing operational bottlenecks at the call center. The model is evaluated using the **ROC-AUC** metric and business-calibrated thresholds.

---

## Architecture & feature engineering

The core success of this model lies not just in the algorithms, but in extracting the hidden "fingerprints" of fraudulent behavior through data transformation.

### 1. Time & value extraction
* **The "Cents" Trick:** Extracted the decimal values of `TransactionAmt`. Legitimate transactions often include taxes and exact cart totals (e.g., $45.23), while fraudsters manually testing limits often use round numbers (e.g., $50.00). This signal is computed at full precision: the memory-reduction step deliberately avoids `float16`, which would round the cents away.
* **The Clock:** Translated `TransactionDT` into `Hour_of_Day` and `Day_of_Week` to capture nocturnal attacks while preventing time-based data leakage.

### 2. Dimensionality reduction & feature selection
* **Toxic Column Elimination:** Conducted time-consistency checks to remove specific columns (e.g., the `V322-V339` block) that performed well in the present but failed to generalize in the future, effectively preventing overfitting on the blind test sets.
* **PCA on V-Columns:** Applied Principal Component Analysis (PCA) retaining 90% of the variance on hundreds of highly correlated V-columns to compress the dataset and speed up training without losing critical information.
* **Leakage Guard:** Dropped `TransactionID` before training. Because the ID is sequential and correlated with time, keeping it would leak the temporal ordering into the model and break generalization to the (higher-ID) blind test set.

---

## Data preprocessing

* **Memory Optimization:** Custom downcasting script that reduces the dataset memory footprint by roughly half. Floats stop at `float32` (never `float16`) to preserve the precision the cents signal and PCA depend on.
* **Encoding:**
  * `TargetEncoder` for high-cardinality categorical features, fitted out-of-fold with a `TimeSeriesSplit` (walk-forward) so each fold only learns from past rows, avoiding target leakage on time-ordered data.
  * `OneHotEncoder` for low-cardinality features.
* **Imputation:** Median imputation, which is more robust to outliers in financial datasets.

---

## Modeling strategy: The triumvirate ensemble

Traditional SMOTE was abandoned due to its tendency to distort engineered features (like synthetic fractional hours or cents). Instead, class imbalance was handled natively by the algorithms using specific penalty weights (`scale_pos_weight`, `balanced`).

The final architecture is a **Stacking Ensemble** comprising three elite gradient boosting frameworks, using a Logistic Regression as the final meta-model:

Each base model's number of boosting rounds is set by **early stopping** on a time-based validation holdout carved from the tail of the training set, so the trees are sized to the data instead of a fixed guess.

1. **XGBoost:** Hyperparameter-tuned to aggressively capture past fraud patterns.
2. **LightGBM:** Configured for depth and speed, capturing complex leaf-wise rules.
3. **CatBoost:** Acts as a stable anchor, naturally robust against overfitting.

---

## Results & performance

* **Evaluation Metric:** ROC-AUC
* **Threshold Calibration:** Maximized F1-Score to find the optimal business threshold, successfully reducing False Positives by over 90% while maintaining a high Recall rate.
* **Kaggle Leaderboard:** Achieved a solid and stable Private Score (0.884+), demonstrating strong time-consistency, generalization to future data, and zero data leakage.

---

## How to run

1. **EDA & Preprocessing:** Run `EDA.ipynb` to clean the data, apply PCA, engineer features, and export the `.parquet` files and `.pkl` transformers.
2. **Model Training:** Run `model.ipynb` to train the XGBoost, LightGBM, and CatBoost models individually, and build the final Stacking Classifier.
3. **Inference & Submission:** Run `inference_submission.ipynb` to apply the exact same pipeline to the blind Kaggle test set and generate the final `.csv` submission.

---

**Author:** Amanda Costa