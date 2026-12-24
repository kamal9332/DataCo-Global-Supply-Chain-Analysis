# DataCo-Global-Supply-Chain-Analysis
This report aims to present key factors driving late deliveries, their financial impact, and targeted operational improvements for DataCoGlobal Supply Chain. Kamal Hassan

1.1 Business context
Supply chain companies must monitor delivery performance closely to protect customer satisfaction, use resources efficiently and stay competitive. By tracking the delivery process and analysing the right metrics, a company can see where it falls short, identify areas to improve and act before problems grow. Late deliveries may not affect all customers or all revenue equally, so this project also examines who receives what and how much value is exposed.


Project Findings 

Late deliveries at DataCo are a broken-promise problem, not a speed or customer problem. Lateness follows the delivery window sold with each shipping mode. It leaves profit per order untouched, but 57% of sales, and the customer relationships behind them, sit in orders that arrived late. Two of the three recommended fixes need no new data.
Executive summary
1.	Late delivery is common but short. 57.3% of shipped items arrive late, most by only one or two days.
2.	The scheduled-delivery-promise explains almost all predictable lateness. XGBoost predicts late orders with a test ROC-AUC of 0.773 and 88% precision. Without shipping mode and the scheduled window, ROC-AUC falls to 0.519, close to random guessing.
3.	The promise breaks in three places. First Class is never on time, Same Day fails for every order placed after 12:00 midday, and Second Class misses its 2-day promise about 80% of the time.
4.	Customers, regions and seasons are not the problem. Customer segment moves the late rate by only 0.4 points, and region, month and weekday sit at noise level in the model.
5.	Revenue and relationships are exposed, not margin. Late orders carry $18.75M (57.3%) of sales, 58.5% of it in premium modes, yet earn almost the same profit per order as on-time ones.
6.	Three actions are recommended. Introduce a 12:00 same-day cut-off, redesign the First Class promise, and investigate Second and Standard Class fulfilment with better operational data.
