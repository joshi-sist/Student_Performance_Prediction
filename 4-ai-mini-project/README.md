# Individual AI Mini-Project

## Problem

Predict whether a student is likely to pass or fail from school and study-related information.

## Solution Workflow

1. Download the UCI Student Performance archive.
2. Load `student-mat.csv` with semicolon separation.
3. Create `Result = 1` when `G3 >= 10`; otherwise `Result = 0`.
4. Remove final-grade fields `G1`, `G2`, `G3`, and `Result` from features.
5. One-hot encode categorical variables.
6. Split data using 80% training and 20% testing with `random_state=42` and stratification.
7. Train `RandomForestClassifier(n_estimators=100, random_state=42)`.
8. Evaluate with accuracy, classification report, and confusion matrix.
9. Accept real input and return PASS or FAIL.

## Prompts Used

- `Load the UCI student-mat.csv dataset and report shape, columns, missing values, statistics, and pass/fail distribution.`
- `Create G3 >= 10 as the target, prepare features, split the data with an 80/20 stratified split, and train a reproducible Random Forest classifier.`
- `Evaluate the test set with accuracy, classification report, and labeled confusion matrix.`
- `Add input validation for total days, attendance totals, study hours, and internal results before prediction.`

## Working Implementation

- [Student_Performance_Prediction.ipynb](./Student_Performance_Prediction.ipynb)

The notebook contains the data loading, model training, evaluation, and interactive prediction workflow.

## Sample Input and Output

Saved notebook output includes an attendance example:

| Input | Saved Output |
|---|---|
| Total 100, Present 90, Absent 10, Study 4 hours, Internal pass | `FINAL PREDICTION: PASS` |
| First interactive UCI example: study time 2, failures 1, absences 20, age 14, Mother education 2, Father education 3 | `PREDICTION: PASS` |

## Testing

The saved outputs demonstrate a 395-record UCI dataset split into 316 training and 79 test records.

| Test/Result | Evidence |
|---|---|
| Initial model accuracy | 68.35% on 79 test records |
| Small 20-record experiment | 75% on a 4-record test split |
| Valid attendance input | Model receives input and produces PASS/FAIL |
| Total days 0 | Invalid total days |
| Present + absent != total | Totals mismatch |
| Negative study hours | Invalid input |
| Internal result outside 0/1 | Invalid input |

The small 20-record experiment is only a second illustrative test: its four-record test split is too small to generalize.

## Failure Observations

- The fail class had low recall in the first saved model: 23%, with only 6 of 26 fail cases recalled.
- The model accuracy is below an ideal decision-support threshold.
- Dataset size and source population limit generalization.
- A four-record test split can exaggerate performance.
- Invalid inputs must be checked before inference.

## Improvement and Re-test

**Change:** Added domain validation to the interactive attendance prediction function.

**Re-test:** A valid attendance case still reaches prediction, while four invalid boundaries are rejected before `model.predict(...)`.

**Result:** The change improves safe handling and prevents contradictory inputs. It does not materially change model accuracy because it is a guardrail, not a retraining or feature change. The original and re-tested model accuracy must not be reported as improved by this validation change.

## Responsible AI

- **Hallucinations:** The notebook performs deterministic scikit-learn inference, but AI-generated explanations can overstate confidence. All reported metrics should be checked against executed output.
- **Privacy:** Sample inputs should be fictional or properly authorized. Student records must not contain unnecessary personal identifiers.
- **Bias:** Demographic or family factors may encode social bias. Predictions must not determine grades or discipline.
- **Misuse:** This is an educational demonstration, not an admission, grading, or disciplinary decision.
- **Checks applied:** Stratified evaluation, a confusion matrix, explicit input validation, per-class review, and a limitation statement.
