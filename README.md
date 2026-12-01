# Fraud Detection and Risk Decision System

This project explores how a financial company can catch risky activity without unnecessarily blocking or delaying legitimate customers. It uses **one risk platform with three separate models** for card payments, account access, and bank transfers.

**Project status:** Planned. The examples below show how the system could work. They are not measured results.

## The three decisions at a glance

| Model | What it predicts | Decision it supports |
| --- | --- | --- |
| **Payment Fraud** | Is this card payment likely to be fraudulent? | Approve, verify, review, or decline the payment |
| **Account Takeover** | Is this login or session linked to a compromised account? | Allow access, ask for extra verification, restrict access, or investigate |
| **ACH Transfer Risk** | Is this bank transfer likely to be returned? | Make funds available now, ask for verification, or hold the funds |

## 1. Payment Fraud Detection

**Business question:** Should we let this payment go through?

- **One record:** One payment attempt.
- **Model inputs:** Payment amount, merchant, device, recent payment attempts, and the customer’s usual spending.
- **Training outcome:** Whether the payment was confirmed as fraudulent.
- **Example:** A customer who usually spends $150 tries to pay $4,500 from a new device. Instead of declining based on the amount alone, the company could ask the customer to verify the payment.

**Goal:** Catch fraudulent payments while keeping legitimate purchases moving.

## 2. Account Takeover Detection

**Business question:** Should we let this person continue using the account?

- **One record:** One login attempt or account session.
- **Model inputs:** New device, location change, failed logins, and password resets or account changes already known at the time of the decision.
- **Training outcome:** Whether an investigation confirmed that the login or session was linked to an account takeover.
- **Example:** A login from an unfamiliar device follows several failed attempts and a password reset. The company could require an extra security check before allowing access.

**Goal:** Protect customer accounts without putting legitimate users through unnecessary security checks.

## 3. ACH Transfer Risk

**Business question:** Should we make the funds available now or wait?

- **One record:** One ACH bank transfer request.
- **Model inputs:** Transfer amount, time since the bank account was linked, available balance if known, and past transfer and return history.
- **Training outcome:** Whether the transfer was returned within a set follow-up period.
- **Example:** A customer requests a $10,000 transfer from a newly linked bank account. The company could wait before making the funds available.

**Goal:** Reduce exposure to returned transfers without unnecessarily delaying legitimate customers. **An ACH return is not always fraud.** If the goal is to detect unauthorized transfers, the model needs a separate outcome label for that.

## How historical and live data work together

| Data | What it contains | How it is used |
| --- | --- | --- |
| **Historical data** | Past payments, logins, or transfers with known outcomes | Train on earlier events and test on later events the model has not seen. |
| **Live or replayed data** | Incoming events with no outcome available at the time of scoring | Prepare the same inputs and use the trained model to estimate risk. |

The three models can share information such as customer IDs, timestamps, and device history. But they need **different records and outcomes**. A card dataset with a fraud label can support the payment fraud model. It cannot train the account takeover or ACH model without the right login or transfer records and outcome labels.

## How the system works

1. **Train:** Start with logistic regression as a simple baseline. Compare it with Random Forest or XGBoost.
2. **Score:** When a new event arrives, use only information available at that moment. Apply the same rule when preparing historical training data.
3. **Decide:** The model estimates risk. Business rules use that score to recommend an action, such as verifying a payment or holding funds.
4. **Learn:** Record confirmed outcomes for monitoring and future retraining. Keep unresolved cases separate instead of assuming they were legitimate.

## How to measure success

| Measure | What it tells you |
| --- | --- |
| **Recall** | Of all known risky events, how many did the model flag? |
| **Precision** | Of the events the model flagged, how many were actually risky? |
| **Unnecessary declines, checks, or holds** | How often would the recommended action disrupt a legitimate customer? |
| **Risky dollars flagged** | What dollar value of confirmed fraud or returned transfers did the system flag? This is not the same as losses prevented. |

Accuracy alone can be misleading. If only 1% of payments are fraudulent, a model that calls every payment legitimate is 99% accurate but catches no fraud.

## Build order

1. **Start with payment fraud.** Train a baseline on labeled card payments and compare it with a simple rule-based approach.
2. **Simulate live scoring.** Replay later payments in timestamp order. Measure how much fraud you flag and how many legitimate payments would be affected.
3. **Add account takeover and ACH risk.** Build and test each model when you have the right data and outcome labels.

## Proposed repository layout

| Folder | Purpose |
| --- | --- |
| `data/` | Dataset notes and local data files. Do not commit sensitive records. |
| `notebooks/` | Data exploration and model experiments |
| `src/features/` | Code that prepares model inputs |
| `src/models/` | Model training and evaluation |
| `src/scoring/` | Live or simulated scoring |
| `src/decisioning/` | Rules that turn risk scores into recommended actions |
| `dashboard/` | Optional view of alerts and model performance |
