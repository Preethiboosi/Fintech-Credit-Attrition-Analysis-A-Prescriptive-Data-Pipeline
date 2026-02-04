# Fintech-Credit-Attrition-Analysis-A-Prescriptive-Data-Pipeline
I developed this project to solve a critical revenue challenge in the fintech sector: customer attrition. By analyzing a dataset of over 10,000 credit card users, I identified hidden patterns in user behavior and built an automated system to flag at-risk customers before they churn
**The Diagnostic Phase**:
The "Premium" Leak: Through my SQL analysis, I discovered that the highest-income segment ($120K+) had the highest churn rate at 17.33%.
Behavioral Triggers: I observed that transaction frequency (total_trans_ct) and volume (total_trans_amt) are the most significant leading indicators of a customer’s intent to leave.
The Loyalty Gap: I saw that customers with more "products" (higher relationship counts) were significantly more stable, suggesting that cross-selling is a key retention lever.
**The Solution**
Predictive Pipeline: I implemented a Random Forest Classifier that achieved 96% accuracy.
Proactive Retention: To ensure business impact, I optimized the model for 80% Recall, allowing the Growth team to catch 4 out of 5 churners before they exit.
Prescriptive Insights: I translated complex model outputs into actionable strategies, specifically recommending automated re-engagement triggers for high-income users experiencing a 30% drop in transaction velocity.
