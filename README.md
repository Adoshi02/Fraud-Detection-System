Fraud Detection and Risk Decision System
1. Project Idea
The goal of this project is to build a simple fraud risk system for a financial company.
The system looks at customer and transaction information and helps answer three different questions:
Payment Fraud: Is this payment likely to be fraudulent?
Account Takeover: Is someone other than the real customer using the account?
Bank Transfer / ACH Risk: Is this bank transfer risky?
These are three different machine learning problems. They can use information from the same overall data platform, but each model needs its own target and relevant features.
---
2. Why This Project Is Needed
Financial companies process a large number of payments, logins, and bank transfers. It is not possible for a person to manually check every activity.
Machine learning helps the company give each activity a risk score.
The risk score can then support a business decision such as:
Approve - activity looks safe.
Verify - ask the customer for additional authentication.
Review - send the activity to a fraud analyst.
Decline / Block - activity looks very risky.
The goal is not only to catch fraud. The company also wants to avoid blocking legitimate customers.
---
3. Data Used in the Project
There are two important types of data.
Historical Data
Historical data contains activities that already happened.
For many historical records, we eventually know whether the activity was fraudulent or legitimate.
Example:
Amount	New Device	Transactions in 1 Hour	Customer Average	Fraud
$100	No	1	$120	0
$4,000	Yes	9	$150	1
This data is used to train and test the machine learning models.
Real-Time Data
Real-time data is new activity happening now.
For example, a customer may attempt a $3,000 payment from a new device.
At that moment, we do not know whether it is really fraud. The trained model uses the available features and produces a risk probability.
Example:
New transaction -> Model -> Fraud probability = 0.87 -> Decision system -> Verify / Review / Decline
Later, when the true result is known, the activity can become part of the historical dataset and may be used during future model retraining.
---
Model 1: Payment Fraud Detection
Business Question
Should the company approve, verify, review, or decline this payment?
Example
A customer normally spends around $100-$300.
A new transaction arrives:
Amount: $4,500
New device: Yes
New location: Yes
Transactions in the last 10 minutes: 8
Customer average transaction: $150
The model may return:
Fraud Risk = 91%
The decision system can use that score with business rules and thresholds to decide whether to approve, verify, review, or decline the payment.
Possible Features
Transaction amount
Transaction time
Merchant category
Device information
IP address or location
Number of recent transactions
Customer average spending
New merchant indicator
Previous failed transactions
Previous fraud or chargeback information
Target Variable
A simple target could be:
`payment_fraud = 1` - fraudulent payment
`payment_fraud = 0` - legitimate payment
Main Business Goal
Catch fraudulent payments while keeping legitimate payments moving.
Important measurements can include:
Fraud detection rate / recall
Precision
False-positive rate
Fraud dollars detected
Legitimate transactions incorrectly blocked
Approval rate
---
Model 2: Account Takeover Detection
Business Question
Is the person using the account really the customer, or has the account been compromised?
Example
A customer normally logs in from California using the same phone.
Suddenly the system sees:
New device
New country
Several failed login attempts
Password reset
New payment method added
Large transaction attempted
The model may return:
Account Takeover Risk = 94%
The company could request additional authentication, restrict activity, or send the account for investigation.
Possible Features
New device
Device fingerprint
IP address
Location change
Login time
Failed login attempts
Password reset activity
Email or phone changes
New payment methods
Unusual session activity
Login velocity
Target Variable
A simple target could be:
`account_takeover = 1` - account takeover confirmed
`account_takeover = 0` - normal customer activity
Main Business Goal
Protect customer accounts and prevent unauthorized activity without making normal customers repeatedly complete unnecessary security checks.
---
Model 3: Bank Transfer / ACH Risk
Business Question
Should the company release, verify, hold, or reject this bank transfer?
Example
A new customer links a bank account and requests a $10,000 transfer.
The system sees:
Customer account age: 5 days
Bank account recently linked
Transfer amount: $10,000
Previous ACH returns: 2
Unusual transfer velocity
The model may produce:
Transfer Risk = 82%
Instead of immediately releasing the transfer, the company may hold it or request additional verification.
Possible Features
Transfer amount
Bank account age
Customer account age
Available balance, when available
Previous bank transfers
Previous ACH returns
Transfer velocity
Account ownership information
Device information
Customer history
Target Variable
The exact target depends on the data available. Examples include:
`ach_return = 1/0`
`unauthorized_transfer = 1/0`
`transfer_fraud = 1/0`
These outcomes should not be treated as identical. The project should select one clearly defined target based on the dataset.
Main Business Goal
Reduce losses from risky or unauthorized bank transfers while allowing legitimate customers to move money with as little delay as possible.
---
4. Can All Three Models Use the Same Dataset?
They can use the same master data platform if it contains enough information, but they should not automatically use the exact same columns or target.
For example:
Model	Main Target	Main Data Needed
Payment Fraud	Payment fraud	Transaction, merchant, device, spending behavior
Account Takeover	Account compromised	Login, device, IP, authentication, account changes
ACH Risk	ACH return / transfer fraud	Bank account, transfer, return history, customer history
If a dataset only contains card transactions and a fraud label, it is suitable for the Payment Fraud model but may not be sufficient for Account Takeover or ACH Risk.
---
5. How Machine Learning Fits Into the System
The basic process is:
Historical labeled data
-> Prepare and create features
-> Train machine learning model
-> Test the model on unseen historical data
-> Deploy the trained model
-> Receive new real-time activity
-> Calculate the same types of features
-> Model produces a risk probability
-> Decision system uses the risk score plus business rules
-> Approve / Verify / Review / Decline
-> Later receive the true outcome
-> Add confirmed outcomes to historical data
-> Monitor and retrain the model when needed
---
6. Machine Learning Models
We can compare several models instead of assuming one model will always be best:
Logistic Regression
Useful as a simple and interpretable baseline.
Random Forest
Useful for learning nonlinear relationships and interactions between variables.
XGBoost or LightGBM
Strong choices for structured transaction data and useful for comparing performance against simpler models.
The final model should be selected using validation results and business impact, not accuracy alone.
---
7. Important Point About Accuracy
Fraud datasets are often imbalanced.
For example, imagine:
99,000 legitimate transactions
1,000 fraudulent transactions
A model that predicts every transaction as legitimate would have 99% accuracy but would catch zero fraud.
For this reason, we should focus on metrics such as:
Precision
Recall
F1-score
PR-AUC
False-positive rate
Fraud amount captured
False declines
---
8. Project Structure
A simple project structure can be:
`data/` - raw and prepared datasets
`notebooks/` - exploration and experiments
`src/features/` - feature engineering
`src/models/` - model training and evaluation
`src/scoring/` - real-time or simulated real-time scoring
`src/decisioning/` - business decision rules
`dashboard/` - fraud monitoring dashboard
`README.md` - project explanation
---
9. Final Project Goal
The final goal is to build one fraud risk platform with three separate risk models:
Model 1 - Payment Fraud
Is this payment fraudulent?
Model 2 - Account Takeover
Has this customer's account been compromised?
Model 3 - Bank Transfer / ACH Risk
Is this bank transfer risky?
Each model produces a risk estimate for a different business problem.
The financial company can then use these risk estimates to support decisions such as:
Approve -> Verify -> Review -> Decline / Block
The overall objective is simple:
> **Reduce fraud and financial loss while allowing legitimate customers to complete their activity with as little unnecessary friction as possible.**
