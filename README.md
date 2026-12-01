# Corporate Innovation and Stock Returns

Final project for ACCT 3112 Accounting Data Management and Analytics.

**Live report:** https://sparkle123456.github.io/corporate-innovation-stock-returns/

## Research question

We want to figure out two things:

First, does spending more on R&D typically lead to 
a company obtaining more patents the following year?

Second, if two companies are similar in terms of 
their R&D spending as a percentage of 
revenue, scale, and profitability, 
will the one with more patents see its stock 
perform better over the following year?

## Data

We use WRDS US Patents to calculate the number of patents 
granted to U.S. companies each year from 2011 to 2019.

Use Compustat to obtain financial data 
such as R&D expenditures and total assets.

Then, use monthly return data from CRSP to compare 
the performance of individual stocks against the market.

The analysis of R&D and patents covers 4,023 companies and 20,652 annual records.
Stock return analysis also requires matching stocks with financial metrics.
Ultimately, we retained 11,021 annual records across 2,358 companies.

## Method

We use R to merge the data by company and year. 
First, match the company's R&D expenditure in the previous year with the number of patents approved in the following year, 
and then see what the relationship is between the number of patents and subsequent stock returns.
Taking patents from 2011 as an example, 
we first look at how much the company invested in R&D in 2010, 
and then examine how its stock performed from July 2012 to June 2013.
By subtracting the market's return over the same 12-month period from a stock's return, 
viewer can determine by how much it has outperformed or underperformed the market.

Data preparation is performed using dplyr. We use lm() to perform regression.
The analysis considered industry, year, and company characteristics, 
and also compared the average revenue of different patent number groups.
The charts were created using ggplot2, 
while the code and results are compiled in an R Markdown report.

## Key findings

- Companies that invest more in R&D typically obtain more patents the following year.
After accounting for differences such as company size and profitability, 
for every $10 million difference in R&D expenditure from the previous year.
The average difference in the number of patents granted the following year is approximately 1.16 (Table 5).

- Companies with more patents tend to see better stock performance over the following year.
When R&D intensity and other firm characteristics are similar, 
an additional 10 patents are associated with an approximately 0.58 percentage point higher than 
market-adjusted return over the following year (Table 7). 
This result describes the average difference between companies.
Even among the companies that obtained patents that year, 
at least half still underperformed the market in their annual records (Table 9).

## Repository contents

| File           | Description                                        |
|----------------|----------------------------------------------------|
| `analysis.Rmd` | R Markdown source code for the full analysis       |
| `index.html`   | Knitted report (renamed from the knitted HTML)     |
| `README.md`    | This file                                          |

## Live report

The knitted report is published with GitHub Pages at:
https://sparkle123456.github.io/corporate-innovation-stock-returns/
