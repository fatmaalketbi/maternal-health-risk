# maternal-health-risk
Data exploration and analysis of maternal health measurements and pregnancy risk levels in R

This is a personal project that I did outside of uni coursework to apply and strengthen what I learned in the course (Data exploration and analysis (STAT240)) at United Arab Emirates University (UAEU). I worked on everything from finding the dataset, cleaning it, applying statistical methods, to findings.

# Question:
What health measurements are most strongly linked to risk levels?

# Data set:
I used the maternal health risk dataset from UCI, the data has been collected from different hospitals, clinics, and communities in Bangladesh, through IoT based risk monitoring system. There are 6 numerical features in this dataset (Age (measured in years), SystolicBP (peak level of pressure, measured in mmHg), DiastolicBP(lowest value of pressure, measured in mmHg), BS (Blood sugar, measured in mmol/L), BodyTemp (Body temperature, measured in Fahrenheit), HeartRate (resting heart rate, measured in bpm)), 1014 instances (though UCI mentioned it is 1013) that was then cleaned and went down to 451 rows, and one target categorical variable (risk level). 

Link to dataset: https://archive.ics.uci.edu/dataset/863/maternal+health+risk

# Findings:
After applying the tools and methods to the dataset, I found that Blood Sugar shows the highest link with risk level, then comes Systolic Blood pressure, both with moderate correlation, then comes body temperature. The other factors show weak correlation. There is no strong correlation to risk level with any measurement, and all correlations are positive.

# view the report:
https://fatmaalketbi.github.io/maternal-health-risk/RiskLevel.html
