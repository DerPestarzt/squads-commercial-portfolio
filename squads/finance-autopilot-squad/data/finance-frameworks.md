# Financial Analysis Frameworks

---

## 1. DuPont Analysis

Decomposes Return on Equity (ROE) into three components to identify performance drivers.

### Formula

```
ROE = Net Profit Margin x Asset Turnover x Equity Multiplier
ROE = (Net Income / Revenue) x (Revenue / Total Assets) x (Total Assets / Shareholders' Equity)
```

### Components

| Component | Formula | Measures |
|-----------|---------|----------|
| Net Profit Margin | Net Income / Revenue | Operational efficiency |
| Asset Turnover | Revenue / Total Assets | Asset utilization efficiency |
| Equity Multiplier | Total Assets / Equity | Financial leverage |

### Extended (5-Factor) DuPont

```
ROE = Tax Burden x Interest Burden x EBIT Margin x Asset Turnover x Equity Multiplier
ROE = (NI/EBT) x (EBT/EBIT) x (EBIT/Revenue) x (Revenue/Assets) x (Assets/Equity)
```

### Interpretation
- Improving margin → better cost management
- Improving turnover → better asset utilization
- Increasing multiplier → more leverage (higher risk)

---

## 2. Financial Ratio Analysis

### Liquidity Ratios

| Ratio | Formula | Healthy Range | Interpretation |
|-------|---------|--------------|----------------|
| Current Ratio | Current Assets / Current Liabilities | 1.5 - 3.0 | Ability to pay short-term obligations |
| Quick Ratio | (Current Assets - Inventory) / Current Liabilities | 1.0 - 2.0 | Liquid ability to pay short-term obligations |
| Cash Ratio | Cash + Equivalents / Current Liabilities | 0.5 - 1.0 | Immediate payment ability |
| Working Capital | Current Assets - Current Liabilities | Positive | Net short-term financial cushion |

### Profitability Ratios

| Ratio | Formula | Notes |
|-------|---------|-------|
| Gross Margin | Gross Profit / Revenue | Product/service profitability |
| EBITDA Margin | EBITDA / Revenue | Operational cash profitability |
| Operating Margin | EBIT / Revenue | Operating profitability |
| Net Margin | Net Income / Revenue | Bottom-line profitability |
| ROE | Net Income / Avg Shareholders' Equity | Return to shareholders |
| ROA | Net Income / Avg Total Assets | Return on all assets |
| ROIC | NOPAT / Invested Capital | Return on invested capital |

### Efficiency Ratios

| Ratio | Formula | Interpretation |
|-------|---------|----------------|
| Asset Turnover | Revenue / Avg Total Assets | Revenue per unit of assets |
| Inventory Turnover | COGS / Avg Inventory | Inventory cycles per period |
| Days Sales Outstanding (DSO) | (Avg Receivables / Revenue) x 365 | Average collection period |
| Days Payable Outstanding (DPO) | (Avg Payables / COGS) x 365 | Average payment period |
| Cash Conversion Cycle | DSO + DIO - DPO | Days to convert investment to cash |

### Leverage Ratios

| Ratio | Formula | Healthy Range | Risk |
|-------|---------|--------------|------|
| Debt-to-Equity | Total Debt / Equity | 0.5 - 2.0 (industry-dependent) | Higher = more leveraged |
| Debt-to-Assets | Total Debt / Total Assets | < 0.6 | Higher = more debt-funded |
| Interest Coverage | EBIT / Interest Expense | > 3.0 | Lower = higher default risk |
| Debt Service Coverage | EBITDA / Total Debt Service | > 1.25 | Ability to service debt |

---

## 3. Working Capital Management

### Working Capital Cycle

```
Cash → Raw Materials → WIP → Finished Goods → Receivables → Cash
```

### Key Metrics

| Metric | Formula | Target |
|--------|---------|--------|
| Working Capital | CA - CL | Positive, stable |
| Working Capital Ratio | CA / CL | 1.2 - 2.0 |
| Net Working Capital Turnover | Revenue / Avg NWC | Higher = more efficient |
| Cash Conversion Cycle | DSO + DIO - DPO | Lower = faster cash cycle |

### Optimization Strategies
- **Reduce DSO:** Tighter credit policies, faster invoicing, collection follow-up
- **Reduce DIO:** Better demand forecasting, JIT inventory, reduce slow-moving stock
- **Increase DPO:** Negotiate longer payment terms (without damaging relationships)
- **Cash pooling:** Centralize cash management across entities

---

## 4. Forecast Methods

### Quantitative Methods

| Method | Best For | Data Required | Complexity |
|--------|---------|--------------|-----------|
| Linear Trend | Steady growth | 6+ periods | Low |
| Exponential Smoothing | Short-term with recent emphasis | 12+ periods | Medium |
| Moving Average | Smoothing volatile data | 6+ periods | Low |
| Seasonal Decomposition | Seasonal patterns | 24+ periods (2 full cycles) | Medium |
| ARIMA | Complex patterns | 36+ periods | High |
| Driver-Based | Causal relationships | Driver data | Medium |

### Scenario Planning

| Scenario | Assumption Type | Use Case |
|----------|----------------|----------|
| Optimistic | +1 to +2 std dev from base | Best case planning, stretch targets |
| Base | Most likely (median/mean) | Operational planning, budgeting |
| Pessimistic | -1 to -2 std dev from base | Risk management, contingency planning |

### Confidence Intervals

```
80% CI: Base +/- 1.28 x Standard Error
95% CI: Base +/- 1.96 x Standard Error
```

Intervals widen with projection horizon:
```
SE(t) = SE(1) x sqrt(t)
```

---

## 5. Break-Even Analysis

### Formula

```
Break-Even Units = Fixed Costs / (Price per Unit - Variable Cost per Unit)
Break-Even Revenue = Fixed Costs / Contribution Margin Ratio
Contribution Margin Ratio = (Revenue - Variable Costs) / Revenue
```

### Multi-Product Break-Even

```
Weighted CM = Sum(CM_i x Sales_Mix_i)
Break-Even Units = Fixed Costs / Weighted CM
```
