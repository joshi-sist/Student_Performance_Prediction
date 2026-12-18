# Reflection

## What AI Did Well

AI helped structure the data-preparation, training, evaluation, and prediction workflow. It also produced clear initial prompts and documentation templates. Specific requirements in prompts led to reproducible code and useful output formats.

## Where AI Failed or Needed Review

AI-generated code could accept impossible inputs and could describe results more confidently than the data supports. I found that the attendance function needed validation for non-positive totals, mismatched attendance totals, negative study hours, and invalid internal-result values. The saved model output also showed weak fail-class recall, so I did not treat 68.35% accuracy as a strong result.

## What I Learned

Prompt quality matters: context, constraints, output format, and verification steps produce better work than vague requests. Working AI code must be tested because syntax and confidence do not guarantee correctness or responsibility.

## What I Will Do Differently

- Use one function to validate inputs and keep validation testable
- Use cross-validation instead of one split for a stability estimate
- Compare Random Forest with simpler baselines
- Report per-class precision and recall
- Test more varied valid and invalid inputs
- Separate preprocessing and model training into reusable pipeline code
- Clearly label synthetic or limited test evidence
