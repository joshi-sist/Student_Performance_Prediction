# AI Coding Work

## Code Written with AI Assistance

AI assistance was used to develop the notebook's data preparation, Random Forest training, evaluation, and interactive input flow.

## Bug Found

The prediction function initially had no reusable validation for:

- A zero or negative number of total days
- Present and absent day totals that did not match total days
- Negative study hours
- An internal result other than `0` or `1`

These values could reach the model even though they are impossible or contradictory.

## Fix

```python
if total_days <= 0:
    print("Invalid total days!")
    return

if present_days + absent_days != total_days:
    print("Present days + absent days must equal total days!")
    return

if study_hours < 0 or internal_result not in [0, 1]:
    print("Invalid input!")
    return
```

The fix separates invalid input from model inference and returns before `model.predict(...)`.

## How the Bug Was Found

I traced the function's inputs to `model.predict(new_student)` and tested boundary and contradictory cases. The original flow accepted missing domain constraints.

## Re-test Evidence

| Case | Expected | Result |
|---|---|---|
| 100 total, 90 present, 10 absent | Prediction allowed | Expected PASS/FAIL model output |
| 0 total days | Rejected | Invalid total days |
| 100 total, 50 present, 40 absent | Rejected | Totals mismatch |
| Study hours -2 | Rejected | Invalid input |
| Internal result 2 | Rejected | Invalid input |

The valid case reaches prediction; four invalid cases are rejected before inference.
