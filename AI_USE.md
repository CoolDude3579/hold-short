# How I used AI

**Tool:** Claude (Anthropic), used as a learning partner. This was my first machine learning project.

## What Claude did

- Explained the ideas as I went: data leakage, recall, precision, F2, nearest neighbours, logistic regression and gradient boosting.
- Wrote most of the pandas and scikit-learn code, and explained what each part does.
- Pointed me to where to look for each bug and asked questions so I could work out what was wrong.
- Spotted that JFK's distances switched from miles to km in July.
- Suggested testing on two periods, and suggested gradient boosting as the final model.
- Corrected and tidied my bug notes, and drafted `README.md`, this file and the tables and limitations in `AUDIT.md`.

## What I did and checked myself

- Ran every cell on my own laptop and reproduced the original 100% result.
- Showed that the training and testing rows were identical (14,801 of 14,801).
- Worked out which message a supervisor could really have used for case H002609, and from that the rule for fixing bug 2.
- Predicted results before running the code, such as JFK having 6,372 rows after the names were fixed.
- Checked which airports went into the analyst's rolling average.
- Noticed that the test filter `month >= 9` had no upper limit, which mattered once November and December were in the table.
- Wrote the first version of all six bug notes and the answer to why Maya can trust the new model.
