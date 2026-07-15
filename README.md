# HR-ANALYTICS-IN-POWER-BI


About Dataset 
This dataset contains detailed information about employees, covering demographic, job
related, and compensation details. It is commonly used for analyzing workforce trends, 
employee attrition, job satisfaction, and HR decision-making. 
The dataset consists of 1,470 records with 35 columns, covering: 
Demographic features (e.g., Age, Gender, MaritalStatus) 
Job details (e.g., Department, JobRole, JobLevel, BusinessTravel, YearsAtCompany) 
Compensation and performance metrics (e.g., MonthlyIncome, PercentSalaryHike, 
StockOptionLevel, PerformanceRating) 
Engagement and satisfaction indicators (e.g., JobSatisfaction, WorkLifeBalance, 
EnvironmentSatisfaction) 
The data has no missing values and is already structured for further analysis. 
The purpose of this dataset is to practice HR analytics, including workforce segmentation, 
attrition prediction, compensation analysis, and employee satisfaction insights. It can also 
be used to build predictive models for attrition forecasting, employee performance 
evaluation, and HR policy optimization. 
Data Cleaning Steps 
We are going to: 
Treat nulls (if any appear after transformations) 
Handle duplicates 
Drop unneeded columns (e.g., EmployeeCount, StandardHours, Over18 – which contain 
constant values) 
Encode categorical variables (e.g., Gender, Department, JobRole, BusinessTravel) 
Normalize or scale numerical features if required for modeling 
Step1:ImportRequiredLibraries 
import pandas as pd 
import numpy as np 
import seaborn as sns 

Step2:LoadtheDataset 
df = pd.read_csv("C:/Users/nihal/OneDrive/Documents/jupyter/jupyter 
notebook/unified mentor/ibm hr/WA_Fn-UseC_-HR-Employee-Attrition.csv") 
print(df.head()) 

Step3:Data cleaning 
print("Null values before cleaning:\n", df.isnull().sum()) 
print(df.shape) 
print(df.info()) 
print(df.describe(include="all")) 

Step 4:EDA 
import matplotlib.pyplot as plt 
import seaborn as sns 
fig, axes = plt.subplots(1, 3, figsize=(16,5)) 

# 1. Attrition by Department 
sns.countplot(ax=axes[0], x="Department", hue="Attrition", data=df, palette="Set2") 
axes[0].set_title("Attrition by Department") 
axes[0].tick_params(axis='x', rotation=30) 

# 2. Attrition by Job Role 
sns.countplot(ax=axes[1], x="JobRole", hue="Attrition", data=df, palette="Set3") 
axes[1].set_title("Attrition by Job Role") 
axes[1].tick_params(axis='x', rotation=90) 

# 3. Attrition by Gender 
sns.countplot(ax=axes[2], x="Gender", hue="Attrition", data=df, palette="Pastel1") 
axes[2].set_title("Attrition by Gender") 
plt.tight_layout() 
plt.show() 

# 1. Attrition Rate by Department (stacked % bar) 
dept_attr = pd.crosstab(df["Department"], df["Attrition"], normalize="index") * 100 
dept_attr.plot(kind="bar", stacked=True, figsize=(8,5), colormap="coolwarm") 
plt.title("Attrition % by Department") 
plt.ylabel("Percentage") 
plt.show() 


# 2. Violin Plot: Monthly Income vs Attrition by Gender 
plt.figure(figsize=(10,6)) 
sns.violinplot(x="Attrition", y="MonthlyIncome", hue="Gender", data=df, split=True, 
palette="muted") 
plt.title("Income Distribution by Attrition & Gender") 
plt.show() 
plt.figure(figsize=(8,5)) 
sns.kdeplot(data=df, x="Age", hue="Attrition", fill=True, common_norm=False, 
palette="husl") 
plt.title("Age Distribution (KDE) by Attrition") 
plt.show() 

# 6. Attrition by Job Role (stacked % bar) 
job_attr = pd.crosstab(df["JobRole"], df["Attrition"], normalize="index") * 100 
job_attr.plot(kind="bar", stacked=True, figsize=(12,6), colormap="viridis") 
plt.title("Attrition % by Job Role") 
plt.ylabel("Percentage") 
plt.xticks(rotation=45) 
plt.show() 

# 9. Attrition Rate by WorkLifeBalance 
wlb_attr = pd.crosstab(df["WorkLifeBalance"], df["Attrition"], normalize="index") * 100 
wlb_attr.plot(kind="bar", stacked=True, figsize=(8,5), colormap="plasma") 
plt.title("Attrition % by Work-Life Balance") 
plt.ylabel("Percentage") 
plt.show() 

# 8. FacetGrid: Attrition vs Age & Overtime 
g = sns.FacetGrid(df, col="OverTime", hue="Attrition", height=5, aspect=1.2) 
g.map(sns.histplot, "Age", kde=True, bins=20, alpha=0.6).add_legend() 
plt.suptitle("Age Distribution by Overtime & Attrition", y=1.02) 
plt.show() 

# ===== 12. Pairplot for Key Features ===== 
sns.pairplot(df[["Age","MonthlyIncome","YearsAtCompany","TotalWorkingYears","Attriti 
on"]], 
hue="Attrition", diag_kind="kde", palette="husl") 
plt.show() 


# 5. Boxplot + Stripplot: Years at Company vs Attrition 
plt.figure(figsize=(8,5)) 
sns.boxplot(x="Attrition", y="YearsAtCompany", data=df, palette="Set3") 
sns.stripplot(x="Attrition", y="YearsAtCompany", data=df, color="black", alpha=0.3, 
jitter=True) 
plt.title("Years at Company vs Attrition") 
plt.show() 
fig, axes = plt.subplots(1, 3, figsize=(18,5)) 

# 4. Attrition by Work-Life Balance 
sns.countplot(ax=axes[0], x="WorkLifeBalance", hue="Attrition", data=df, 
palette="Accent") 
axes[0].set_title("Attrition by Work-Life Balance") 


# 5. Attrition by Overtime 
sns.countplot(ax=axes[1], x="OverTime", hue="Attrition", data=df, palette="coolwarm") 
axes[1].set_title("Attrition by Overtime") 

# 6. Monthly Income vs Attrition 
sns.boxplot(ax=axes[2], x="Attrition", y="MonthlyIncome", data=df, palette="Set1") 
axes[2].set_title("Monthly Income vs Attrition") 
plt.tight_layout() 
plt.show() 


# 2. Education Field Distribution 
plt.figure(figsize=(7,4)) 
sns.countplot(x="EducationField", data=df, palette="Set2") 
plt.title("Employees by Education Field") 
plt.xticks(rotation=30) 
plt.show() 


# 3. Job Level vs Monthly Income 
plt.figure(figsize=(6,4)) 
sns.boxplot(x="JobLevel", y="MonthlyIncome", data=df, palette="Set3") 
plt.title("Monthly Income by Job Level") 
plt.show() 


# 4. Years at Company Distribution 
plt.figure(figsize=(6,4)) 
sns.histplot(df["YearsAtCompany"], bins=20, kde=False, color="orange") 
plt.title("Years at Company Distribution") 
plt.show() 


# 5. Distance from Home vs Job Role 
plt.figure(figsize=(10,5)) 
sns.boxplot(x="JobRole", y="DistanceFromHome", data=df, palette="coolwarm") 
plt.title("Distance from Home by Job Role") 
plt.xticks(rotation=45) 
plt.show() 
30 


 
 
 
 
 
 
 
 
