# Late Delivery at DataCo Global.

![Late delivery at DataCo Global: project cover](DataCo%20Cover%20Image/cover.png)

**[Presentation](DataCo_Report_Presentation/DataCo_Global_Supply_Chain_Presentation_Report.pdf)** · **[Notebook](DataCo%20Global%20Supply%20Chain%20Analysis.pdf)** · **[Dataset](https://www.kaggle.com/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis)**

This project presents key factors driving late deliveries, their financial impact, and targeted operational improvements for DataCo Global Supply Chain.

## Business context

- **Why it matters:** A delivery date is a promise. When it is missed, a company risks its customers' trust as well as its efficiency.
- **What tracking offers:** The right delivery metrics show where performance falls short, so problems can be fixed before they grow.
- **What this project examines:** Late deliveries may not affect all customers or revenue equally, so the analysis also covers who receives them and how much value is exposed.


## Executive summary

- **Late delivery is common but short.** 57.3% of shipped items arrive late, most by only one or two days.
- **The delivery promise explains almost all predictable lateness.** XGBoost predicts late orders with a test ROC-AUC of 0.773 and 88% precision. Without shipping mode and the scheduled window, ROC-AUC falls to 0.519, close to random guessing.
- **The promise breaks in three places:**
  - **First Class** is never on time.
  - **Same Day** fails for every order placed from 12:00 onwards.
  - **Second Class** misses its 2-day promise about 80% of the time.
- **Customers, regions and seasons are not the problem.** Customer segment moves the late rate by only 0.4 points, and region, month and weekday sit at noise level in the model.
- **Revenue and relationships are exposed, not margin.** Late orders carry $18.75M (57.2%) of sales, 58.5% of it in premium modes, yet earn almost the same profit per order as on-time ones. The risk lies in losing customers who chose premium mode but received orders late. 
- 
- **Three actions are recommended:**
  1. Introduce a 12:00 same-day cut-off.
  2. Redesign the First Class promise.
  3. Investigate Second and Standard Class fulfilment with better operational data.


## The key finding

![Promised and actual delivery days by shipping mode](DataCo%20Cover%20Image/promise_vs_actual.png)

- **First Class:** 1 day promised, 2 days actual, **100% late**
- **Second Class:** 2 days promised, 4 days actual, **79.8% late**
- **Same Day:** 0 days promised, 0.5 days actual, **47.9% late**
- **Standard Class:** 4 days promised, 4 days actual, **39.8% late**

**Second and Standard Class both take about four days.** Only the promise differs, so Second Class is late twice as often.

## Recommendations

1. **Introduce a 12:00 same-day cut-off** and offer next-day delivery after it.
   - **Why:** Same Day is 100% late from 12:00 midday onwards.
   - **Target outcome:** Same Day late rate falls from 48% toward 0%.
   - **New data needed:** No
2. **Redesign the First Class promise**, or fix fulfilment before selling a 1-day window.
   - **Why:** First Class is 100% late, with $5.04M of sales affected.
   - **Target outcome:** On-time rate rises from 0%.
   - **New data needed:** No
3. **Investigate Second and Standard Class** using carrier, warehouse and dispatch timestamps.
   - **Why:** $12.88M of sales sit in late orders, with no driver visible in the current data.
   - **Target outcome:** Root cause identified.
   - **New data needed:** Yes

## How the analysis was done

- **Data:** 164,572 order items from 54,854 orders, January 2015 to September 2017, after cleaning.
- **Preparation:** Columns known only after delivery were removed. The data was split 60/20/20 into train, validation and test sets, grouped by order.
- **Models:** XGBoost and LightGBM, tuned with grid search and 5-fold grouped cross-validation.
- **Model choice:** XGBoost (test ROC-AUC 0.773) and LightGBM (0.768) performed almost equally. XGBoost was selected for its slightly stronger held-out score and lower overfitting.
- **Model limits:** XGBoost misses about four in ten late orders, so it works as an early-warning tool, not a complete safety net.
- **Explanation:** SHAP, a second model without the delivery promise, and a check against raw late rates.
- **Financial impact:** Sales and profit compared for late and on-time orders.
- **Tools:** Python, Jupyter Notebook, pandas, NumPy, scikit-learn, XGBoost, LightGBM, SHAP, Matplotlib, Seaborn, PowerPoint, GitHub.
- **AI assistance:** Claude AI (Anthropic) was used to support software artefact development.

## Limitations

- **The data is probably simulated.** Exact 0% and 100% late rates are implausible in real operations, so apply the findings with caution.
- **The findings are associations, not causes.** SHAP explains the model, not why deliveries are late.
- **There is no retention data.** The effect of late delivery on repeat business could not be tested.
  

## Data source

Constante, F., Silva, F. and Pereira, A. (2019) *DataCo smart supply chain for big data analysis* [Dataset]. Available on [Kaggle](https://www.kaggle.com/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis), uploaded by shashwatwork. Originally published on Mendeley Data, V5. [doi:10.17632/8gx2fvg2k6.5](https://doi.org/10.17632/8gx2fvg2k6.5)
