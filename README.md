# UK Economic Analysis

Power BI dashboard analysing long-run UK macroeconomic trends and living standards, 1209-2016.

![Dashboard](Dashboard.png)

![Correlation matrix and GDP per capita treemap](Dashboard%202.png)

## Business question
How have living standards in the UK, measured mainly by real wages, changed over eight centuries, and how do they relate to prices, unemployment, GDP growth and the Bank Rate?

## Dashboard overview
The dashboard has year and historical-period filters, four headline measures and five analysis sections:

| Section | What it shows |
|---|---|
| Chapter 1 | Real wages over the long run |
| Chapter 2 | Nominal wages vs consumer prices (1750 = 100) |
| Chapter 3 | Unemployment and real wages, by historical period |
| Chapter 4 | GDP growth volatility, 1700-2016 |
| Chapter 5 | Bank Rate and inflation, 1950-2016 |
| Extra page | Correlation matrix of living standards and economic indicators, and GDP per capita by historical period |

## Key findings
- **Headline figures (1209-2016):** average real wages index of 78.14, highest inflation rate of 49.66, highest unemployment rate of 15.39 and highest Bank Rate of 16.17.
- **Real wages:** stayed low and fairly flat for centuries, then rose sharply after industrialisation, especially during the twentieth century.
- **Wages vs prices:** indexing both to 1750 = 100 shows that rising nominal wages do not automatically mean rising living standards.
- **Bank Rate and inflation:** high-inflation periods often coincided with higher Bank Rates, especially in the late twentieth century. The correlation matrix shows a moderate positive relationship between the two (0.58).
- **GDP per capita:** the treemap shows the 2008-2016 and 1990-2007 periods as the largest sections.
- **Caution:** the correlation and scatter results show associations, not proof of causation.

## Tools
Power BI

## Repository contents
| File | Description |
|---|---|
| `UK_Economic_Analysis.pbix` | Power BI dashboard file |
| `Dashboard.png` | Main dashboard screenshot |
| `Dashboard 2.png` | Correlation matrix and GDP per capita treemap |


## Data
Bank of England, *A millennium of macroeconomic data for the UK* (version 3.1), available at https://www.bankofengland.co.uk/statistics/research-datasets.

The raw spreadsheet is not included because of its size. To explore the data, download it from the link above.

## Project context
University project, Master of Data Science (UWA). I designed and built the Power BI dashboard and carried out the analysis.

## Author
Janatul Ferdous | Master of Data Science, UWA | Perth, Australia
