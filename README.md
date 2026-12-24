# 🏨 Hotel Booking Data Analysis

**📌 About the Project**

The main purpose of this project is to understand hotel booking patterns, booking cancellations, customer behaviour, and room pricing.
Through this project, I explored the differences between City Hotels and Resort Hotels and identified useful insights that can help hotels understand their booking performance.

**🎯 Project Objectives**

->Understand hotel booking patterns.

->Analyse booking cancellations.

->Identify factors related to booking cancellations.

->Study customer types and market segments.

->Analyse room prices (ADR).

->Compare City Hotels and Resort Hotels.

->Identify monthly booking trends.

->Provide business insights and recommendations.

**🛠️ Tools and Technologies Used** 

->Python – For data analysis.

->Pandas – For data cleaning and data manipulation.

->NumPy – For numerical operations.

->Matplotlib – For data visualization.

->Seaborn – For data visualization.

**🔍 Project Steps**

1. Data Loading and Exploration


->Loaded the hotel booking dataset.

->Checked the number of rows and columns.

->Explored the data types and basic statistics.

3. Data Cleaning

   
->Checked and handled missing values.

->Corrected inconsistent categorical values.

->Corrected data types.

->Identified and removed duplicate records.

->Investigated unusual ADR values.

5. Feature Engineering


->Created new columns to make the analysis easier:
Total Nights
Total Guests
Full Arrival Date

7. Outlier Detection


->Used the IQR method to identify unusual values.

9. Exploratory Data Analysis (EDA)

->Performed three types of analysis:

Univariate Analysis

-->Hotel Type Distribution

-->Booking Cancellation Distribution

-->Lead Time Distribution

-->ADR Distribution

Bivariate Analysis

-->Hotel Type vs Booking Cancellation

-->Lead Time vs Booking Cancellation

-->Customer Type vs Booking Cancellation

-->Market Segment vs Booking Cancellation

-->Hotel Type vs ADR

Multivariate Analysis

-->Hotel Type and Customer Type vs Booking Cancellation

-->Lead Time and ADR vs Booking Cancellation

-->Correlation Analysis

-->Monthly Booking Trends by Hotel Type

**📊 Key Findings**

->City Hotels have more bookings than Resort Hotels.

->Most bookings were not canceled, but cancellations still represent a noticeable share.

->Canceled bookings generally have a higher median lead time.

->Transient customers show higher cancellation rates than other customer types.

->Cancellation rates vary across different market segments.

->ADR values show considerable variation and contain some extreme values.

->Booking volumes for both hotel types are highest in August in the monthly chart.

**💡 Business Recommendations**

->Improve booking confirmation and cancellation management.

->Pay closer attention to cancellation patterns among Transient customers.

->Review cancellation trends from different market segments.

->Use monthly booking trends for better seasonal planning.

->Monitor room prices and investigate unusual ADR values.

**📁 Project File**

Here is the Google Colab notebook link for this project: https://colab.research.google.com/drive/1vjhLfTdx0VU22s-8559_M4EgMxSfn83Y?usp=sharing

**📚 What I Learned**

While completing this project, I gained practical experience in:

Python programming for data analysis.

Data cleaning and preprocessing.

Handling missing values and duplicates.

Creating new columns using feature engineering.

Exploratory Data Analysis.

Creating and understanding data visualizations.

Identifying patterns and interpreting data.

Presenting findings as business insights.

Thank you for visiting my project! 😊

I am continuously learning and improving my skills in Data Analytics.
