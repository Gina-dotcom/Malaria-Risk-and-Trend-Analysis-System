# Project
# Malaria Trends and Risk Analysis System in Africa
## By Chinweoke Ani

# Background
Malaria is one of the most significant public health challenges across the African continent, affecting most low-income countries with poor healthcare infrastructure. This project explores malaria burdens and trends across Africa over 9 years, from 2015 to 2023.
The analysis was carried out using SQL, Python, and Power BI. SQL was used for data extraction and querying, Python was utilised for data cleaning, transformation, statistical and exploratory data analysis, and Power BI was leveraged for interactive visualisation and dashboard development.
The primary objective of this project was to build a malaria trends and risk analysis system- an interactive system to track malaria trends over time, and identify high-risk regions based on climate factors and socioeconomic factors. The system is intended to help in decision-making in public health by enabling targeted intervention and allocation of resources across the African continent. 

# Methodology and Data Sources

# Data Sources
The dataset used in this analysis was sourced from three global repositories- The WHO data repository provided country-level data on “Malaria Incidence per 1000 population and ITN- use in malaria endemic regions”, World Bank Open Data platform supplemented this with climate and socioeconomic indicators including, “Mean Precipation (mm), Average Temperature (celsius), Relative humidity (percent), Population Density per sq.km, GDP per-capita ($), and Healthcare Expenditure per-capita ($), and finally African Data Hub provided “WHO Estimated Malaria Deaths, Estimated Confirmed cases, and Estimated Number of Malaria Cases”.

# Data Processing
Python was employed initially to extract the data, cleaning and data transformation. Data was imported into SQL for filtering African countries and querying. Afterwards, connected MySQL to Jupyter Notebook for data joining, EDA and Machine Learning. A left join was used to merge the data to get clearer insights into the datasets. The missing values were replaced by employing the mean imputation method. A correlation matrix was used to examine the relationships that exist within the datasets.

# Machine Learning- Risk Classification
A Random Forest Classification model was developed in Python to categorise African countries into distinct malaria risk levels based on incidence rates, climate, and socioeconomic variables. Random Forest was selected for its strength in handling multivariable abnormally distributed datasets, resistance to overfitting and ability to rank feature importance- providing additional insight into the key drivers of malaria risk in Africa. 
Incidence rate per 1,000 population emerged as the target variable, average temperature, average rainfall, relative humidity, gdp per-capita, healthcare expenditure and ITN use emerged as the feature variables.

# Predictive Modelling- 6-Year Forecast
A linear regression model was used to forecast malaria incidence trends in Africa over six years. Using historical data on malaria incidence, confirmed cases, deaths, and reported cases from 2015 to 2023 as training data, the model generated an annual projection from 2026 to 2031.

# Visualisation and Dashboard
All analytical outputs were imported into an interactive Power BI dashboard, enabling dynamic exploration of malaria trends, risk classification percentage, malaria growth rate and predictive forecast across Africa and time periods. 

# Key Findings and Insights
## Finding 1 - Malaria Trends History
The number of Reported Malaria cases saw a steady trajectory from 2015 to 2023. This could be attributed to the improved reporting system and/or the increasing transmission in Africa.
Similarly, Confirmed Malaria cases show an increasing trend, indicating improvement in malaria diagnosis and/or an increasing population in Africa. 
The malaria incidence per 1000 population chart showed a declining trend over the period, indicating that individual risk of infection is falling, possibly due to interventions such as treatment programmes, ITN use, etc.
Malaria Deaths Trends reveal a declining pattern overall, with some fluctuation mid-period (2018-2020). This is an encouraging sign pointing to improved management and healthcare access.

## Finding 2- Malaria Burden is Multidimensional
The area chart comparing the Total malaria Incidence Rate per 1,000 Population and Population Density per square metre in Africa (2015-2023) shows compelling evidence of multidimensionality. The two trends diverge- population density rises steadily while incidence rate decreases. This divergence tells different stories about malaria burden in Africa.  Some countries, such as Rwanda, Burundi, and Comoros, with a rising population density, record more total cases because more people are exposed, yet their individual risk may be falling due to successful malaria intervention. 
Conversely, some sparsely populated countries such as Benin, Burkina Faso, Mali, Sierra Leone, Niger, Guinea, the Central African Republic, DR Congo, record fewer total malaria cases while the inhabitants face far greater individual transmission intensity. This reinforces that per capita and population exposure are both equally important; in other words, adopting both metrics provides the most comprehensive and policy-relevant understanding of malaria’s impact across Africa. 

## Finding 3- Risk Classification Across Africa
Random Forest Classification model successfully categorised African countries into three distinct malaria risk levels- High Risk, Medium Risk and Low Risk. about 34.6% of African countries emerged as High Risk Regions, 29.47% as Medium Risk and 35.77% as Low Risk. The confusion matrix demonstrated that no high malaria-incidence risk areas were identified as low malaria-incidence risk area but two High Risk area was identified as a Medium Risk, which can still trigger some response.
The growth rate: The most volatile period was 2017-2020. Growth spiked to nearly 50% in 2017, dropped to negative in 2018-2019, then rebounded to about 25% in 2020 (likely linked to COVID-19 disrupting healthcare services and malaria control programmes).

## Finding 4- Correlation and Feature Importance

A correlation matrix analysis of malaria, demographic and climate variables revealed that healthcare expenditure per capita (-0.5067) and GDP per Capita (-0.4048) exhibit the strongest negative correlations with malaria incidence rate, confirming that economic development and healthcare investments are the most powerful protective factors against malaria. Climate variables- including average temperature (0.312), rainfall (0.301), and humidity (0.138)  demonstrates moderate positive correlations reflecting the climate-driven nature of malaria transmission. Also, the number of malaria cases and malaria deaths were perfectly positively correlated (0.981), underscoring that rising case counts translate directly into rising mortality and highlighting the critical need for preventive malaria interventions over treatment in highly-burdened African nations.

## Finding 5- The Predictive Contradiction

The predictive modelling revealed a critical paradox- despite a projected decline in malaria incidence per 1000 population from 2026 to 2031, the number of malaria cases, confirmed cases and deaths figures are forecast to increase. This divergent growth highlights the compounding effect of population growth in Africa, whereby improvements in the per capita transmission are affected by the expanding population, requiring an urgent need for accelerated and sustained public health investment beyond the present intervention levels.


## Finding 6- ITN coverage and Malaria Deaths
Where ITN coverage is lower, malaria deaths tend to rise. Nigeria’s massive death spike coincides with a period of low ITN coverage. However, this could be an outlier as it remained extremely high throughout the years.

# Conclusion and Recommendation
This project successfully built a comprehensive Malaria Trends and Risk Analysis System for Africa, spanning nine years from 2015 to 2023. Through the integration of Python, SQL and Power BI, alongside Machine Learning and Predictive modelling, the system provides a multidimensional assessment of malaria burdens, risk classification and future trends in Africa.

The analysis demonstrated that malaria burden cannot be evaluated through a single metric alone, with per-capita transmission and absolute malaria case load offering a complementary scale of the true burden of malaria in Africa. Despite the decrease in the incidence rate per 1000 population, malaria cases, confirmed and deaths are forecast to increase, reflecting the increasing African population. The historical trend analysis identified that confirmed cases increase across the nine years; this increase is a result of improved diagnostic and malaria reporting systems rather than a worsening outbreak. Malaria deaths, however, recorded a significant decline over the same period before sligh uptick in 2022-2023, showing that sustained intervention efforts remain critical. 
