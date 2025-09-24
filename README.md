Analyzing Air Quality Trends in Massachusetts: A Multi-Year County-Level Study

Air quality is a critical public-health and environmental issue and understanding long-term pollution patterns helps governments and communities design more effective policies. This project analyzes publicly available air-quality monitoring data from Massachusetts counties to identify trends in pollutant exceedances over time.
The dataset covers multiple counties (e.g., Suffolk, Essex, Hampden) and spans several years. For each county–year combination it records:
•	Pollutant Type Description – e.g., ozone, fine particulate matter (PM2.5).
•	Indicator Measure Short Description – the specific measure tracked, such as “Number of Days Above the National Ambient Air Quality Standards (NAAQS).”
•	Measurement – the count of days in that year where pollutant levels exceeded the federal standard.
•	Measurement Units Description – the unit of measurement, typically “Days.”
This structure results in a panel dataset showing how frequently different pollutants exceeded national standards in different counties and years. Because the data are annual counts rather than single readings, they provide a concise view of long-term compliance with air-quality standards rather than raw daily measurements.
By combining Python for data cleaning, exploration, and statistical modeling with Tableau for visualization and interactive dashboards, this project turns a raw CSV into a clear picture of air-quality trends. The goal of the report is to describe the dataset, examine trends over time and by geography, and generate actionable insights for policymakers and the public.

Methods

To transform the raw air-quality data into actionable insights, the project followed a structured analytics workflow using both Python and Tableau.
1. Data Acquisition and Cleaning
The dataset consisted of annual counts of days on which various pollutants exceeded the National Ambient Air Quality Standards (NAAQS) across multiple Massachusetts counties. Using Python (pandas), the data were imported from a CSV file. Rows with missing measurement values were removed or imputed where appropriate, and data types were standardized (e.g., ensuring Year and Measurement were numeric). The cleaned dataset was saved as air-quality-clean.csv for further analysis and visualization.
2. Exploratory Data Analysis (EDA) in Python
Initial analysis in Python provided a descriptive understanding of the data:
•	Aggregate Trends: Summed total exceedance days by year to assess overall air-quality changes.
•	Pollutant Comparisons: Used line charts to compare trends for ozone, PM2.5, and other pollutants over time.
•	Geographic Variation: Analyzed differences between counties using grouped summaries and heatmaps.
•	Statistical Trends: Applied simple linear regression (using statsmodels) to estimate whether exceedances were increasing or decreasing for each pollutant and county.
3. Visualization and Dashboarding in Tableau
The cleaned dataset was imported into Tableau Public/Desktop to create interactive visualizations:
•	Line Charts: Displayed changes in exceedance days over time by pollutant and by county.
•	Heatmaps: Showed a matrix of counties vs. years with color-coded exceedance days to highlight hotspots.
•	Filters and Parameters: Added filters for pollutant type and county so users could dynamically explore the data.
•	Dashboard: Combined the above visuals into a single interactive view, along with key metrics (total days above NAAQS in the most recent year, percent change since baseline).
4. Reporting and Interpretation
Finally, results from Python and Tableau were synthesized into a narrative. The report highlights overall trends, differences by pollutant and county, and key insights about improvements or persistent challenges in air quality over time.


1.	Total Days Above NAAQS by Year (Python/VS Code)

import matplotlib.pyplot as plt

yearly = df.groupby('Year')['Measurement'].sum()
yearly.plot(kind='bar', figsize=(10,5))
plt.title('Total Days Above NAAQS by Year (All Counties)')
plt.ylabel('Days')
plt.show()
 
A bar chart was produced using Python to show the total number of days each year where pollutant levels exceeded the National Ambient Air Quality Standards (NAAQS) across all counties combined.
Insight:
This visualization revealed a clear downward trend in exceedance days over time, indicating overall improvements in air quality. A few spikes correspond to specific years, suggesting possible weather events or changes in monitoring.

2.	Days Above NAAQS by Pollutant (Python/VS Code)

 import seaborn as sns

plt.figure(figsize=(10,6))
sns.lineplot(data=df, x='Year', y='Measurement', hue='Pollutant Type Description')
plt.title('Days Above NAAQS by Pollutant')
plt.show()

A multi-line chart plotted “Measurement” versus “Year” with a separate line for each pollutant type. This allowed direct comparison of trends for ozone, fine particulate matter (PM2.5), and other pollutants.
Insight:
Ozone exceedances showed the steepest decline, suggesting effective policies or technological improvements. PM2.5 levels were relatively stable with only minor fluctuations, highlighting an area needing continued attention.

3.	Days Above NAAQS by County (Python/VS Code)

 plt.figure(figsize=(12,6))
sns.lineplot(data=df, x='Year', y='Measurement', hue='County')
plt.title('Days Above NAAQS by County')
plt.show()

Another multi-line chart plotted “Measurement” versus “Year” with separate lines for each county.
Insight:
Urban counties such as Suffolk and Essex historically recorded more exceedance days but also showed the largest absolute improvements. Some smaller counties continued to have occasional spikes, indicating localized issues.


4.	County–Year Heatmap (Python/VS Code)

 pivot = df.pivot_table(values='Measurement', index='County', columns='Year', aggfunc='sum', fill_value=0)

plt.figure(figsize=(12,8))
sns.heatmap(pivot, cmap='Reds')
plt.title('Heatmap of Days Above NAAQS (Counties vs Years)')
plt.show()

A heatmap pivoted counties on rows and years on columns, coloring cells by the number of exceedance days.
Insight:
This visualization quickly highlighted “hotspot” counties and years with high exceedance counts and made it easy to see the overall downward trend across most counties.

7. Tableau Dashboard – Combined View
 
Description:
Line charts, heatmaps, and KPI cards were combined into one dashboard with filters for pollutant and county.
Insight:
This interactive layout allowed stakeholders to select a pollutant or county and instantly see how trends and hotspots changed. KPI cards (such as “Total Days Above NAAQS Last Year” and “Percent Change Since Baseline Year”) quantified improvements and highlighted where attention is still needed.


