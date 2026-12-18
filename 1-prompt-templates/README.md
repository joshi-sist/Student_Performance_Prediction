# Prompt Templates

Each prompt was improved by adding context, constraints, and a measurable output. Score: 1–5 for clarity, completeness, usefulness, and reproducibility.

| # | Weak Prompt | Improved Prompt | Measured Result |
|---:|---|---|---|
| 1 | `Analyze the data.` | `Load UCI student-mat.csv. Report shape, columns, missing-value count, summary statistics, and pass/fail distribution. Add two findings relevant to model selection.` | **5/5** — The notebook reports all requested items and 395 records with 0 missing values. |
| 2 | `Make a model.` | `Create G3 >= 10 as the binary target, remove G1/G2/G3/Result from features, one-hot encode categories, use an 80/20 stratified split, and train RandomForestClassifier(random_state=42).` | **5/5** — The implementation is reproducible and the split produces 316 training and 79 test records. |
| 3 | `Check the model.` | `Evaluate the held-out test set with accuracy, classification report, and a labeled confusion-matrix heatmap. State strengths and failure cases without overstating performance.` | **5/5** — The report includes accuracy, per-class values, and a visual confusion matrix. Initial accuracy was 68.35%. |
| 4 | `Fix the code.` | `Review the attendance prediction function. Reject non-positive total days, mismatched present/absent totals, negative study hours, and internal results outside 0/1 before model inference.` | **5/5** — All four invalid categories are rejected with clear messages. |
| 5 | `Explain the project.` | `Write a 90-second, non-technical presentation. Cover problem, data, method, result, limitations, and one next step; avoid unexplained jargon.` | **5/5** — The final slide outline is concise, audience-oriented, and covers every requested section. |
