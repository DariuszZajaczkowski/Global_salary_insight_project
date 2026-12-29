# Global_salary_insight_project
End-to-end global job market and salary analysis &amp; insights using SQL Server and Power BI

## Project information
- Project: Global Salary Insight
- Database: Global Salary Data by Skill & Role
- Source format: CSV
- Source: https://www.kaggle.com/datasets/harshitkz/skill-salary-percentiles-global)
- Database Engine: SQL Server

## Dataset Overview
  1. General overview

- Total records: 100 060
- Total columns: 18

 2. Column metadata
  The following table presents the dataset's initial structure, including column names, data types, maximum text lengths, and NULL constraints.


| No. | Column Name | Data Type | Max Length | Nullable |
|---:|---|---|---:|:---:|
| 1 | posting_id | NVARCHAR | 50 | No |
| 2 | posted_month | NVARCHAR | 50 | No |
| 3 | country | NVARCHAR | 50 | No |
| 4 | country_name | NVARCHAR | 50 | No |
| 5 | region_group | NVARCHAR | 50 | No |
| 6 | company | NVARCHAR | 100 | No |
| 7 | company_domain | NVARCHAR | 50 | Yes |
| 8 | job_title | NVARCHAR | 1000 | No |
| 9 | role_family | NVARCHAR | 50 | No |
| 10 | seniority | NVARCHAR | 50 | Yes |
| 11 | industry_category | NVARCHAR | 50 | Yes |
| 12 | skills | NVARCHAR | 1000 | Yes |
| 13 | currency | NVARCHAR | 50 | No |
| 14 | salary_mid_local | INT | N/A | No |
| 15 | salary_min_usd | INT | N/A | Yes |
| 16 | salary_max_usd | INT | N/A | No |
| 17 | salary_mid_usd | INT | N/A | No |
| 18 | flair_profile_url | NVARCHAR | 200 | Yes |

<img width="602" height="317" alt="image" src="https://github.com/user-attachments/assets/f956c4ca-88ad-4c96-bf25-82aa2a784f9c" />


  3. Missing Values Analysis

Missing values were identified using SQL Server `IS NULL` conditions.

For each column, the following metrics were calculated:
- Total number of records.
- Number of missing values.
- Percentage of missing values.

| Column Name | Total Records | Missing Values | Missing % |
|---|---:|---:|---:|
| skills | 100,060 | 82,696 | 82.65% |
| flair_profile_url | 100,060 | 69,889 | 69.85% |
| company_domain | 100,060 | 69,516 | 69.47% |
| salary_min_usd | 100,060 | 67,139 | 67.10% |
| seniority | 100,060 | 61,774 | 61.74% |
| industry_category | 100,060 | 47,383 | 47.35% |
| job_title | 100,060 | 0 | 0.00% |
| salary_max_usd | 100,060 | 0 | 0.00% |
| salary_mid_local | 100,060 | 0 | 0.00% |
| region_group | 100,060 | 0 | 0.00% |
| country | 100,060 | 0 | 0.00% |
| company | 100,060 | 0 | 0.00% |
| currency | 100,060 | 0 | 0.00% |
| posting_id | 100,060 | 0 | 0.00% |
| posted_month | 100,060 | 0 | 0.00% |
| role_family | 100,060 | 0 | 0.00% |
| country_name | 100,060 | 0 | 0.00% |
| salary_mid_usd | 100,060 | 0 | 0.00% |

#### Key Findings

- The `skills` column has the highest proportion of missing values (82.65%), significantly limiting skill-based analysis.
- `flair_profile_url` and `company_domain` contain approximately 70% missing values.
- `salary_min_usd` is missing in 67.10% of records, which may affect salary range analysis.
- `seniority` has 61.74% missing values, limiting the analysis of salary differences across experience levels.
- `industry_category` is missing in 47.35% of records, potentially affecting industry-level comparisons.
- The remaining 12 columns contain no NULL values.

No records have been removed or modified at this stage.

  4. Duplicate values analysis 

Based on column `posting_id`: 
| Total_records| Unique posting id | Difference |
|---:|---:|---:|
| 100060 | 98398 | 1662 |

- 1,606 distinct posting IDs occur more than once.
- The total number of records exceeds the number of unique posting IDs by 1,662.
- Some posting IDs occur more than twice.

Hence, the distribution of the number of occurrences was calculated: 
<img width="525" height="279" alt="image" src="https://github.com/user-attachments/assets/eb0828e4-6ce9-40b5-80da-79c91073d79e" />
| Number of Occurrences | Number of Posting IDs |
|---:|---:|
| 2 | 1,552 |
| 3 | 52 |
| 4 | 2 |
| **Total** | **1,606** |

However, a `posting_id` appearing multiple times does not necessarily mean the entire record is duplicated. A preliminary inspection revealed that records sharing the same `posting_id` may differ in attributes such as `posted_month` and `job_title`. Differences in attributes within rows with the same posting_id are posted below:
<img width="1714" height="81" alt="image" src="https://github.com/user-attachments/assets/dab47ea0-8d13-48a5-8743-5f0783db6c69" />
<img width="1716" height="76" alt="image" src="https://github.com/user-attachments/assets/5f466088-0174-4e74-8cee-c0464cfd6bf9" />


No records were removed during this stage.

  5. Data Quality Analysis

The salary validation process focused on assessing the logical consistency of minimum, midpoint, and maximum salary values, as well as identifying any non-positive salary values (less than or equal to zero). 

The following conditions were verified:

- `salary_min_usd` <= `salary_mid_usd`
- `salary_mid_usd` <= `salary_max_usd`

**Validation Results:**

| Validation Metric | Number of Records |
|---|---:|
| Total Records | 100,060 |
| Minimum Salary Greater Than Midpoint | 0 |
| Midpoint Salary Greater Than Maximum | 0 |
| Salary (min,mid,max) equal to or less than 0 | 0 |

<img width="764" height="363" alt="image" src="https://github.com/user-attachments/assets/eaedbb8e-9edc-42f0-833e-99b53eea24e5" />





