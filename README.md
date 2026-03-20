📚 Python Libraries Basics (NumPy, Pandas, Matplotlib, Seaborn)
📌 Overview

This project demonstrates the basics of popular Python libraries used in Data Science and Data Analysis:

NumPy → Numerical operations

Pandas → Data handling & analysis

Matplotlib → Basic data visualization

Seaborn → Advanced visualization

The script includes examples of arrays, DataFrames, and multiple types of graphs.

⚙️ Installation

Install all required libraries using:

pip install numpy pandas matplotlib seaborn
📥 Import Libraries
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
🔢 NumPy (Numerical Operations)
Features Covered:

Creating arrays

Mathematical operations

Reshaping arrays

arr = np.array([10, 20, 30, 40, 50])
np.mean(arr)
np.sum(arr)
np.max(arr)
np.min(arr)

arr2 = np.arange(1, 10).reshape(3, 3)
📊 Pandas (Data Handling)
Features Covered:

Creating DataFrame

Viewing data (head, info, describe)

Filtering data

Adding new columns

df = pd.DataFrame(data)
df.head()
df.describe()

df[df["Marks"] > 85]
df["Grade"] = ["B", "A", "C", "A", "B"]
📈 Matplotlib (Basic Visualization)
Charts Included:

Line Plot

Bar Chart

Scatter Plot

Histogram

plt.plot(df["Name"], df["Marks"])
plt.bar(df["Name"], df["Marks"])
plt.scatter(df["Age"], df["Marks"])
plt.hist(df["Marks"])
🎨 Seaborn (Advanced Visualization)
Charts Included:

Line Plot

Bar Plot

Scatter Plot

Histogram + KDE

Box Plot

Violin Plot

Heatmap (Correlation)

sns.lineplot(x="Name", y="Marks", data=df)
sns.barplot(x="Name", y="Marks", data=df)
sns.scatterplot(x="Age", y="Marks", data=df)
sns.histplot(df["Marks"], kde=True)
sns.boxplot(x="Marks", data=df)
sns.violinplot(data=group)
sns.heatmap(corr, annot=True)
🔥 Extra Features

Loop-based plotting (Histogram & KDE)

Multiple datasets comparison

Correlation heatmap

Real-world example (advertisement vs sales)

🎯 Key Learnings

Basics of NumPy arrays and operations

Handling tabular data using Pandas

Creating different types of visualizations

Understanding relationships using correlation and plots

📁 File Included

libraries.py → Complete script with all examples

💡 Who is this for?

Beginners in Data Science

Python learners

Students preparing for projects or interviews

🙌 Author Note

This project is designed as a complete beginner-friendly guide to understand the most important Python libraries used in data analysis.
