# Ex.No: 05  IMPLEMENTATION OF TIME SERIES ANALYSIS AND DECOMPOSITION
### Date: 5/12/26
### AIM:
To Illustrates how to perform time series analysis and decomposition on the monthly average temperature of a city/country and for airline passengers.

### ALGORITHM:
1. Import the required packages like pandas and numpy
2. Read the data using the pandas
3. Perform the decomposition process for the required data.
4. Plot the data according to need, either seasonal_decomposition or trend plot.
5. Display the overall results.

### PROGRAM:

```

​
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from statsmodels.tsa.seasonal import seasonal_decompose
​
# 1. Read the dataset
data = pd.read_csv("climate.csv", sep=r'\s+')
​
# Convert date column
data['date(X)'] = pd.to_datetime(
    data['date(X)'], format='%d-%m-%Y'
)
​
# Set date as index
data.set_index('date(X)', inplace=True)
​
# Convert temperature into numeric format
data['meantemp(Y)'] = pd.to_numeric(data['meantemp(Y)'])
​
# --------------------------------
# FIRST FIVE ROWS
# --------------------------------
​
print("FIRST FIVE ROWS:")
print(data.head())
​
# --------------------------------
# PLOTTING THE DATA
# --------------------------------
​
plt.figure(figsize=(12, 5))
plt.plot(data['meantemp(Y)'])
​
plt.title("MEAN TEMPERATURE DATA")
plt.xlabel("Date")
plt.ylabel("Temperature")
plt.grid(True)
plt.show()
​
# --------------------------------
# SEASONAL DECOMPOSITION
# --------------------------------
​
result = seasonal_decompose(
    data['meantemp(Y)'],
    model='additive',
    period=7
)
​
# --------------------------------
# SEASONAL PLOT REPRESENTATION
# --------------------------------
​
plt.figure(figsize=(12, 5))
plt.plot(result.seasonal)
​
plt.title("SEASONAL PLOT REPRESENTATION")
plt.xlabel("Date")
plt.ylabel("Seasonality")
plt.grid(True)
plt.show()
​
# --------------------------------
# TREND PLOT REPRESENTATION
# --------------------------------
​
plt.figure(figsize=(12, 5))
plt.plot(result.trend)
​
plt.title("TREND PLOT REPRESENTATION")
plt.xlabel("Date")
plt.ylabel("Trend")
plt.grid(True)
plt.show()
​
# --------------------------------
# OVERALL REPRESENTATION
# --------------------------------
​
result.plot()
plt.suptitle("OVERALL TIME SERIES DECOMPOSITION")
plt.tight_layout()
plt.show()
​
```















### OUTPUT:
FIRST FIVE ROWS:

<img width="261" height="177" alt="image" src="https://github.com/user-attachments/assets/63bc455a-a1ff-45c2-8994-819be8641cde" />


PLOTTING THE DATA:

<img width="997" height="468" alt="download" src="https://github.com/user-attachments/assets/cb24b564-e899-4d9e-b777-0c5503553a6a" />


SEASONAL PLOT REPRESENTATION :

<img width="1013" height="468" alt="download" src="https://github.com/user-attachments/assets/ec67a870-f518-4722-a701-02998d0af87e" />


TREND PLOT REPRESENTATION :

<img width="1010" height="468" alt="download" src="https://github.com/user-attachments/assets/e25431f6-e361-48a1-9c23-e809a2b26a92" />

OVERAL REPRESENTATION:


<img width="1189" height="592" alt="download" src="https://github.com/user-attachments/assets/997436cc-c8e1-4409-bc6e-0a95bbc966e8" />


### RESULT:
Thus we have created the python code for the time series analysis and decomposition.
