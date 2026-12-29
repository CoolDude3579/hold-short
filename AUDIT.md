# Audit: why a 100% model kept missing delays

**Dhruv Srivastav**

## Summary for Maya

The old model scored 100% because it was tested on the same hours it was trained on, and it was shown reports written after each hour had ended. Neither happens in real life, so it failed as soon as it went live.

I found six problems, fixed them and trained a new model. On months it had never seen, and with alerts for no more than 30% of airport-hours, it caught:

- **68.8%** of delayed hours in July and August
- **82.1%** of delayed hours in September and October

## The original result

Running the notebook unchanged gives 100.00% accuracy, an F2 of 1.0000 and an alert share of 27.96%.

## What went wrong

### Bug 1: Tested on the training data
- **What was wrong:** The training and testing data were the same.
- **How I proved it:** I counted the rows in each set and the rows they share. All three were 14,801.
- **What harm it did:** It made the model look 100% accurate when it wasn't, so it went live and missed delays.
- **How I fixed it:** I trained the model on January to August and tested it on September and October, so the overlap is 0.

### Bug 2: Used messages sent after the hour
- **What was wrong:** The model was given messages sent after the hour it was predicting.
- **How I proved it:** I checked one case (H002609), where the message used was sent at 15:01 for the 14:00 to 15:00 hour. Then I checked every case: all 14,801 used a message sent after the hour had started.
- **What harm it did:** The message described the same hour the model was predicting, so it was being given the answer. In November those messages didn't exist yet, so it missed delays.
- **How I fixed it:** I kept only messages sent and received before the hour started, then took the latest one sent.

### Bug 3: Airport names written in two ways
- **What was wrong:** Names like `'JFK'` and `' jfk '` were read as different airports, because of capitals and extra spaces.
- **How I proved it:** I counted the unique airports. There should be 3, but there were 6, affecting 960 rows.
- **What harm it did:** The model treated them as separate airports, so it couldn't combine what it learned about each one.
- **How I fixed it:** I removed the spaces and changed all names to capitals. That gave 3 airports, with JFK at 6,372 rows.

### Bug 4: Miles and kilometres mixed together
- **What was wrong:** Some distances were in miles and some in km, in the same column.
- **How I proved it:** 4,396 rows were in km and 13,407 in miles. From July, every JFK row switched to km.
- **What harm it did:** The model read 1,000 miles and 1,609 km as 609 apart, when they are the same. It also learned about JFK mostly in miles but was used only on km.
- **How I fixed it:** I converted all km rows to miles (divided by 1.609344).

### Bug 5: Missing-value codes treated as real numbers
- **What was wrong:** When a value was missing, the system wrote a code instead: -1 for flights scheduled and -999 for delay. The model read these as real numbers.
- **How I proved it:** I checked the smallest value in each column. -1 flights is impossible, and -999 minutes would mean flights left over 16 hours early. There were 440 rows of -1 and 450 rows of -999.
- **What harm it did:** -999 made an airport look like it was running very well when there was no data, which could push the model to say "fine" and miss a delay.
- **How I fixed it:** I turned the codes into blanks (NaN), so they're skipped when working out averages. I didn't use 0, because that would mean "exactly on time".

### Bug 6: Rolling average mixed the airports
- **What was wrong:** `rolling(4)` averaged the last 4 rows of the table, which came from different airports, instead of the last 4 hours at one airport.
- **How I proved it:** I checked one EWR row by hand. Its value of -1.843 was the average of EWR, JFK, LGA and EWR, covering only 2 hours.
- **What harm it did:** It blurred the airports together. An airport in trouble could look calmer (a missed delay), and a calm one could look worse (a false alarm).
- **How I fixed it:** I grouped the data by airport, then averaged the last 4 hours instead of the last 4 rows.

## What changed after each fix

To see the effect of each fix, I kept the analyst's own type of model (nearest neighbour, K = 1) and added the fixes one at a time. Every row is trained on January to August and tested on September and October.

| Fixes so far | Alerts | Accuracy | Recall | F2 |
|---|---|---|---|---|
| None (original test) | | 1.000 | 1.000 | 1.000 |
| 1. Fair split | 367 | 0.895 | 0.564 | 0.571 |
| 2. + no late messages | 457 | 0.839 | 0.462 | 0.447 |
| 3. + airport names | 465 | 0.839 | 0.469 | 0.453 |
| 4. + all in miles | 456 | 0.842 | 0.472 | 0.457 |
| 5. + missing codes | 454 | 0.843 | 0.474 | 0.460 |
| 6. + per-airport average | 453 | 0.845 | 0.480 | 0.465 |

Fixes 1 and 2 did most of the work, and they made the score **drop**. That is the point: the old score was never real. Fixes 3 to 6 each helped by only a few hours out of 392 delays, which is small enough to be partly chance, but they are still needed for the data to be correct.

The quick checks earlier in the notebook used slightly different columns, so their numbers differ a little from this table.

Always saying "no delay" would score 87% accuracy on these months while catching nothing. That is why I report recall and F2 instead of accuracy.

## The new model

I compared two models that give each hour a risk score. In each period, the riskiest 30% of airport-hours get an alert.

| Model | Trained on | Tested on | Alert share | Recall | Precision | F2 |
|---|---|---|---|---|---|---|
| Logistic regression | Jan-Jun | Jul-Aug | 29.97% | 0.685 | 0.820 | 0.708 |
| Logistic regression | Jan-Aug | Sep-Oct | 29.99% | 0.793 | 0.343 | 0.628 |
| **Gradient boosting** | Jan-Jun | Jul-Aug | 29.97% | **0.688** | 0.823 | **0.711** |
| **Gradient boosting** | Jan-Aug | Sep-Oct | 29.99% | **0.821** | 0.355 | **0.650** |

I chose gradient boosting because it caught slightly more delays in both periods. The difference is small.

July and August look weaker partly because of the limit. There were 1,117 delayed hours but only 933 alerts allowed, so even a perfect model could not have caught more than 83.5%.

## Why Maya can trust this result

The previous model showed 100% because its training and testing data were exactly the same, so it already had the answers when it was tested. My model was tested on months it had never seen, using only information available before each hour started. Its 82% in September and October is a real detection rate, not a fake 100%, and I checked it on a second period as well.

## Where the model could still fail

- **It still misses delays:** about 18% of delayed hours in September and October, and 31% in July and August.
- **It raises false alarms:** in September and October, about 2 out of 3 alerts were for hours that were not delayed. That is the cost of using the full 30%.
- **December could overload the crews:** for the final predictions, the model alerts on 47.4% of December hours but only 12.0% of November hours. The limit holds across both months together, but not for December alone.
- **The cutoff looks ahead:** I chose the riskiest 30% after scoring the whole period. In live use those later scores would not exist yet, so the cutoff would have to come from recent weeks.
- **It has seen only one year:** it has never trained on a November or December.
- **The data could change again,** as it did when JFK switched to km in July. The notebook includes checks that stop if a late message gets in.
- **November and December are not scored:** the real outcomes are held by the reviewer.
