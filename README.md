# 📈Customer Delivery Performance Analytics in Python

### ✅ Project Details:

**Brief about Supply Chain:**

A supply chain is the network of organizations, people, activities, information, and resources involved in moving a product or service from its origin (raw materials) to the final customer

<img width="1002" height="470" alt="Supply Chain Description" src="https://github.com/user-attachments/assets/9a380b95-3aa6-48ba-a7e9-0c81672fcad7" />

- Domain: E-commerce (Supply Chain) 
- Tools used: Excel, Jupyter Notebook
  
### ✅ Problem statement:

Our client operates a global e-commerce platform that sells sports products of various categories, including sporting goods, fitness equipment, sports gear, and many more, across multiple regions and countries. 

They stated that their actual shipping times frequently deviate from their scheduled delivery time, leading to a decline in customer trust and reduced order profitability. Thereby, they are unable to make a reliable commitment to buyers at the point of purchase.

**Analytics Objective:**

As an Analyst, I am tasked with analyzing & optimizing the company’s customer delivery performance, which will help them improve their supply chain pipeline

-	Understand the current state of their delivery performance across regions.
-	Quantify the Financial impact on the delayed orders
-	Identify the primary operations issue leading to late deliveries 
-	Built predictive models to flag high-risk orders before they are shipped

<img width="1600" height="867" alt="1" src="https://github.com/user-attachments/assets/4608ace3-ab50-4ec9-8e42-60bc341bf0fa" />

### ➡️The Approach:

1.💡**Understanding the dataset:**

-	Verifying the CSV dataset thoroughly to understand the business context 
-	Defining outlines to answer business findings
-	Organizing the dataset to achieve file integrity, adjust datatypes, and consistency

2.🔎**Data Manipulation, Cleaning, and EDA using Python:**

-	Imported the CSV dataset into Jupyter Notebook, and analyzed using df.head, df.shape, etc.
-	Dropped unnecessary data, removing nulls & duplicates.
-	Performed profitability analysis, numerical analysis, plotting charts, and heatmaps.
-	Identified major KPIs

3.✴️**Predictive Modelling using ML:**

-	Build predictive models with X and y dataset
-	Evaluated the Model to find accuracy, precision, etc., using ‘Random Forest Classifier.’
  
### ✅The Impact: Measurable results

**Major Business KPIs:**

-	Total Orders: 172765
-	Late Deliveries: 13242
-	90% Delay (days): 3.00
-	On time Delivery %: 92.34
-	Late Delivery %: 7.66
-	Total Profit: 7.5M $
-	Total Loss due to delays: 2,78,945 $

✴️**Profitability Analysis:**

<img width="617" height="540" alt="Proftb distr %" src="https://github.com/user-attachments/assets/51f4ed64-a1e2-4281-9016-409e700e79df" />

✴️**Delivery Time Analysis:**

<img width="1268" height="477" alt="Pro vs del time analysis" src="https://github.com/user-attachments/assets/4fc7baaa-e93d-48e2-b027-c3198030abfa" />

✅**The following are the key drivers of delivery delays:**

-	The Shipping Mode is one of the most significant predictors of delay.
-	Central Asia is the highest-risk region with a 94.1% delay rate, followed by Central Africa (74.5%)
-	All Customer segment has average delay % rate of 65%
-	Predictive Model Accuracy  is 73% (using Random Forest Classifier)
  
✴️**Timing and Seasonality:**

-	Months: The highest delay rates occur in February (13.9%) and November (13.1%)
-	Days of the Week: Wednesday (13.3%) and Saturday (13.2%) are the peak days for delivery delays
-	Time of Day: There is a notable surge in delay percentages during the late evening hours

Delays have a measurable negative impact on the business's bottom line, resulting in significant financial losses and fluctuations in profitability per order. According to the sources, the following data points illustrate this impact:

- Financial Loss of 278.9K $, while the Total Profit stands at 7.5M $
- The mean profit varies significantly based on number of delay days. The lowest mean profit ($18.2) occurs when there is a 2-day delay
- Interestingly, orders that are shipped one day early (-1.0 delay days) show the highest mean profit at $27.2
- However, as delays extend to 3 or 4 days, the total profit drops sharply to $26,356.4 and $31,390.4, respectively

### ✒️The Takeaway:

- Learned to execute **Supply Chain Analytics** workflow, moving from raw data to actionable business insights.
- Derived new metrics like "Delay days" and temporal features to uncover hidden patterns in shipping efficiency
- Performed 'Root Cause Analysis' to identify systemic failures by drilling down into specific high-risk regions, shipping modes, and departmental performance
-	Implemented a Random Forest classifier with 73% accuracy and 79% precision to proactively identify late delivery risks

### ➡️Conclusions:

-	Delays significantly drain revenue, with profitability reaching its lowest point during two-day delivery lags
-	"First Class" shipping is fundamentally unreliable, exhibiting a 100% delay rate across multiple high-risk regions
-	Delivery performance varies by location, with Central Asia facing the highest risk at a 94.1% delay rate
-	Supply chain pressure surges seasonally in February and November, and daily during late evening hours
-	Late deliveries follow non-random patterns based on order metadata, allowing for proactive intervention through machine learning

### Author & Contact:

👩‍💻 Author: Pragyan Saikia

📧 Email: [pragyan.saikia04@gmail.com]

