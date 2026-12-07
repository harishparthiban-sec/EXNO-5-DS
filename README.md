# EXNO-5-DS-DATA VISUALIZATION USING MATPLOT LIBRARY

# Aim:
  To Perform Data Visualization using matplot python library for the given datas.

# EXPLANATION:
Data visualization is the graphical representation of information and data. By using visual elements like charts, graphs, and maps, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data.

# Algorithm:
STEP 1:Include the necessary Library.

STEP 2:Read the given Data.

STEP 3:Apply data visualization techniques to identify the patterns of the data.

STEP 4:Apply the various data visualization tools wherever necessary.

STEP 5:Include Necessary parameters in each functions.

# Coding and Output:
```
# Step 1: Import necessary libraries
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
# Set visualization style
sns.set(style="whitegrid")
plt.rcParams['figure.figsize'] = (10, 6)
# Step 2: Load the Titanic dataset
df = pd.read_csv("https://raw.githubusercontent.com/mwaskom/seaborn-data/master/titanic.csv")
print("Dataset Loaded Successfully!\n")
print(df.head())
# Step 3: Visualize missing values using a heatmap
plt.figure(figsize=(10, 6))
sns.heatmap(df.isnull(), cbar=False, cmap='viridis', yticklabels=False)
plt.title("Missing Values Heatmap")
plt.show()
# Step 4: Countplot - Number of passengers by gender
sns.countplot(x='sex', data=df, palette='Set2')
plt.title("Count of Passengers by Gender")
plt.xlabel("Sex")
plt.ylabel("Count")
plt.show()
# Step 5: Countplot - Survival status by passenger class
sns.countplot(x='survived', hue='pclass', data=df, palette='Set1')
plt.title("Survival Count by Passenger Class")
plt.xlabel("Survived (0 = No, 1 = Yes)")
plt.ylabel("Count")
plt.legend(title='Pclass')
plt.show()
# Step 6: Histogram - Distribution of passenger ages
sns.histplot(data=df, x='age', kde=True, bins=30, color='skyblue')
plt.title("Age Distribution of Passengers")
plt.xlabel("Age")
plt.ylabel("Frequency")
plt.show()
# Step 7: Boxplot - Age vs Passenger Class
sns.boxplot(x='pclass', y='age', data=df, palette='pastel')
plt.title("Age Distribution Across Passenger Classes")
plt.xlabel("Passenger Class")
plt.ylabel("Age")
plt.show()
# Step 8: Pairplot - Relationships among numerical features
sns.pairplot(df[['age', 'fare', 'pclass', 'survived']], hue='survived', palette='coolwarm')
plt.suptitle("Pairwise Relationships", y=1.02)
plt.show()
# Step 9: Correlation heatmap
corr = df.corr()
sns.heatmap(corr, annot=True, cmap='Blues', linewidths=0.5)
plt.title("Correlation Matrix Heatmap")
plt.show()
```
<img width="1140" height="358" alt="image" src="https://github.com/user-attachments/assets/145a6cf9-4768-4517-b077-0edf70aa901e" />
<img width="605" height="751" alt="image" src="https://github.com/user-attachments/assets/acf55dc2-78f8-40b6-ae7d-1a56b97eae9f" />
<img width="613" height="720" alt="image" src="https://github.com/user-attachments/assets/afc833b7-9681-4fb1-ac24-833f92f0366f" />
<img width="617" height="838" alt="image" src="https://github.com/user-attachments/assets/702f5260-5f13-4b45-a0a6-5ea8911fd5a2" />
<img width="732" height="478" alt="image" src="https://github.com/user-attachments/assets/beeea9dd-e0fc-43f6-9639-0a9d1d289cfb" />

# Result:
Thus, Data Visualization using matplot python library for the given data has been performed successfully.
