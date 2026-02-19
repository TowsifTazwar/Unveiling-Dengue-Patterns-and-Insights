# Unveiling-Dengue-Patterns-and-Insights
Unveiling Dengue Patterns &amp; Insights analyzes a dataset of Dengue cases in Bangladesh. This project explores patterns in demographics, NS1, IgG and IgM test results and identifies potential risk factors for Dengue. The analysis is performed using MySQL, Excel and visualized through an interactive dashboard.

## Overview
This project analyzes dengue cases in Dhaka, Bangladesh, based on a dataset containing survey responses. The dataset includes information about test results (NS1, IgG, IgM), demographic details (gender, age), and residential data (area type, house type, and district). This analysis is visualized through an interactive Excel dashboard, which is connected to a MySQL database for data storage and retrieval.

## Key Features of the Dataset:
- **Gender**: The gender of the survey respondent.
- **Age**: The age of the respondent.
- **NS1**: Result of the NS1 test (1 = Positive, 0 = Negative).
- **IgG**: Result of the IgG test (1 = Positive, 0 = Negative).
- **IgM**: Result of the IgM test (1 = Positive, 0 = Negative).
- **Area**: The area within the Dhaka region where the respondent resides.
- **Area Type**: Classification of the area as "Developed" or "Undeveloped."
- **House Type**: The type of housing (e.g., "Building," "Tin-Shed," or "Others").
- **District**: The specific district within Dhaka.
- **Outcome**: Indicator of the presence (1) or absence (0) of Dengue.

## Project Structure
This project is organized as follows:
- **MySQL Database**: Stores the raw dengue case data.
- **Excel Dashboard**: Visualizes the data and integrates with the MySQL database.
    - **Key Visualizations**:
        1. **Age Distribution of Cases**
        2. **Gender-wise Cases**
        3. **House-wise Breakdown**
        4. **Area-wise Breakdown**
        5. **Severe vs. Non-Severe Cases**

## Tools Used:
1. **Excel**: Used for building the interactive dashboard and visualizations.
2. **MySQL**: Used to store the dengue dataset. MySQL is connected to Excel via Power Query to retrieve data.
3. **Power Query**: Utilized in Excel to connect to the MySQL database and automate data retrieval and analysis.

## Data Analysis and SQL Work
### Data Cleaning:
- The dataset was cleaned using Python and Pandas to handle missing or inconsistent data.
- Missing values in the test results (NS1, IgG, IgM) were filled with 0 (indicating a negative result).

### SQL Queries:
- The data was stored in MySQL, and SQL queries were used to:
    - Aggregate total cases, positivity rates, and other metrics.
    - Filter and analyze the data by gender, age group, area type, and district.
  
## Excel Integration

- Data was imported from MySQL to Excel using Power Query.
- The queries were configured to refresh automatically whenever the MySQL database is updated.

## Interactive Excel Dashboard

The following is the interactive dashboard visualizing the dengue dataset. This dashboard provides key insights into the distribution and severity of dengue cases in Dhaka, Bangladesh. The visuals include age-wise distribution, gender breakdown, housing type, and severe vs. non-severe case comparisons.

![Interactive Dashboard](images/image.JPG)


## Dashboard Visuals and Insights

### 1. Age Distribution of Cases
This visual shows the distribution of dengue cases across various age groups. The bar chart visualizes the number of cases for each age group.
- **Insight**: The age group **38-47** has the highest number of dengue cases, followed by age groups **28-37** and **48-57**.
- **Actionable Insight**: This suggests that preventive measures should focus more on middle-aged individuals, especially those between 38-47 years old.

### 2. Gender-wise Cases
This visual compares the total number of dengue cases, as well as the test results for **NS1**, **IgG**, and **IgM**, by gender (Female vs. Male). It includes a stacked bar chart showing the distribution of cases across genders and the test results.
- **Insight**: There are slightly more dengue cases among **females** than **males**, with **females** showing a higher number of **IgG** positive cases and **males** showing a higher number of **IgM** positive cases.
- **Actionable Insight**: Gender-based health interventions or awareness campaigns may be beneficial, considering slight differences in positivity rates between the sexes.

### 3. House-wise Breakdown
This pie chart visualizes the distribution of dengue cases based on the type of housing: **Building**, **Tin-Shed**, and **Other**.
- **Insight**: Most cases are reported from **Building** type houses, followed by **Tin-Shed** houses.
- **Actionable Insight**: Focus on improving living conditions in **Tin-Shed** houses and target mosquito prevention efforts in these areas.

### 4. Area-wise Breakdown
This bar chart shows the distribution of dengue cases in different areas and districts of Dhaka.
- **Insight**: **Jatrabari**, **Demra**, and **Tejgaon** are the areas with the highest reported cases.
- **Actionable Insight**: These areas should be prioritized for dengue prevention programs and medical support, as they are hotspots for cases.

### 5. Severe vs. Non-Severe Cases
This visualization compares the number of **severe** vs. **non-severe** dengue cases. Severe cases are defined as having both **NS1** and **IgM** positive.
- **Insight**: The number of **non-severe cases** (275) is higher than **severe cases** (258). Among severe cases, **females** show a higher incidence compared to **males**.
- **Actionable Insight**: Targeted medical interventions should be directed more toward **female** patients and those showing severe symptoms.

## Recommendations
Based on the data analysis, the following recommendations are made:

- **Preventive Measures**: Increase preventive efforts in both developed and undeveloped areas, particularly focusing on age groups most affected by dengue.
- **Public Awareness**: Implement more public awareness campaigns, especially targeting high-risk areas and age groups.
- **Infrastructure Improvements**: Focus on improving living conditions in areas with higher cases of **Tin-Shed** houses, as these have higher incidences of dengue.

