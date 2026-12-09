# Predictive Maintenance with a Fail-Safe Interlock (AI4I 2020)

I built this entirely on Kaggle from an iPhone, at zero cost.

## Problem
Unplanned machine failures are expensive. This project predicts failures from sensor data and turns those predictions into a safe control decision: normal, warning or safe shutdown.

## Data
The AI4I 2020 Predictive Maintenance Dataset (Stephan Matzka) has 10,000 machine cycles, of which about 3.4% are failures.
I excluded the individual failure-type flags (TWF, HDF, PWF, OSF, RNF) to prevent data leakage.

## Engineering logic
1. **Physics-informed features:** mechanical power, P = torque × angular speed (W), and the thermal gradient between process and air temperature (K).
2. **Model:** a Random Forest with 200 trees and balanced class weights, trained on 8,000 cycles and tested on 2,000 (a stratified 80/20 split).
3. **Safety interlock:** a 3-state hysteresis controller. It warns at a risk of 0.35, shuts down at 0.65, and resets below 0.20, which stops relay chatter on noisy risk scores.
4. **Cost-weighted threshold (my personal change):** I priced each missed fault at £5,000 and each false alarm at £250, then tested five thresholds.

## Results (2,000 test cycles, 68 real failures)
| Metric (threshold 0.35) | Value |
|---|---|
| PR-AUC | 0.856 |
| Recall | 0.794 (54/68 faults caught) |
| Precision | 0.931 (4 false alarms) |
| F1 | 0.857 |
| Interlock safe shutdowns | 37/68 faults, 2 false trips |

**Cost by threshold**
| Threshold | Caught | False alarms | Total cost |
|---|---|---|---|
| 0.15 | 58/68 | 38 | **£59,500** |
| 0.25 | 56/68 | 12 | £63,000 |
| 0.35 | 54/68 | 4 | £71,000 |
| 0.50 | 46/68 | 2 | £110,500 |
| 0.65 | 34/68 | 2 | £170,500 |

**Finding:** because a missed fault costs 20 times more than a false alarm, the cheapest threshold (0.15) is much lower than the threshold that gives the best F1 score. The right threshold is a business decision, not just a maths one.

## Debugging lesson
My first version of the cost loop printed £71,000 for every threshold. The cause was that the confusion-matrix line sat outside the loop, so the counts never updated. Moving it inside the loop fixed it. The check I took away from this: if every row of a loop's output is identical, something isn't being recalculated.

## Limitations
- I chose the threshold on the same test set I report results on, so the costs are slightly optimistic. A separate validation set would fix this.
- The costs are assumed figures, not real plant data.
- The cost was still falling at 0.15, so lower thresholds should be tested.
- This is a logic model, not certified safety software.

## Plots
![Precision-Recall curve](pr_curve.png)
![Interlock timeline](interlock_timeline.png)

## How to run
Open the notebook on Kaggle, attach the AI4I 2020 dataset, and run Cells 1 to 4 in order.