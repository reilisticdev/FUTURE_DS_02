📊 Customer Churn Analysis & Predictive Modeling 🤖
📝 Project Overview
This project aims to identify why customers are leaving a subscription-based service and to build a predictive model that identifies at-risk customers before they churn. By combining Descriptive Analytics (Power BI) and Predictive Analytics (Python/Machine Learning), we provide a 360-degree view of customer retention.

🛠️ Phase 1: Descriptive Analytics (Power BI)
The first phase focused on visualising historical data to identify trends and key performance indicators (KPIs).

1. Data Cleaning & Transformation
DAX Measures: Created custom measures for Total Customers, Churn Rate (%), and Average User Rating.

Data Binning: Grouped Tenure into categories (e.g., 0-12 months, 1-2 years) and Support Tickets into categories to identify risk thresholds.

UI/UX Design: Implemented a dark-themed, glassmorphism-inspired dashboard for high readability.

2. Key Insights Found
Churn Rate: The baseline churn rate was identified at 17.55%.

Main Drivers: Preliminary visuals suggested that customers with low User Ratings and high Support Tickets were significantly more likely to leave.

Subscription Impact: Premium users showed different churn patterns compared to Basic users, suggesting pricing or feature-fit issues.

🐍 Phase 2: Machine Learning (Python & Scikit-Learn)
To move from "what happened" to "what will happen," I built a Random Forest Classifier to predict churn.

1. Data Preprocessing
Feature Selection: Dropped non-predictive columns like CustomerID.

Categorical Encoding: Used LabelEncoder to convert text-based data (Gender, Subscription Type, Payment Method) into numerical values for the model.

Data Splitting: Divided the dataset into a Training Set (80%) and a Testing Set (20%) to ensure unbiased evaluation.

2. Model Development & Training
Algorithm: Random Forest Classifier (100 Decision Trees).

Accuracy: The model achieved a final accuracy of 80%, meaning it correctly predicted the outcome for 4 out of 5 customers in the test set.

3. Feature Importance
Using the model's internal weights, we generated a Feature Importance Chart which scientifically proved the top drivers of churn.

Top Predictor: UserRating (High correlation with churn).

Secondary Predictor: SupportTicketsPerMonth (Indicating service friction).

📈 Phase 3: Integration & Final Predictions
The final step involved taking the "Intelligence" from the Python model and bringing it back into the business environment.

1. Risk Scoring
Instead of a simple "Yes/No," the model generated a Churn Probability Score (%) for every customer.

2. Predictive Dashboarding
I imported the AI predictions back into Power BI to create a High-Risk Action List:

Predictive Measures: Created DAX measures for Average Churn Risk % and High Risk Alert Count.

Business Value: Management can now filter for customers with a >80% risk score and intervene with targeted marketing or support.

🚀 Technical Stack
Visualisation: Microsoft Power BI (DAX, Power Query).

Programming: Python 3.x.

IDE: VS Code (Jupyter Notebooks).

Libraries: Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn.

💡 Conclusion
This project demonstrates that while historical data (Power BI) tells us the story of the past, Machine Learning (Python) provides the roadmap for the future. By achieving 80% accuracy as my first machine learning incorporated project, the business can now shift from a reactive to a proactive retention strategy.