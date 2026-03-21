


# 📊 Job Listings by Location in India

## Overview
This visualization presents the distribution of job listings across different locations in India. The data was aggregated and plotted as a horizontal bar chart, with the **x-axis showing the count of job listings** and the **y-axis listing job locations**.

## Key Insights
- **India (unspecified)** has the highest number of job listings, indicating many postings without a specific city or state.
- **Hyderabad, Telangana** and **Anywhere** are the next most frequent, showing strong demand in Hyderabad and flexibility in remote roles.
- **Bengaluru, Karnataka** and **Maharashtra** (including Mumbai and Pune) are major hubs for job opportunities, reflecting their role as IT and business centers.
- Other notable cities include **Gurugram, Chennai, and Secunderabad**, highlighting diverse opportunities across regions.

## Interpretation
- The dominance of "India" and "Anywhere" suggests that many employers are open to remote or pan-India hiring.
- The clustering of listings in **Hyderabad, Bengaluru, Pune, and Gurugram** aligns with India’s established tech and corporate ecosystems.
- Regional diversity is evident, but metropolitan areas remain the strongest magnets for job seekers.

## Technical Notes
- **Data Source:** Job listings dataset (cleaned and aggregated).
- **Tools Used:** Python (pandas, matplotlib/seaborn) for data cleaning and visualization.
- **Chart Type:** Horizontal bar chart for readability of long location names.

## Next Steps
- Drill down into **job roles by location** to see which cities specialize in certain industries.
- Compare **remote vs. on-site opportunities**.
- Track **salary ranges by location** for deeper career insights.


# Job Listings by Location in India

![Job Listings Chart](list_DA_indianloc.png)

```
#impoting librabies
import seaborn as sns 
import ast 
import pandas as pd
import matplotlib.pyplot as plt
#data importing
from datasets import load_dataset
datasets=load_dataset('csv',data_files=r"c:\Users\anugr\Downloads\data_jobs.csv")
df=datasets["train"].to_pandas()
#data cleaning
df["job_posted_date"]=pd.to_datetime(df["job_posted_date"])
df['job_skills']=df['job_skills'].apply(lambda x: ast.literal_eval(x) #string to list
    if pd.notna(x) else x)
#DA IN india tables only
df_india=df[(df['job_title_short']=='Data Analyst') & (df['job_country']=='India')].copy()
df_DA=df_india['job_location'].value_counts().head(10).to_frame()
sns.barplot(data=df_DA,x='count',y='job_location')
sns.despine()

```

# 📊 Job Characteristics Analysis

## Overview
This visualization highlights three important aspects of job listings in India:
- **Work From Home (WFH) availability**
- **Degree requirements**
- **Health insurance offerings**

Each factor is represented as a pie chart, showing the proportion of listings that meet the criteria.

## Key Insights
- **Work From Home (WFH):**  
  - Only **17%** of jobs allow remote work.  
  - The majority (**83%**) require on-site presence.

- **No Degree Required:**  
  - **36%** of jobs do not require a formal degree.  
  - **64%** still list a degree as mandatory, showing education remains a strong filter.

- **Health Insurance Offered:**  
  - **0%** of jobs in this dataset provide health insurance.  
  - This highlights a significant gap in employee benefits.

## Interpretation
- Remote work opportunities are limited compared to global trends, suggesting that Indian employers still prefer traditional office setups.  
- The relatively high percentage of jobs not requiring a degree indicates growing inclusivity, especially in skill-based industries.  
- The absence of health insurance offerings is a critical finding, pointing to potential challenges in employee welfare and retention.

## Technical Notes
- **Data Source:** Job listings dataset (cleaned and categorized).  
- **Tools Used:** Python (pandas, matplotlib/seaborn) for data processing and visualization.  
- **Chart Type:** Pie charts for categorical proportion analysis.
 
 ##job characteristic analysis

  ![jobcharacteristic](job_charecteristic.png)

  ```
  import matplotlib.pyplot as plt
fig,ax =plt.subplots(3,1)
dictionary={
    'job_work_from_home':'WFH',
    'job_no_degree_mention':' No degree requered',
    'job_health_insurance':'Health insurance offered'
}
for i ,(column,title) in enumerate (dictionary.items()):
      counts = df_india[column].value_counts()
      labels = counts.index.astype(str) 
      ax[i].pie(df_india[column].value_counts(),startangle=180,autopct='%1.0f%%',labels=labels)
      ax[i].set_title(title)   # <-- Add title here
      fig.tight_layout()

```



# 📊 Company Representation in Job Listings

## Overview
This visualization shows the distribution of job listings across different companies. The horizontal bar chart plots **company names on the y-axis** and their **listing counts on the x-axis**, highlighting which organizations appear most frequently in the dataset.

## Key Insights
- **SAZ India** dominates the dataset with the highest number of job postings.
- **S&P Global** and **Confidential** follow closely, suggesting strong recruitment activity or anonymized postings.
- Other notable companies include **Prometrics Solutions, PepsiCo, Maxgen Technologies, JPMorgan Chase & Co., Wells Fargo, Wipro, Deloitte, Citi Bank, and Virtusa**.
- The presence of multiple global firms (e.g., JPMorgan, Wells Fargo, Deloitte, UnitedHealth Group) indicates significant multinational hiring activity in India.

## Interpretation
- The high count for **SAZ India** may reflect either bulk hiring or dataset bias toward this recruiter.
- The mix of **multinational corporations** and **local firms** shows a diverse employment landscape.
- The "Confidential" category suggests that a substantial portion of postings are anonymized, possibly by staffing agencies.

## Technical Notes
- **Data Source:** Job listings dataset (cleaned and aggregated by company name).
- **Tools Used:** Python (pandas, matplotlib/seaborn) for data wrangling and visualization.
- **Chart Type:** Horizontal bar chart for readability of company names.

![companies in inda](companies_in_india.png)


```
import ast 
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns 
#data importing
from datasets import load_dataset
datasets=load_dataset('csv',data_files=r"c:\Users\anugr\Downloads\data_jobs.csv")
df=datasets["train"].to_pandas()
#data cleaning
df["job_posted_date"]=pd.to_datetime(df["job_posted_date"])
df['job_skills']=df['job_skills'].apply(lambda x: ast.literal_eval(x) #string to list
    if pd.notna(x) else x)
#DA IN india tables only
df_india=df[(df['job_title_short']=='Data Analyst') & (df['job_country']=='India')].copy()
#analysing
df_DA=df_india['company_name'].value_counts().head(20).to_frame()
sns.barplot(data=df_DA,x='count',y='company_name')
sns.despine()

```
