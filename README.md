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
import pandas as pd
import matplotlib.pyplot as plt
from google.colab import files

uploaded = files.upload()
filename = list(uploaded.keys())[0]
df = pd.read_csv(filename)

print(df.head())

plt.figure(figsize=(7, 4))
df['Survived'].value_counts().sort_index().plot(
    kind='bar', color=['salmon', 'green']
)
plt.xticks([0, 1], ['Not Survived', 'Survived'], rotation=0)
plt.title('Titanic Passenger Survival Count')
plt.xlabel('Survival Status')
plt.ylabel('Number of Passengers')
plt.show()

plt.figure(figsize=(7, 4))
df.groupby('Sex')['Survived'].mean().plot(
    kind='bar', color=['blue', 'purple']
)
plt.title('Survival Rate by Sex')
plt.xlabel('Gender')
plt.ylabel('Survival Rate')
plt.ylim(0, 1)
plt.show()

plt.figure(figsize=(7, 4))
df.groupby('Pclass')['Survived'].mean().plot(
    kind='bar', color='orange'
)
plt.title('Survival Rate by Passenger Class')
plt.xlabel('Passenger Class')
plt.ylabel('Survival Rate')
plt.ylim(0, 1)
plt.show()

plt.figure(figsize=(7, 4))
df['Age'].dropna().plot(
    kind='hist', bins=20, color='skyblue', edgecolor='black'
)
plt.title('Age Distribution of Passengers')
plt.xlabel('Age')
plt.ylabel('Frequency')
plt.show()

print("Data Visualization Completed Successfully")
```

<img width="782" height="495" alt="image" src="https://github.com/user-attachments/assets/dc6d44bd-2c7d-4667-a4fd-78a7861afdc9" />

<img width="767" height="527" alt="image" src="https://github.com/user-attachments/assets/b2d71628-c81c-4186-a5b8-b5416aa9c833" />

<img width="752" height="480" alt="image" src="https://github.com/user-attachments/assets/d6a80ce1-ea12-48e7-aac6-0f5c4b36e58f" />

<img width="772" height="515" alt="image" src="https://github.com/user-attachments/assets/0aec1b85-fe95-436b-aaf7-ca519052f6bc" />


# Result:
Thus, data visualization was successfully performed on the Titanic dataset using Matplotlib. Various graphs were plotted to identify passenger survival patterns, gender-based survival, passenger class, and age distribution.

# Summary:

I learned how to perform data visualization using Python's Matplotlib and Pandas libraries. I imported the Titanic dataset and analyzed passenger survival patterns using different visualization techniques such as bar charts and histograms. I visualized the survival count, survival rate based on gender, survival rate according to passenger class, and age distribution of passengers. Through these visualizations, I understood how to identify trends, compare data, and interpret patterns effectively. Thus, I gained practical knowledge of data visualization using Python.
