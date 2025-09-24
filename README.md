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
