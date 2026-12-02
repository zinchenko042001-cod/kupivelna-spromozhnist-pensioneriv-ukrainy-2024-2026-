## Pensioners’ Purchasing Power in Ukraine (2024 - 2026)

**An interactive Tableau analytics project exploring pension trends, inflation, regional differences, and the distribution of pension payments in Ukraine.**

[View the interactive visualization on Tableau Public](https://public.tableau.com:9443/views/20242026/OverallPensionSituationinUkraine?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

---

## About the Project

An increase in the nominal value of pensions does not necessarily mean a corresponding increase in purchasing power. If prices rise at the same or a faster rate, pensioners’ ability to buy goods and services may remain unchanged or decline.

The aim of this project is to examine how average pension payments in Ukraine changed from 2024 to 2026 amid inflation, how conditions differed across regions, and how pensioners were distributed by payment amount.

The analysis is based on official statistics and is presented in two interactive Tableau Public dashboards.

## Research Questions

- Did average pension growth keep pace with inflation?
- How did the pension index change compared with the price index?
- How much did average pension amounts vary across regions?
- In which regions was the relationship between pension and price trends less favorable?
- How did the distribution of pensioners by pension payment amount change?
- How did the average pension compare with the statutory and estimated subsistence minimums?

## Dashboards

### 1. National Trends: Pensions and Inflation

The dashboard shows the overall situation in Ukraine and includes:

- inflation trends;
- changes in the average assigned pension;
- a comparison of the pension index and the price index;
- the average pension in relation to the statutory subsistence minimum;
- a comparison of the average pension with the estimated subsistence minimum, calculated using current prices.

### 2. Regional Inequality and Pension Distribution

The dashboard focuses on regional differences and the distribution of pension payments:

- a ranking of average pension amounts by region as of 01.01.2026;
- a heatmap of average pensions across nine reporting dates;
- a heatmap of the purchasing power index by region;
- the distribution of pensioners across five pension amount categories;
- changes in the number of pensioners in each category.

## Key Findings

### Average Pension and Inflation Trends

Based on the national data used:

- the average pension increased from **UAH 5,385.25** on 01.01.2024 to **UAH 6,544.62** on 01.01.2026;
- at the beginning of 2026, the average pension index was approximately **121.5**, with a base of 100 on 01.01.2024;
- the cumulative price index over the same base period was approximately **120.89**.

Thus, according to these aggregate indicators, the nominal increase in the average pension over the period was close to the cumulative increase in prices.

This comparison does not mean that every pensioner’s purchasing power increased by the same amount: the average pension may also change because of shifts in the composition of recipients and other factors.

### Comparing the Average Pension with the Statutory and Estimated Subsistence Minimums

One of the study’s key findings is the comparison of the average pension with two measures of the subsistence minimum. This revealed a substantial difference between formally exceeding the statutory social standard and comparing pension payments with the estimated cost of a standard basket of goods and services.

The statutory subsistence minimum for people who have lost their ability to work was:

- UAH 2,361 in 2024;
- UAH 2,361 in 2025;
- UAH 2,595 from January 1, 2026.

As of January 1, 2026, the average pension was **UAH 6,544.62**, approximately **2.52** times the statutory subsistence minimum. The average pension covered about **252%** of that minimum.

However, comparison with the estimated subsistence minimum at actual prices presents a different picture. Based on the available observations, the average pension did not fully cover the cost of the standard basket of goods and services. For example, coverage was approximately **86.6%** in February 2025.

Therefore, exceeding the statutory subsistence minimum does not mean that the average pension is sufficient to cover the estimated cost of basic needs. The difference between these measures demonstrates the limitations of assessing pension adequacy solely against the statutory social standard.

**Methodological note on the estimated subsistence minimum.** This study did not calculate a separate estimated subsistence minimum for each pensioner category. Instead, it used figures published online by the Federation of Trade Unions of Ukraine, based on information from the Ministry of Social Policy of Ukraine. Such data are available only for selected dates.

For comparison, the latest available average pension figure dated on or before the date of the relevant subsistence minimum calculation was used. Therefore, the coverage level is an approximate comparison, not a precise measure of the actual expenses of an individual pensioner or recipient category.

### Regional Differences

As of 01.01.2026, average pension payments varied noticeably across regions.

Among the values shown in the regional ranking:

- Kyiv City - UAH 8,981;
- Donetsk Region - UAH 8,007;
- Luhansk Region - UAH 7,481;
- Dnipropetrovsk Region - UAH 7,269;
- Ternopil Region - UAH 5,063.

These differences show that average pension payment amounts varied across regions. On their own, they do not explain differences in the cost of living or pensioners’ well-being in each region.

### Relative Purchasing Power Index

For regional comparisons, the ratio of the pension index to the price index was used.

This indicator makes it possible to assess how the relationship between average pensions and prices changed relative to the base period. It is an analytical approximation, not a direct measure of individual pensioners’ expenses.

### Distribution of Pension Payments

Five consistent categories were used to analyze the distribution of pensioners:

1. Up to UAH 3,000.
2. UAH 3,001 - 4,000.
3. UAH 4,001 - 5,000.
4. UAH 5,001 - 10,000.
5. More than UAH 10,000.

The two charts make it possible to assess both the share of each category in the total number of pensioners and the number of recipients in each group.

## Methodology

### Analysis Period

Nine reporting dates were used:

01.01.2024, 01.04.2024, 01.07.2024, 01.10.2024, 01.01.2025, 01.04.2025, 01.07.2025, 01.10.2025, and 01.01.2026.

The regional analysis covers Ukraine’s 24 regions and Kyiv City. The national figure for Ukraine is treated separately from the regional figures.

### Pension Index

For each region, the index is calculated relative to its own average pension on 01.01.2024:

`Pension Index = Current Average Pension / Base Average Pension × 100`

### Price Index

Cumulative price changes were assessed by sequentially multiplying the monthly consumer price indices.

The base value on 01.01.2024 is set at 100.

### Relative Purchasing Power Index

`Purchasing Power Index = Pension Index / Price Index × 100`

Interpretation:

- **100** - the relationship is the same as in the base period;
- **below 100** - the relationship has worsened;
- **above 100** - the relationship has improved.

This is a relative analytical indicator based on the average pension and the price index, not an estimate of the actual budget of a specific household.

### Subsistence Minimum

The project examines two different measures:

- **Statutory subsistence minimum** for people who have lost their ability to work: UAH 2,361 in 2024–2025 and UAH 2,595 from 01.01.2026.
- **Estimated subsistence minimum at actual prices** - the cost of a standard basket of goods and services, assessed using current prices.

The estimated measure does not represent the actual expenses of every pensioner. Because only a limited number of observations are available, it is used only for dates with available data; missing values are not interpolated.

For comparisons with the estimated subsistence minimum, the latest available average pension report dated on or before the relevant calculation date was used.

## Practical Recommendations

The findings indicate the need to account not only for national pension and inflation trends, but also for regional differences in changes to pensioners’ relative purchasing power.

Based on the analysis, the following areas could help improve social support approaches:

## 1. Account for regional differences when shaping pension policy.

Assessments of pension adequacy should take regional trends in pensions and consumer prices into account. Particular attention should be paid to regions where the relative purchasing power index remains below its base level. This could provide grounds for considering additional targeted support mechanisms.

## 2. Shift from assessing nominal growth to assessing real pension trends.

When evaluating the effectiveness of pension indexation, it is important to analyze not only increases in average pension amounts in hryvnias, but also how much those increases offset rising consumer prices. This approach makes it possible to better assess whether pensioners’ purchasing power has been maintained.

## 3. Make social support more targeted.

It would be useful to deepen the analysis of pensioners by payment amount, identify the lowest-income categories, and assess their vulnerability to inflation. This would make it possible to identify more effectively the population groups most in need of additional social support.

## 4. Develop regional monitoring of socioeconomic indicators.

Data on average pension amounts, consumer price indices, and the cost of the standard consumer basket should be compared regularly at the regional level. This would help identify declines in relative purchasing power in a timely manner and track the effectiveness of government measures.

## 5. Assess the effectiveness and budgetary impact of support mechanisms.

Before introducing additional pension increases or social supplements, their potential impact should be assessed, including their effect on reducing regional differences, reaching the most vulnerable pensioner categories, and the state budget.

The recommendations outline possible ways to improve pension and social policy. They require further research using data on pensioner households’ actual expenses, regional costs of living, and the distribution of pensions by amount. The findings presented here are not budget cost estimates or specific proposals concerning pension payment amounts.
## Limitations of the Study

- The average pension does not show the distribution of all individual pension payments.
- Changes in the average may depend not only on increases in payments, but also on changes in the composition of recipients.
- The overall consumer price index does not fully reflect the spending patterns of an individual pensioner.
- The statutory subsistence minimum is a regulatory measure and does not equal the actual cost of living.
- The estimated subsistence minimum is not available for every date.
- Nine reporting dates are insufficient to track all short-term fluctuations.
- Ratios between indices do not establish cause-and-effect relationships.

## Tools

- **Tableau Public** - interactive visualizations and dashboards.
- **Microsoft Excel** - data preparation, cleaning, and transformation.
- **PostgreSQL/DBeaver** - joining and working with data tables.

## Data Sources

The project uses data and regulatory materials from the following institutions:

- [Pension Fund of Ukraine - statistics on average pension amounts and the distribution of pensioners by payment amount.](https://www.pfu.gov.ua/statystyka/dani-pro-serednij-rozmir-pensijnoyi-vyplaty/)
- [State Statistics Service of Ukraine - consumer price indices.](https://stat.gov.ua/uk/datasets/zminy-tsin-taryfiv-na-spozhyvchi-tovary-posluhy)
- Federation of Trade Unions of Ukraine - estimated subsistence minimum figures at actual prices:

[Ministry of Social Policy information on the actual subsistence minimum](https://www.fpsu.org.ua/news/%D1%96%D0%BD%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%86%D1%96%D1%8F-%D0%BC%D1%96%D0%BD%D1%81%D0%BE%D1%86%D0%BF%D0%BE%D0%BB%D1%96%D1%82%D0%B8%D0%BA%D0%B8-%D1%89%D0%BE%D0%B4%D0%BE-%D1%84%D0%B0%D0%BA%D1%82%D0%B8%D1%87%D0%BD%D0%BE%D0%B3%D0%BE-%D1%80%D0%BE%D0%B7%D0%BC%D1%96%D1%80%D1%83-%D0%BF%D1%80%D0%BE%D0%B6%D0%B8%D1%82%D0%BA%D0%BE%D0%B2%D0%BE%D0%B3%D0%BE-%D0%BC%D1%96%D0%BD%D1%96%D0%BC%D1%83%D0%BC%D1%83/),

[Ministry of Social Policy information on the actual subsistence minimum at February 2025 prices](https://www.fpsu.org.ua/informatsiya-za-napryamkami-diyalnosti/sotsialnij-zakhist/27347-informatsiia-minsotspolityky-shchodo-faktychnoho-rozmiru-prozhytkovoho-minimumu-5.html),

[Ministry of Social Policy information on the actual subsistence minimum (January 2025)](https://www.fpsu.org.ua/materiali/27258-informatsiia-minsotspolityky-shchodo-faktychnoho-rozmiru-prozhytkovoho-minimumu-3-27258.html),

[Ministry of Social Policy information on the actual subsistence minimum](https://www.fpsu.org.ua/informatsiya-za-napryamkami-diyalnosti/sotsialnij-zakhist/24201-informatsiia-minsotspolityky-shchodo-faktychnoho-rozmiru-prozhytkovoho-minimumu.html),

[Ministry of Social Policy information on the actual subsistence minimum at February 2025 prices](https://www.fpsu.org.ua/informatsiya-za-napryamkami-diyalnosti/sotsialnij-zakhist/27347-informatsiia-minsotspolityky-shchodo-faktychnoho-rozmiru-prozhytkovoho-minimumu-5.html).

Legislation of Ukraine - statutory subsistence minimum amounts.

Regulatory Sources:
- [Law of Ukraine on the State Budget for 2024](https://zakon.rada.gov.ua/laws/show/3460-20#Text)
- [Law of Ukraine on the State Budget for 2025](https://zakon.rada.gov.ua/laws/show/4059-20#Text)
- [Law of Ukraine on the State Budget for 2026](https://zakon.rada.gov.ua/laws/show/4695-20#Text)
