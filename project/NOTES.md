## Notes

To assess how much leverage a company has that is specifically exposed to interest rate risk, you need to look beyond total debt and analyze the **structure, maturity, and rate type (fixed vs. variable)** of that leverage.

---

### 1. Key Metrics & Financial Statements to Look At

To determine rate-impacted leverage, analyze three main balance sheet and debt schedule components:

* **Short-Term Debt vs. Long-Term Debt:**
* **Short-Term Debt & Current Portion of Long-Term Debt:** Must be paid off or refinanced within 12 months, exposing the company immediately to prevailing interest rates upon refinancing.
* **Long-Term Debt:** Locked in for longer periods, but still carries risk if it has variable coupons or nears maturity.


* **Floating-Rate vs. Fixed-Rate Debt Mix:**
* Debt with variable/floating interest rates (e.g., tied to SOFR or EURIBOR) adjusts immediately with central bank rate changes.


* **Interest Coverage Ratio:**

$$\text{Interest Coverage Ratio} = \frac{\text{EBIT}}{\text{Interest Expense}}$$

Measures how easily a company can cover its interest expenses with operating earnings. A low coverage ratio indicates high vulnerability if rates rise and interest expenses escalate.
* **Net Debt to EBITDA:**

$$\text{Net Debt to EBITDA} = \frac{\text{Total Debt} - \text{Cash \& Equivalents}}{\text{EBITDA}}$$

Measures total leverage relative to cash generation capability.

---

### 2. Corresponding API Endpoint Fields & Feature Names

In financial market data APIs (such as **Financial Modeling Prep (FMP)**, **Yahoo Finance / `yfinance**`, **Alpha Vantage**, **FactSet**, or **Bloomberg**), these values appear in standard balance sheet, income statement, and financial ratio endpoints.

Below are the exact feature names and field keys typically found in financial APIs:

#### Balance Sheet Endpoint Fields

| API Feature / Field Key | Description |
| --- | --- |
| `shortTermDebt` / `currentDebt` | Debt maturing within one year (immediately subject to refinancing rates). |
| `longTermDebt` | Non-current obligation portion. |
| `totalDebt` | Sum of short-term and long-term debt. |
| `cashAndCashEquivalents` | Liquid assets used to calculate Net Debt (`totalDebt - cashAndCashEquivalents`). |
| `netDebt` | Total debt minus cash reserves. |

#### Income Statement & Key Ratios Endpoint Fields

| API Feature / Field Key | Description |
| --- | --- |
| `interestExpense` | Annual/quarterly interest costs paid on outstanding debt. |
| `ebit` / `operatingIncome` | Operating profit before interest and taxes. |
| `ebitda` | Earnings before interest, taxes, depreciation, and amortization. |
| `interestCoverage` / `interestCoverageRatio` | $\text{EBIT} / \text{Interest Expense}$ |
| `debtToEquity` / `debtEquityRatio` | Total Debt relative to Shareholder Equity. |
| `netDebtToEBITDA` | Net Debt relative to annual EBITDA. |

#### Debt Detail & Granular Fundamentals (Advanced / Premium APIs)

For precise breakdown of variable vs. fixed debt, specialized or institutional APIs (like Bloomberg, FactSet, or SEC Filings parsing APIs) expose fields like:

* `variableRateDebt` / `floatingRateDebt`
* `fixedRateDebt`
* `percentVariableDebt` ($\frac{\text{Floating Debt}}{\text{Total Debt}}$)
* `weightedAverageInterestRate` / `costOfDebt`
* `totalDebtMaturingInYear1`, `totalDebtMaturingInYear2`, etc. (Debt Maturity Profile)

---

### 3. Combining Fields to Engineer a Rate-Sensitivity Feature

When building a quantitative model or feature engineering pipeline, you can create a composite **Interest Rate Sensitivity Index** using these standard API outputs:

```py
# Engineered Rate-Sensitivity Features
refinancing_exposure = (short_term_debt + debt_maturing_1yr) / total_debt
variable_debt_ratio = floating_rate_debt / total_debt

# High values indicate severe vulnerability to rising interest rates
rate_risk_score = (refinancing_exposure + variable_debt_ratio) * (net_debt / ebitda)
```
