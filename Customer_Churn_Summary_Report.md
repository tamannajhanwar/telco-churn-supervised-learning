# Customer Churn Prediction -- Summary Report

## Business Problem and Dataset

Customer churn occurs when subscribers discontinue a telecom service. It
reduces recurring revenue and increases customer-acquisition costs. This
project predicts customers likely to leave so the retention team can
contact them with suitable offers and support.

The Telco Customer Churn dataset contains **7,043 records and 21
original columns**, covering customer details, tenure, services,
contract and payment types, charges, and the target `Churn`. It has
5,174 non-churn customers (73.46%) and 1,869 churn customers (26.54%),
showing class imbalance.

## Preprocessing and Class Imbalance

The unique `customerID` column was removed. Blank `TotalCharges` values
were converted to missing values; 11 missing entries were filled with
the median. Feature engineering created tenure groups, a count of six
add-on services (`num_services`), and an `AutoPay` indicator. Binary
columns were numerically mapped, tenure groups ordinally encoded, and
`InternetService`, `Contract`, and `PaymentMethod` one-hot encoded.

The data was split into 80% training and 20% testing sets using
stratification. `StandardScaler` was fitted on training data and applied
to test data for selected numerical features. **SMOTE was applied only
to the training set**, balancing its classes from 4,139 non-churn and
1,495 churn records to 4,139 each. The test set remained unchanged for
evaluation.

## Recommended Model

I recommend **Gaussian Naive Bayes** because identifying potential
churners is the main priority. It achieved **78.61% churn recall, 61.25%
F1-score, and 82.17% ROC-AUC**, with 73.60% accuracy and 50.17%
precision. It had the highest recall, F1-score, and ROC-AUC among KNN,
Naive Bayes, SVM, and Decision Tree. SVM had higher accuracy (77.00%)
but lower recall (66.58%). Missing a departing customer can mean losing
future revenue, so recall matters. Naive Bayes' feature-independence
assumption is not fully satisfied here; its performance should be
monitored after deployment.

## Three Main Churn Signals and Actions

1.  **Month-to-month contracts:** The strongest Decision Tree feature
    (importance: 0.4456). Its churn rate was 42.71%, versus 11.27% for
    one-year and 2.83% for two-year contracts. Offer long-term plan
    upgrades, renewal benefits, or loyalty discounts.
2.  **Short tenure:** Customers in their first 12 months had a 47.44%
    churn rate, versus 9.51% for customers with 49--72 months of tenure.
    Improve onboarding, conduct early check-ins, and resolve service
    issues quickly.
3.  **Higher monthly charges:** `MonthlyCharges` was among the top five
    Decision Tree features (importance: 0.0662), and EDA identified
    higher bills as a risk pattern. Review bills and offer appropriately
    priced plans or bundles.

## Next Steps

Collect more data on complaints, network quality, outages, support
interactions, offer responses, and cancellation reasons. Test
probability thresholds and measure the costs of false positives and
false negatives. Deep learning is not the immediate priority for this
structured dataset; consider it if much larger, richer data becomes
available. Finally, build a scheduled or real-time scoring API to rank
customers by churn probability and connect it to the customer-management
system. Prioritize high-risk customers for calls and contact other
flagged subscribers through SMS, WhatsApp, or in-app messages to manage
limited call capacity.
