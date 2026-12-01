# Corporate Innovation and Stock Returns

Final project for ACCT 3112 (Accounting Data Management and Analytics), HKU Business School.

**Live report:** https://anum0107.github.io/anum0107.github.io-corporate-innovation-and-stock-returns-/ 

## Research question

Does the stock market correctly price the information in firms' innovation, or do innovative firms earn returns the market did not expect?

## Data

The analysis uses US patent data (patents granted 2011-2019) from WRDS, firm fundamentals from Compustat, stock returns from CRSP, and the Fama-French five factors and momentum factor from the Kenneth R. French Data Library. The licensed data are not included in this repository. They are available to HKU students through WRDS.

## Methods

- Patent efficiency: patents granted in year t-1 divided by R&D capital.
- Citation efficiency: citations to the firm's recent patents divided by past R&D.
- Portfolios formed each June (2012-2020) and held July to June; equal- and value-weighted high-minus-low returns and factor-model alphas.
- Fama-MacBeth regressions with firm controls.
- Tests of next-year profitability (ROA) and small versus large firms to assess mispricing.

All analysis is done in R and R Markdown (`innovation-report_ver4.Rmd`).

## Main findings

- Patent efficiency earns no significant return spread (-0.09% per month, t = -0.37).
- Citation efficiency earns a significant value-weighted spread of 1.20% per month (t = 2.93; alpha 0.80%, t = 2.46), but not equal-weighted or in the Fama-MacBeth regressions.
- Evidence for a mispricing explanation is limited.

## Files

- `index.html`: knitted report (the live page).
- `innovation-report_ver4.Rmd`: R Markdown source.
