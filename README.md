# Telecom Retention Campaign: Who Responds, Who Stays Anyway, Who Needs an Offer

Predicting which telecom customers should receive a retention offer, which offer to send, and whether the campaign pays for itself, using uplift modeling and profit-based targeting.

## The business problem

Telecom companies give discounts, bonus data and contract credits to keep customers from leaving. Most customers don't change their behavior because of the offer:

- **Sure things** stay anyway, so the offer is wasted money.
- **Lost causes** leave regardless, so the offer is wasted money.
- **Sleeping dogs** are more likely to leave if contacted.
- **Persuadables** stay *because of* the offer. Only these are worth paying for.

This project finds the persuadables, picks the best offer for each, and measures the result in incremental retention, uplift and cost per retained customer.

## Important: what is real and what is simulated

| Part | Source |
|---|---|
| Customers, features, churn labels | **Real**: IBM Telco Customer Churn (7,043 customers) |
| Churn probability model | Trained on the real churn labels |
| Randomized campaign experiment (control + 3 offers) | **Simulated** |
| Who responds to each offer (hidden effect rules) | **Simulated, my assumptions** |
| "Previous offers", "previous discounts", "historical acceptance rate" | **Simulated** (the dataset does not contain them) |
| Offer costs and customer value | **Assumptions** (see below) |

Public telecom data with randomized retention offers is not available, so the campaign layer is simulated on top of real customers. The results show that the **method works** and that the pipeline is sound. They are **not evidence of real-world campaign performance**. The hidden simulated truth is used only to grade the models, never to train them. If you have real campaign logs (who got which offer and who stayed), the simulation step is the only part you would replace.

## How it mirrors an industry workflow

1. Split customers into a **pilot group** (where the experiment runs and models train) and a **scoring group** (never seen, used for the backtest).
2. Run a **randomized pilot**: a control group plus three offers.
3. Train **uplift models** on the pilot to estimate each customer's change in retention from each offer.
4. Choose, per customer, the offer with the highest **expected profit** (uplift × customer value − offer cost), and contact only customers with positive expected profit.
5. **Backtest** on unseen customers against no campaign, a blanket campaign and a churn-risk list.

## Project structure

```
telecom-retention-uplift/
├── README.md
├── requirements.txt
├── step1_data.py              # download real data, clean, split pilot / scoring
├── step2_features_churn.py    # features + churn probability (LR and XGBoost)
├── step3_simulate_pilot.py    # simulated randomized experiment, hidden truth
├── step4_uplift_models.py     # compare uplift models and baselines
├── step5_policy.py            # profit-based targeting and offer choice
└── step6_backtest.py          # backtest on unseen customers
```

## Models

| Model | Used for |
|---|---|
| Logistic Regression | Churn probability; T-learner uplift; "response model" baseline |
| XGBoost | Churn probability; T-learner and X-learner uplift |
| Uplift modeling (T-learner, X-learner) | Per-customer change in retention from each offer |
| Causal Forest (econml) | Uplift estimation in Step 4 |

## Assumptions used for money

| Item | Value |
|---|---|
| Contact cost | $1 per customer contacted |
| Discount | 15% off for 6 months (paid only if the customer stays) |
| Bonus data | $18 (paid only if the customer stays) |
| Contract upgrade | $60 loyalty credit (paid only if the customer stays) |
| Value of a retained customer | 35% of 12 months of monthly charges |

## Results

### Churn model (Step 2, 5-fold cross-validation on the pilot)

| Model | AUC | Top-10% lift |
|---|---|---|
| Logistic Regression | 0.844 | 2.87x |
| XGBoost | 0.844 | 2.83x |

Churn is concentrated in month-to-month, new and fiber customers. About half of customers have a churn rate near 6% and do not need an offer.

### Uplift models (Step 4, true uplift of the top 20% of customers picked, average over 3 offers)

| Strategy | True uplift (retention pts) |
|---|---|
| Random | 1.6 |
| "Response model" (who stays after an offer) | -5.0 |
| Churn-risk ranking | 9.3 |
| Uplift T-learner (Logistic Regression) | 10.0 |
| Uplift T-learner (XGBoost) | 10.2 |
| Uplift X-learner (XGBoost) | 10.4 |
| Causal Forest | 10.4 |

Targeting the customers most likely to stay after an offer is worse than random, because it picks sure things. Uplift models beat churn-risk ranking, but by a small margin in this simulation.

### Policy on the pilot (Step 5, true incremental profit, 1,000 customers contacted)

| Policy | Profit |
|---|---|
| Uplift model, best offer per customer | $18,647 |
| Churn-risk list, discount to all | $5,182 |
| Random customers, random offer | -$25,784 |
| Oracle (knows the hidden truth) | $40,010 |

### Backtest on 2,818 unseen customers (Step 6, realized outcomes)

| Plan | Contacted | Extra customers retained | Cost | Net profit | Cost per extra retained | ROI |
|---|---|---|---|---|---|---|
| No campaign | 0 | 0 | $0 | $0 | n/a | n/a |
| Blanket discount | 2,818 | 22 | $121,569 | -$99,662 | $5,526 | -0.8 |
| Churn-risk list, discount | 743 | 94 | $27,646 | $4,103 | $294 | 0.1 |
| **Uplift policy** | **743** | 74 | **$14,221** | **$14,367** | **$192** | **1.0** |

- 95% bootstrap interval for uplift policy profit: $8,125 to $20,908.
- Uplift policy minus churn-risk list: $2,795 to $18,488 (above zero).
- Among the 743 contacted customers, retention rose from **47.8% without an offer to 57.7% with one**. The model expected 62.5%, so it was optimistic.
- Offer mix: bonus data 67%, discount 18%, contract upgrade 15%.

## Key takeaways

1. Blanket campaigns lose money: offers given to customers who would have stayed cost more than the retention is worth.
2. Uplift targeting turns the same budget into profit by excluding sure things and sleeping dogs.
3. The churn-risk list saves more customers but pays about 50% more per saved customer.
4. Bonus data is the most common recommended offer, partly because it is the cheapest. This depends on the cost assumptions above.

## Limitations

- All campaign outcomes are simulated, so the profit figures are not real-world evidence.
- The uplift advantage over churn-risk targeting is modest, and part of it follows from how the simulation was built.
- Observed-outcome metrics (Qini, uplift by decile) are noisy with about 2,000 customers per offer comparison.
- The X-learner overestimates profit when many customers are scored. Apply a margin before contacting.
- The contact rule (profit margin and cap) was tuned using the hidden truth on the pilot. A real team would tune it from experiment data, for example with inverse-propensity weighting.
- A real holdout needs to be large. In the holdout check on the backtest, 164 customers gave an interval of ±8.7 points, which is too wide to conclude anything.
- The "lost causes" label is unreliable and should not be acted on.

## Next steps

- Validate the same pipeline on the **Orange Belgium churn uplift dataset**, a real telecom campaign with treated and control customers (OpenML id 45580).
- Replace the simulated experiment with real campaign logs.
- Measure policy value from experiment data using inverse-propensity weighting instead of the hidden truth.

## Data source

Customer data: IBM Telco Customer Churn sample dataset, downloaded by `step1_data.py` from the public IBM repository on GitHub.
