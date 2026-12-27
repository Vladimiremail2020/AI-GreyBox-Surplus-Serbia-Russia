
# AI Adoption and Normalized Private Surplus: A Grey-Box Model for Serbia and Russia

## Supplementary Research Material

This repository contains supplementary research data, numerical calculations, and graphical visualizations associated with the scientific manuscript:

**The Institutional Context of AI Implementation in Industry and Society in the Republic of Serbia and the Russian Federation**

## 1. Research Objective

The repository supports the numerical reproducibility of a grey-box threshold adoption model developed to examine model-implied normalized private surplus associated with artificial intelligence adoption under different institutional configurations.

The analysis encompasses four country-year observations:

- Russian Federation, 2022
- Russian Federation, 2024
- Republic of Serbia, 2024
- Republic of Serbia, 2026

## 2. Repository Contents

| File | Description |
|---|---|
| [AI_Surplus_Bounds_Calculation.xlsx](./AI_Surplus_Bounds_Calculation.xlsx) | Sectoral input data, Excel formulas, numerical results, and visualization datasets |
| [greybox_function_curve.webp](./greybox_function_curve.webp) | Theoretical grey-box transfer function |
| [sectoral_dispersion.webp](./sectoral_dispersion.webp) | Sectoral heterogeneity of AI adoption |
| [surplus_bounds.webp](./surplus_bounds.webp) | Lower and upper normalized private surplus bounds |
| [surplus_interval_width.webp](./surplus_interval_width.webp) | Width of the theoretically derived surplus intervals |

## 3. Mathematical Framework

Under a threshold adoption mechanism and the assumption of a logistic distribution of adoption costs, the normalized expected private surplus is represented by:

$$
S(p_i)=-\ln(1-p_i)
$$

where:

- $p_i$ is the AI adoption rate in sector $i$, expressed as a proportion;
- $S(p_i)$ is the model-implied expected private surplus normalized by the logistic scale parameter;
- $w_i$ is the population weight of sector $i$.

The aggregate adoption rate and aggregate normalized surplus are:

$$
\bar{p}=\sum_{i=1}^{n}w_ip_i
$$

$$
S_{\mathrm{agg}}=\sum_{i=1}^{n}w_iS(p_i)
$$

subject to:

$$
\sum_{i=1}^{n}w_i=1,\qquad w_i\geq 0.
$$

The sectoral extrema are defined as:

$$
a=\min_i(p_i),\qquad b=\max_i(p_i).
$$

### Lower Bound — Jensen's Inequality

$$
S_{\min}=-\ln(1-\bar{p})
$$

### Upper Bound — Edmundson–Madansky Inequality

$$
S_{\max}=
\frac{(b-\bar{p})S(a)+(\bar{p}-a)S(b)}{b-a}
$$

### Interval Width

$$
\Delta S=S_{\max}-S_{\min}
$$

The bounds assume that the national adoption rate is a weighted average of sectoral rates within the selected statistical population.

## 4. Statistical Input Data

| Country | Year | National adoption (%) | Sectoral minimum (%) | Sectoral maximum (%) |
|---|---:|---:|---:|---:|
| Russian Federation | 2022 | 6.6 | 3.4 | 15.4 |
| Russian Federation | 2024 | 4.8 | 1.7 | 12.1 |
| Republic of Serbia | 2024 | 7.0 | 0.2 | 29.0 |
| Republic of Serbia | 2026 | 17.2 | 3.4 | 53.9 |

Nested Russian subsectors, including telecommunications and information technology, are excluded from the main-sector extrema calculation to maintain a consistent level of sectoral aggregation.

## 5. Numerical Results

| Country | Year | S_min | S_max | Interval width |
|---|---:|---:|---:|---:|
| Russian Federation | 2022 | 0.068278841 | 0.069963305 | 0.001684464 |
| Russian Federation | 2024 | 0.049190244 | 0.050478379 | 0.001288135 |
| Republic of Serbia | 2024 | 0.072570693 | 0.082395075 | 0.009824382 |
| Republic of Serbia | 2026 | 0.188742125 | 0.236745265 | 0.048003140 |

These results reproduce the updated normalized surplus bounds reported in Table 2 of the associated manuscript.

## 6. Research Visualizations

### 6.1. Grey-Box Transfer Function

![Grey-box transfer function](./greybox_function_curve.webp)

The theoretical transfer function illustrates the convex relationship between AI adoption and model-implied normalized private surplus.

### 6.2. Sectoral Heterogeneity of AI Adoption

![Sectoral heterogeneity](./sectoral_dispersion.webp)

National adoption rates are compared with the minimum and maximum adoption rates across the selected economic sectors.

### 6.3. Model-Implied Normalized Private Surplus Bounds

![Normalized surplus bounds](./surplus_bounds.webp)

The graphical representation compares the lower and upper surplus bounds across the four country-year observations.

### 6.4. Surplus Interval Width

![Surplus interval width](./surplus_interval_width.webp)

The interval width provides a model-based measure of the range between the lower and upper theoretical surplus bounds.

## 7. Excel Workbook Structure

The Excel workbook contains three worksheets:

1. **Input_Sectoral_Data** — Published national and sectoral AI adoption statistics.
2. **Model_Calculations** — Input parameters, mathematical formulas, surplus bounds, and data sources.
3. **Charts_and_Visuals** — Numerical datasets for reproducing the four research visualizations.

## 8. Numerical Reproducibility

To reproduce the calculations:

1. Download the Excel workbook.
2. Open the Input_Sectoral_Data worksheet.
3. Verify the national adoption rates and sectoral extrema.
4. Open the Model_Calculations worksheet.
5. Check the input values against the sectoral data.
6. Recalculate all formulas in Microsoft Excel.
7. Compare the results with the numerical results reported above.
8. Use the Charts_and_Visuals worksheet to reproduce the graphical representations.

No specialized programming environment is required.

## 9. Statistical Data Sources

### Russian Federation — 2022

Higher School of Economics (HSE), Digital Economy Indicators 2024, p. 203.

Statista ID: 1031985.

https://www.statista.com/statistics/1031985/

### Russian Federation — 2024

Higher School of Economics (HSE), Digital Economy Indicators 2026, Table 13.2, pp. 203–204.

https://issek.hse.ru/mirror/pubs/share/1122445658.pdf#page=205

### Republic of Serbia — 2024

Statistical Office of the Republic of Serbia, Usage of Information and Communication Technologies in the Republic of Serbia, 2024, p. 103.

Statista ID: 1548693.

https://www.statista.com/statistics/1548693/

### Republic of Serbia — 2026

Statistical Office of the Republic of Serbia, Usage of Information and Communication Technologies in the Republic of Serbia, 2026, p. 97, Table D0.

https://publikacije.stat.gov.rs/G2026/Pdf/G202616021.pdf#page=98

## 10. Methodological Limitations

The reported surplus values represent theoretically derived, normalized, model-implied economic quantities rather than directly observed monetary profits.

The intervals are mathematical bounds rather than statistical confidence intervals.

Numerical reproducibility does not constitute empirical validation of the assumed logistic distribution of adoption costs.

Differences in statistical coverage, sectoral classifications, survey populations, and reporting methodologies may limit direct international comparability.

The analysis does not establish causal relationships between institutional financing mechanisms and realized economic outcomes.

## 11. Citation

Please cite the associated scientific manuscript and this supplementary research repository when referring to the calculations or visualizations.

## 12. Research Contributor

Vladimir Pejanović

Faculty of Technical Sciences  
University of Novi Sad  
Republic of Serbia

## 13. Data and Research Integrity

The repository is intended to facilitate transparent numerical reproduction, methodological scrutiny, and independent verification of the reported model calculations.

The original statistical publications remain attributable to their respective publishers and are subject to their applicable terms of use.
