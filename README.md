# EXNO-6-DS-DATA VISUALIZATION USING SEABORN LIBRARY

# Aim:
  To Perform Data Visualization using seaborn python library for the given datas.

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
import seaborn as sns
import matplotlib.pyplot as plt
import pandas as pd
df = sns.load_dataset('tips')
print(df.head())
```
<img width="340" height="107" alt="image" src="https://github.com/user-attachments/assets/b0beec58-2ec4-4b6b-ad7f-74ea5cd54fea" />

```
sns.scatterplot(x='total_bill', y='tip', data=df)
plt.title("Scatter Plot")
plt.show()
```
<img width="631" height="349" alt="image" src="https://github.com/user-attachments/assets/77ade04a-770a-4796-8e4f-61e19dadc054" />

```
sns.lineplot(x='size', y='total_bill', data=df)
plt.title("Line Plot")
plt.show()
```
<img width="572" height="346" alt="image" src="https://github.com/user-attachments/assets/a7d41548-bbb4-4080-9582-52bc1c4ee11b" />

```
sns.barplot(x='day', y='total_bill', data=df)
plt.title("Bar Plot")
plt.show()
```
<img width="629" height="339" alt="image" src="https://github.com/user-attachments/assets/fcd6d68f-5d1c-4a59-92d0-ae97f5f7004b" />

```
sns.histplot(df['total_bill'], bins=10, kde=True)
plt.title("Histogram")
plt.show()
```
<img width="521" height="349" alt="image" src="https://github.com/user-attachments/assets/ed33123c-84b1-4f76-b6df-081cd45a9029" />

```
sns.boxplot(x='day', y='total_bill', data=df)
plt.title("Box Plot")
plt.show()
```
<img width="538" height="346" alt="image" src="https://github.com/user-attachments/assets/35c34d39-9aad-4a62-892a-d168de54ef06" />

```
sns.heatmap(df.corr(numeric_only=True), annot=True, cmap='coolwarm')
plt.title("Heatmap")
plt.show()
```
<img width="532" height="338" alt="image" src="https://github.com/user-attachments/assets/2bea5110-32f8-4e32-b980-272d0f1a9941" />

## summary:
In this experiment, data visualization was performed using the Seaborn library in Python. Different types of visualizations, such as scatter plot, line plot, bar plot, histogram, box plot, count plot, heatmap and pair plot, were created using the sample dataset. These graphs help to identify patterns, trends, relationships and distributions in the data. Seaborn makes data visualization easier by providing attractive and informative statistical graphs. Thus, the experiment helped to understand and analyze data effectively using different visualization techniques.
# Result:
Thus, data visualization was successfully performed using the Seaborn library in Python.
