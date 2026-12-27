# Presentation · Notebook · Dataset

This project presents the key factors driving late deliveries, their financial impact, and targeted operational improvements for DataCo Global Supply Chain.

Business context

Supply chain companies must monitor delivery performance closely to protect customer satisfaction, manage resources efficiently and stay competitive. By tracking the delivery process and analysing the right metrics, a company can see where it falls short, identify areas to improve and act before problems grow. Late deliveries may not affect all customers or revenue equally, so this project also examines who receives them and how much value is exposed.


## Executive summary

- **Late delivery is common but short.** 57.3% of shipped items arrive late, most by only one or two days.
- **The delivery promise explains almost all predictable lateness.** XGBoost predicts late orders with a test ROC-AUC of 0.773 and 88% precision. Without shipping mode and the scheduled window, ROC-AUC falls to 0.519, close to random guessing.
- **The promise breaks in three places:**
  - **First Class** is never on time.
  - **Same Day** fails for every order placed from 12:00 onwards.
  - **Second Class** misses its 2-day promise about 80% of the time.
- **Customers, regions and seasons are not the problem.** Customer segment moves the late rate by only 0.4 points, and region, month and weekday sit at noise level in the model.
- **Revenue and relationships are exposed, not margin.** Late orders carry $18.75M (57.2%) of sales, 58.5% of it in premium modes, yet earn almost the same profit per order as on-time ones.
- 
- **Three actions are recommended:**
  1. Introduce a 12:00 same-day cut-off.
  2. Redesign the First Class promise.
  3. Investigate Second and Standard Class fulfilment with better operational data.


Key findings:

Promised and actual delivery days by shipping mode. First Class: 1 promised, 2 actual, 100% late. Second Class: 2 promised, 4 actual, 79.8% late. Same Day: 0 promised, 0.5 actual, 47.9% late. Standard Class: 4 promised, 4 actual, 39.8% late.

Second and Standard Class both take about four days. Only the promise differs, so Second Class is late twice as often.

Recommendations
Priority	Action	Why	Target outcome	New data needed?
1	Introduce a 12:00 same-day cut-off and offer next-day delivery after it	Same Day is 100% late from 12:00	Same Day late rate falls from 48% toward 0%	No
2	Redesign the First Class promise, or fix fulfilment before selling a 1-day window	100% late, with $5.04M of sales affected	On-time rate rises from 0%	No
3	Investigate Second and Standard Class using carrier, warehouse and dispatch timestamps	$12.88M of sales on late orders, with no driver visible in the current data	Root cause identified	Yes


XGBoost (test ROC-AUC 0.773) and LightGBM (0.768) performed almost equally. XGBoost was selected for its slightly stronger held-out score and lower overfitting. It misses about four in ten late orders, so it works as an early-warning tool, not a complete safety net.

Tools: Python, pandas, scikit-learn, XGBoost, LightGBM, SHAP, Matplotlib, Seaborn

Limitations
The data is probably simulated. Exact 0% and 100% late rates are implausible in real operations, so apply the findings with caution.
The findings are associations, not causes. SHAP explains the model, not why deliveries are late.
There is no retention data. The effect of late delivery on repeat business could not be tested.
