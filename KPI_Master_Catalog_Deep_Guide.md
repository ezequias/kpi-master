# KPI Master Catalog - Deep Guide

## 1. What this board is

The KPI Master Catalog is a self-contained, interactive flashcard board for learning and reviewing key performance indicators.
It contains 157 cards divided into seven business domains. Each card presents:

- a KPI name;
- a plain-language description;
- a calculation formula;
- optional definitions of symbols used by the formula.

The board is designed for recall and study: a card starts with only the KPI name, category, and number. The formula and explanation are revealed by flipping or maximizing the card.

## 2. Board anatomy

### Header

The header shows the catalog title and a progress indicator. A circular and bar visualization summarizes the distribution of cards across categories.
Selecting a category segment filters the catalog and changes the central percentage display.

### Search

The search box searches KPI names, descriptions, formulas, and symbol text. Multiple words are applied as an AND-style filter:

```text
search text -> normalize whitespace -> lowercase -> require every word
```

### Category filters

| Category | Cards | Color role |
|---|---:|---|
| Accounting | 10 | `--c0` |
| Cash | 10 | `--c1` |
| CEO | 19 | `--c2` |
| SaaS | 14 | `--c3` |
| Investors | 15 | `--c4` |
| Project Management | 74 | `--c5` |
| Flow, Kanban & Agile Delivery | 15 | `--c6` |

### Card interactions

| Action | Behavior |
|---|---|
| Click or press Enter/Space | Flip a card |
| Click the category label | Filter to that category |
| Maximize | Open a larger modal with the same back face |
| Flip shown cards | Flip all currently visible cards |
| Shuffle | Randomly reorder the visible card grid |
| Search | Hide cards that do not match every search word |

The implementation uses in-page JavaScript, CSS 3D transforms, MathML formulas, and a native `<dialog>` for the maximize view.

## 3. How to read a KPI

A KPI is not just a number. For a useful dashboard, define all five parts:

1. **Purpose** - what decision the metric supports.
2. **Numerator** - the positive or measured result.
3. **Denominator** - the scale, investment, time, or population used for comparison.
4. **Time window** - daily, weekly, monthly, quarterly, or annual.
5. **Target and direction** - whether higher, lower, or closer to a defined range is better.

A ratio such as **Net Profit Margin = Net Income / Revenue** becomes operational only after the organization defines income and revenue treatment, accounting basis, period, and reporting target.
A throughput metric becomes operational only after work-item units and the clock for start and completion are unambiguous.

## 4. Category deep dive

### Accounting

Explains profitability, solvency, liquidity, asset use, and accounting-process efficiency.

| # | KPI | Purpose / measurement | Formula |
|---:|---|---|---|
| 001 | **Return on Equity (ROE)** | Measures how much profit a company generates with the money shareholders have invested. | $$\text{ROE} = \frac{\text{Net Income}}{\text{Total Equity}}$$ |
| 002 | **Working Capital Ratio** | Measures a company's ability to meet its short-term financial obligations. | $$\text{Working Capital Ratio} = \frac{\text{Current Assets}}{\text{Current Liabilities}}$$ |
| 003 | **Debt-to-Equity Ratio** | Measures the proportion of a company's financing that comes from debt versus equity. | $$\text{Debt-to-Equity Ratio} = \frac{\text{Total Debt}}{\text{Total Equity}}$$ |
| 004 | **Accounts Receivable Turnover** | Measures how quickly a company collects outstanding debts from customers. | $$\text{AR Turnover} = \frac{\text{Net Credit Sales}}{\text{Average Accounts Receivable}}$$ |
| 005 | **Accounts Payable Turnover** | Measures how quickly a company pays its suppliers. | $$\text{AP Turnover} = \frac{\text{Total Supplier Purchases}}{\text{Average Accounts Payable}}$$ |
| 006 | **Gross Profit Margin** | Measures the percentage of revenue left over after deducting the cost of goods sold. | $$\text{Gross Profit Margin} = \frac{\text{Revenue} - \text{COGS}}{\text{Revenue}}$$ |
| 007 | **Net Profit Margin** | Measures the percentage of revenue left over after deducting all expenses, including taxes. | $$\text{Net Profit Margin} = \frac{\text{Net Income}}{\text{Revenue}}$$ |
| 008 | **Invoice Processing Time** | Measures how efficiently accounting processes invoices per unit of time. | $$\text{Invoice Processing Rate} = \frac{\text{Total Invoices Processed}}{\text{Total Processing Time}}$$ |
| 009 | **Fixed Asset Turnover** | Measures how effectively a company uses its fixed assets to generate sales. | $$\text{Fixed Asset Turnover} = \frac{\text{Revenue}}{\text{Net Fixed Assets}}$$ |
| 010 | **Inventory Turnover** | Measures the number of times inventory is sold and replaced during a period. | $$\text{Inventory Turnover} = \frac{\text{COGS}}{\text{Average Inventory}}$$ |

### Cash

Measures cash generation, timing, flexibility, and the health of operating liquidity.

| # | KPI | Purpose / measurement | Formula |
|---:|---|---|---|
| 011 | **Cash Burn Rate** | Net cash spent by a company in a specific time frame. | $$\text{Cash Burn Rate} = \overline{\text{Cash Spent}}_{\text{monthly}} - \overline{\text{Cash Received}}_{\text{monthly}}$$ |
| 012 | **Average Days Delinquent (ADD)** | Measures the average number of days that payments are overdue beyond agreed payment terms. | $$\text{ADD} = \text{DSO} - \text{BPDSO}$$ |
| 013 | **Operating Cash Flow (OCF)** | Cash generated by normal daily business operations. | $$\text{OCF} = \text{Net Income} + \text{Non-Cash Expenses} - \Delta\text{Working Capital}$$ |
| 014 | **Free Cash Flow (FCF)** | Cash available after accounting for capital expenditures and interest payments. | $$\text{FCF} = \text{OCF} + \text{Interest Payments} - \text{CapEx}$$ |
| 015 | **Overdues Ratio** | Measures effectiveness in collecting cash and the quality of receivables. | $$\text{Overdues Ratio} = \frac{\text{Overdues}}{\text{Total Receivables}}$$ |
| 016 | **Days of Inventory Outstanding (DIO)** | Average number of days a company holds inventory before turning it into sales. | $$\text{DIO} = \left(\frac{\text{Average Inventory}}{\text{Annual COGS}}\right) \times 365$$ |
| 017 | **Days Sales Outstanding (DSO)** | Average number of days it takes to collect payment after a sale is made. | $$\text{DSO} = \left(\frac{\text{Average Accounts Receivable}}{\text{Annual Sales}}\right) \times 365$$ |
| 018 | **Days Payables Outstanding (DPO)** | Average number of days it takes a company to pay its suppliers. | $$\text{DPO} = \left(\frac{\text{Average Accounts Payable}}{\text{Annual COGS}}\right) \times 365$$ |
| 019 | **Cash Conversion Cycle (CCC)** | Number of days required to convert inventory investments into cash flows from sales. | $$\text{CCC} = \text{DIO} + \text{DSO} - \text{DPO}$$ |
| 020 | **Cash Reserves in Days** | Measures how long an organization could survive if cash inflows dried up immediately. | $$\text{Cash Reserves in Days} = \frac{\text{Cash Reserves}}{\overline{\text{Daily Expenses}}}$$ |

### CEO

Provides broad executive indicators spanning growth, productivity, strategy, resilience, customer concentration, and sustainability.

| # | KPI | Purpose / measurement | Formula |
|---:|---|---|---|
| 021 | **Revenue Growth** | Measures the percentage increase in revenue from one period to another. | $$\text{Revenue Growth (\%)} = \left(\frac{R_t - R_{t-1}}{R_{t-1}}\right) \times 100$$ |
| 022 | **Market Share** | Measures the company's portion of total market sales within its industry. | $$\text{Market Share (\%)} = \left(\frac{\text{Company Sales}}{\text{Total Market Sales}}\right) \times 100$$ |
| 023 | **Employee Productivity / Productivity** | Measures the overall output and efficiency of the workforce per unit of input. | $$\text{Productivity} = \frac{\text{Total Productive Output or Hours}}{\text{Total Worked Hours}}$$ |
| 024 | **Innovation Index / Innovation Rate** | Assesses the company's ability to foster innovation and drive new product revenue. | $$\text{Innovation Index (\%)} = \left(\frac{\text{Revenue from New Products}}{\text{Total Revenue}}\right) \times 100$$ |
| 025 | **Brand Equity** | Measures the perceived value and strength of the company's brand in the marketplace. | $$\text{Brand Equity} = \text{Awareness} \times \text{Perception} \times \text{Loyalty}$$ |
| 026 | **Market Expansion** | Measures the company's success in expanding into new markets or segments. | $$\text{Market Expansion (\%)} = \left(\frac{\text{Revenue from New Markets}}{\text{Total Revenue}}\right) \times 100$$ |
| 027 | **Sustainability Metrics** | Measures the company's progress in achieving environmental, social, and governance goals. | $$\text{Sustainability Score (\%)} = \left(\frac{\text{ESG Goals Achieved}}{\text{Total ESG Goals}}\right) \times 100$$ |
| 028 | **Employee Engagement** | Measures the level of employee satisfaction, commitment, and motivation. | $$\text{Engagement Score} = \frac{1}{N} \sum_{i=1}^{N} S_i$$ |
| 029 | **Employee Turnover / Staff Turnover Rate** | Measures the rate at which employees leave the company during a period. | $$\text{Turnover Rate (\%)} = \left(\frac{\text{Employees Departed}}{\overline{\text{Headcount}}}\right) \times 100$$ |
| 030 | **Cash Flow** | Measures total net cash inflows and outflows of the company during a given period. | $$\text{Net Cash Flow} = \text{OCF} + \text{ICF} + \text{FCF}_{\text{financing}}$$ |
| 031 | **Revenue Realization** | Measures how much projected revenue from initiatives is actually generated on schedule. | $$\text{Revenue Realization (\%)} = \left(\frac{\text{Actual Revenue}}{\text{Forecasted Revenue}}\right) \times 100$$ |
| 032 | **Project Strategic Alignment** | The proportion of budget or initiatives directly mapped to core strategic goals. | $$\text{Strategic Alignment (\%)} = \left(\frac{\text{Strategically Aligned Budget}}{\text{Total Budget}}\right) \times 100$$ |
| 033 | **Project Portfolio Performance** | Aggregate measure of how well active initiatives meet schedule, budget, and value targets. | $$\text{Portfolio Performance (\%)} = \left(\frac{\text{Projects Meeting Baseline}}{\text{Total Active Portfolio Projects}}\right) \times 100$$ |
| 034 | **Business Value Added** | Quantifies net tangible and intangible value created above total delivery cost. | $$\text{BVA} = \text{Total Realized Value} - \text{Total Cost}$$ |
| 035 | **Organizational Change Adoption** | Percentage of impacted employees actively using new workflows, tools, or processes. | $$\text{Adoption Rate (\%)} = \left(\frac{\text{Active Adopters}}{\text{Total Target Users}}\right) \times 100$$ |
| 036 | **Business Process Improvement** | Percentage reduction in cycle time, cost, or error rate after process redesign. | $$\text{Improvement (\%)} = \left(\frac{M_{\text{baseline}} - M_{\text{post}}}{M_{\text{baseline}}}\right) \times 100$$ |
| 037 | **Environmental Impact** | Quantifies the ecological footprint of operations (carbon emissions, waste, energy). | $$\text{Footprint} = \sum_{i=1}^{n} \left(Q_i \times EF_i\right)$$ |
| 038 | **Social Impact** | Measures positive or negative effects created for communities, workforce equity, and society. | $$\text{SROI} = \frac{\text{Monetized Social Value}}{\text{Total Investment}}$$ |
| 039 | **Intellectual Property Created** | Counts patents, trademarks, copyrights, or proprietary frameworks produced. | $$\text{IP}_{\text{total}} = N_{\text{patents}} + N_{\text{copyrights}} + N_{\text{proprietary}}$$ |

### SaaS

Covers subscription economics, customer retention, recurring revenue, growth efficiency, and usage economics.

| # | KPI | Purpose / measurement | Formula |
|---:|---|---|---|
| 040 | **Customer Churn Rate** | Percentage of customers lost in a given time frame. | $$\text{Churn Rate (\%)} = \left(\frac{\text{Customers Lost}}{C_0}\right) \times 100$$ |
| 041 | **New Buyer Growth Rate** | Speed at which a business gains new customers over defined periods of time. | $$\text{Buyer Growth (\%)} = \left(\frac{B_t - B_{t-1}}{B_{t-1}}\right) \times 100$$ |
| 042 | **Lifetime Value (LTV / CLV)** | Total revenue expected from a single customer over their entire retention period. | $$\text{CLV} = \overline{\text{Purchase Value}} \times \text{Purchase Frequency} \times \text{Customer Lifespan}$$ |
| 043 | **Customer Acquisition Costs (CAC)** | Total sales and marketing money spent to acquire a single new customer. | $$\text{CAC} = \frac{\text{Sales \& Marketing Spend}}{\text{New Customers Acquired}}$$ |
| 044 | **Average Revenue Per User (ARPU)** | Average revenue generated per active customer. | $$\text{ARPU} = \frac{\text{Total Revenue}}{\text{Total Active Customers}}$$ |
| 045 | **Runway** | Amount of time (in months) a startup or business can operate before running out of cash. | $$\text{Runway} = \frac{\text{Current Cash Balance}}{\text{Monthly Burn Rate}}$$ |
| 046 | **ARR Per FTE** | Measures how efficiently the company generates Annual Recurring Revenue per full-time employee. | $$\text{ARR per FTE} = \frac{\text{ARR}}{\text{FTE}}$$ |
| 047 | **SaaS Quick Ratio** | Compares recurring revenue added (new + expansion) versus revenue lost (churn + contraction). | $$\text{SaaS Quick Ratio} = \frac{\text{MRR}_{\text{new}} + \text{MRR}_{\text{expansion}}}{\text{MRR}_{\text{churn}} + \text{MRR}_{\text{contraction}}}$$ |
| 048 | **Monthly Recurring Revenue (MRR)** | Predictable monthly revenue from all active subscription customers. | $$\text{MRR} = N_{\text{customers}} \times \overline{\text{Billed Amount}}$$ |
| 049 | **Total Addressable Market (TAM)** | Total market demand or revenue opportunity available for a product or service. | $$\text{TAM} = \text{ACV} \times N_{\text{potential clients}}$$ |
| 050 | **Customer Satisfaction (CSAT)** | Measures how well products or deliverables meet client expectations. | $$\text{CSAT (\%)} = \left(\frac{\text{Positive Responses}}{\text{Total Survey Responses}}\right) \times 100$$ |
| 051 | **Customer Effort Score (CES)** | Measures how much effort a customer exerts to use a product or resolve an issue. | $$\text{CES} = \frac{1}{N} \sum_{i=1}^{N} E_i$$ |
| 052 | **Feature Usage Index** | Measures the adoption rate of newly delivered product features among active users. | $$\text{Feature Adoption (\%)} = \left(\frac{\text{Active Feature Users}}{\text{Total Active Users}}\right) \times 100$$ |
| 053 | **Time to Market** | Total elapsed time from product conception until launch to customers. | $$\text{TTM} = t_{\text{launch}} - t_{\text{kickoff}}$$ |

### Investors

Focuses on valuation, shareholder return, capital efficiency, risk-adjusted performance, and ESG-related value.

| # | KPI | Purpose / measurement | Formula |
|---:|---|---|---|
| 054 | **Return on Investment (ROI)** | Measures how much net gain was generated compared to the cost of investment. | $$\text{ROI (\%)} = \left(\frac{\text{Net Gain} - \text{Cost of Investment}}{\text{Cost of Investment}}\right) \times 100$$ |
| 055 | **Dividend Payout Ratio** | Proportion of earnings paid out to shareholders as dividends. | $$\text{Dividend Payout Ratio (\%)} = \left(\frac{\text{Total Dividends}}{\text{Net Income}}\right) \times 100$$ |
| 056 | **Earnings Per Share (EPS)** | Company's net profit allocated to each outstanding share of common stock. | $$\text{EPS} = \frac{\text{Net Income}}{\overline{\text{Outstanding Shares}}}$$ |
| 057 | **Price-to-Earnings (P/E) Ratio** | Measures a company's current share price relative to its per-share earnings. | $$\text{P/E} = \frac{\text{Market Price per Share}}{\text{EPS}}$$ |
| 058 | **Dividend Yield** | Annual dividend income expressed as a percentage of the stock's current market price. | $$\text{Dividend Yield (\%)} = \left(\frac{\text{Annual Dividend per Share}}{\text{Market Price per Share}}\right) \times 100$$ |
| 059 | **Share Buyback Ratio** | Reflects commitment to returning capital to shareholders by repurchasing outstanding shares. | $$\text{Buyback Ratio (\%)} = \left(\frac{\text{Value of Shares Repurchased}}{\text{Market Capitalization}}\right) \times 100$$ |
| 060 | **Current Ratio** | Measures a company's ability to pay short-term liabilities with short-term assets. | $$\text{Current Ratio} = \frac{\text{Current Assets}}{\text{Current Liabilities}}$$ |
| 061 | **Quick Ratio (Acid-Test)** | Measures a company's ability to pay current liabilities using its most liquid assets (excluding inventory). | $$\text{Quick Ratio} = \frac{\text{Current Assets} - \text{Inventories}}{\text{Current Liabilities}}$$ |
| 062 | **Gross Margin Ratio** | Measures the core profitability of a company's goods or services before overhead. | $$\text{Gross Margin (\%)} = \left(\frac{\text{Revenue} - \text{COGS}}{\text{Revenue}}\right) \times 100$$ |
| 063 | **Net Promoter Score (NPS)** | Measures customer loyalty and brand advocacy on a -100 to +100 scale. | $$\text{NPS} = \%\text{Promoters} - \%\text{Detractors}$$ |
| 064 | **Net Present Value (NPV)** | Difference between the present value of cash inflows and outflows over a project's lifespan. | $$\text{NPV} = \sum_{t=1}^{n} \frac{C_t}{(1 + r)^t} - C_0$$ |
| 065 | **Internal Rate of Return (IRR)** | Discount rate at which the Net Present Value (NPV) of all cash flows equals zero. | $$\sum_{t=1}^{n} \frac{C_t}{(1 + \text{IRR})^t} - C_0 = 0$$ |
| 066 | **Payback Period** | Time required for cumulative cash inflows to recover the initial investment cost. | $$\text{Payback Period} = \frac{C_0}{\overline{C}_{\text{annual}}}$$ |
| 067 | **Benefit-Cost Ratio (BCR)** | Compares the present value of expected benefits to the present value of costs (> 1.0 indicates positive value). | $$\text{BCR} = \frac{\text{PV}(\text{Benefits})}{\text{PV}(\text{Costs})}$$ |
| 068 | **Project Profitability Index (PPI)** | Measures value created per unit of investment by comparing present value of future cash flows to initial cost. | $$\text{PPI} = \frac{\text{NPV} + C_0}{C_0}$$ |

### Project Management

Provides a broad delivery-control vocabulary: scope, schedule, cost, risk, quality, resources, stakeholders, procurement, benefits, and portfolio performance.

| # | KPI | Purpose / measurement | Formula |
|---:|---|---|---|
| 069 | **Schedule Variance (SV)** | Measures how much ahead or behind schedule a project is in monetary terms. | $$\text{SV} = \text{EV} - \text{PV}$$ |
| 070 | **Cost Variance (CV)** | Measures budget performance by comparing the value of work completed against actual money spent. | $$\text{CV} = \text{EV} - \text{AC}$$ |
| 071 | **Cost Performance Index (CPI)** | Measures the cost efficiency of budgeted resources (>= 1.0 means on or under budget). | $$\text{CPI} = \frac{\text{EV}}{\text{AC}}$$ |
| 072 | **Schedule Performance Index (SPI)** | Measures schedule efficiency (>= 1.0 means on or ahead of schedule). | $$\text{SPI} = \frac{\text{EV}}{\text{PV}}$$ |
| 073 | **Scope Creep** | Measures uncontrolled or unapproved growth in a project's scope after it begins. | $$\text{Scope Creep (\%)} = \left(\frac{\Delta \text{Scope}_{\text{unapproved}}}{\text{Scope}_{\text{baseline}}}\right) \times 100$$ |
| 074 | **Resource Utilization** | The percentage of a team member's available working time spent on billable or productive project tasks. | $$\text{Utilization (\%)} = \left(\frac{H_{\text{project}}}{H_{\text{available}}}\right) \times 100$$ |
| 075 | **Earned Value (EV)** | The budgeted value of the work actually completed up to a specific point in time. | $$\text{EV} = \%\text{Complete}_{\text{actual}} \times \text{BAC}$$ |
| 076 | **Planned Value (PV)** | The authorized budget assigned to scheduled work to be accomplished as of a given date. | $$\text{PV} = \%\text{Complete}_{\text{planned}} \times \text{BAC}$$ |
| 077 | **Actual Cost (AC)** | The total actual cost incurred and recorded in accomplishing work performed during a given time period. | $$\text{AC} = \sum_{i=1}^{n} \left(C_{\text{direct}, i} + C_{\text{indirect}, i}\right)$$ |
| 078 | **Estimate at Completion (EAC)** | The expected total cost of completing all project work based on current performance. | $$\text{EAC} = \frac{\text{BAC}}{\text{CPI}}$$ |
| 079 | **Estimate to Complete (ETC)** | The expected additional cost needed to finish all remaining project work. | $$\text{ETC} = \text{EAC} - \text{AC}$$ |
| 080 | **Variance at Completion (VAC)** | The projected budget surplus or deficit at the end of the project. | $$\text{VAC} = \text{BAC} - \text{EAC}$$ |
| 081 | **To-Complete Performance Index (TCPI)** | The cost efficiency required on remaining work to meet a specified budget goal (BAC or EAC). | $$\text{TCPI} = \frac{\text{BAC} - \text{EV}}{\text{BAC} - \text{AC}}$$ |
| 082 | **Project Health** | A composite indicator (often RAG: Red, Amber, Green) summarizing overall status across scope, schedule, budget, and risk. | $$\text{Health Score} = \sum_{i=1}^{n} w_i \cdot S_i$$ |
| 083 | **Quality Metrics** | Quantitative measures used to evaluate whether project deliverables meet defined acceptance criteria and standards. | $$\text{Quality Pass Rate (\%)} = \left(\frac{D_{\text{passed}}}{D_{\text{inspected}}}\right) \times 100$$ |
| 084 | **Risk Impact** | The severity of the effect on project objectives (cost, time, scope, quality) if an identified risk occurs. | $$\text{Risk Impact} = \Delta C_{\text{loss}} \quad \text{or} \quad \Delta T_{\text{delay}}$$ |
| 085 | **Milestone Trend Analysis** | Tracks changes in estimated milestone completion dates across reporting periods to detect schedule slippage early. | $$\Delta t_{\text{milestone}} = t_{\text{forecast}} - t_{\text{baseline}}$$ |
| 086 | **Requirement Stability Index (RSI)** | Measures how stable project requirements remain over time relative to the initial baseline. | $$\text{RSI} = 1 - \frac{R_{\text{added}} + R_{\text{modified}} + R_{\text{deleted}}}{R_{\text{initial}}}$$ |
| 087 | **Rework Effort** | The amount of time or labor spent redoing or fixing work that failed to meet requirements the first time. | $$\text{Rework Effort (\%)} = \left(\frac{H_{\text{rework}}}{H_{\text{total}}}\right) \times 100$$ |
| 088 | **Change Request Volume** | The total number of formal change requests submitted during a project or reporting period. | $$V_{\text{CR}} = \sum_{t=1}^{T} \text{CR}_t$$ |
| 089 | **Overdue Tasks** | The number or percentage of scheduled tasks that have passed their due date without completion. | $$\text{Overdue Rate (\%)} = \left(\frac{N_{\text{overdue}}}{N_{\text{total}}}\right) \times 100$$ |
| 090 | **Team Satisfaction** | Measures morale, engagement, and satisfaction among members of the project delivery team. | $$\text{Team Satisfaction} = \frac{1}{N} \sum_{i=1}^{N} R_i$$ |
| 091 | **Stakeholder Satisfaction** | Measures the approval level of internal and external stakeholders regarding project communication and outcomes. | $$\text{Stakeholder Satisfaction (\%)} = \left(\frac{N_{\text{satisfied}}}{N_{\text{surveyed}}}\right) \times 100$$ |
| 092 | **Task Completion Rate** | The proportion of assigned tasks completed within a specific timeframe or sprint. | $$\text{Completion Rate (\%)} = \left(\frac{N_{\text{completed}}}{N_{\text{assigned}}}\right) \times 100$$ |
| 093 | **Budget Consumption Rate** | The percentage of the total approved budget spent to date. | $$\text{Burn (\%)} = \left(\frac{\text{AC}}{\text{BAC}}\right) \times 100$$ |
| 094 | **Deliverables Submitted On Time** | The percentage of project deliverables handed over on or before their agreed baseline deadlines. | $$\text{OTD (\%)} = \left(\frac{D_{\text{on-time}}}{D_{\text{due}}}\right) \times 100$$ |
| 095 | **Defect Density** | The number of confirmed defects found in a deliverable relative to its size. | $$\rho_{\text{defect}} = \frac{N_{\text{defects}}}{\text{Size}}$$ |
| 096 | **Defect Removal Efficiency (DRE)** | The percentage of defects caught and resolved before delivery compared to total defects found. | $$\text{DRE (\%)} = \left(\frac{D_{\text{pre}}}{D_{\text{pre}} + D_{\text{post}}}\right) \times 100$$ |
| 097 | **Project Management Cost** | The ratio of budget spent specifically on project management activities versus total project cost. | $$\text{PM Cost (\%)} = \left(\frac{C_{\text{PM}}}{C_{\text{total}}}\right) \times 100$$ |
| 098 | **Operational Efficiency** | Measures how well a project converts inputs (time, money, labor) into output deliverables with minimal waste. | $$\eta_{\text{op}} = \left(\frac{C_{\text{planned output}}}{C_{\text{actual input}}}\right) \times 100$$ |
| 099 | **Resource Allocation Efficiency** | Measures how accurately actual resource hours align with planned resource allocations. | $$\eta_{\text{alloc}} = \left(1 - \frac{\|H_{\text{actual}} - H_{\text{planned}}\|}{H_{\text{planned}}}\right) \times 100$$ |
| 100 | **Cost Per Unit of Output** | The average expenditure incurred to produce a single deliverable, feature, or unit of work. | $$C_{\text{unit}} = \frac{C_{\text{total}}}{U_{\text{produced}}}$$ |
| 101 | **Resource Capability** | Measures the percentage of required project skill sets actively covered by the assigned team. | $$\text{Capability (\%)} = \left(\frac{K_{\text{covered}}}{K_{\text{required}}}\right) \times 100$$ |
| 102 | **Team Cohesion** | Evaluates how effectively team members collaborate, trust one another, and align toward shared goals. | $$\text{Cohesion (\%)} = \left(\frac{\sum_{i=1}^{N} S_i}{S_{\max}}\right) \times 100$$ |
| 103 | **Project Knowledge Utilization** | Measures how frequently documented templates, lessons learned, and repositories are reused in active work. | $$\text{Knowledge Utilization (\%)} = \left(\frac{T_{\text{reused}}}{T_{\text{applicable}}}\right) \times 100$$ |
| 104 | **Training Effectiveness** | Measures the measurable improvement in team performance or skill competency after project training. | $$\text{Training Gain (\%)} = \left(\frac{S_{\text{post}} - S_{\text{pre}}}{S_{\text{pre}}}\right) \times 100$$ |
| 105 | **Communication Effectiveness** | Measures whether project updates reach stakeholders accurately, on time, and without misunderstandings. | $$\text{Comm. Effectiveness (\%)} = \left(\frac{M_{\text{effective}}}{M_{\text{planned}}}\right) \times 100$$ |
| 106 | **Stakeholder Engagement** | Tracks the active participation rate of key stakeholders in governance reviews, feedback sessions, and approvals. | $$\text{Engagement (\%)} = \left(\frac{N_{\text{active}}}{N_{\text{key}}}\right) \times 100$$ |
| 107 | **Risk Severity** | A composite score measuring the criticality of a risk based on its likelihood and potential impact. | $$\text{Severity} = P \times I$$ |
| 108 | **Risk Exposure (EMV)** | The expected monetary or schedule loss from a risk, weighted by its probability of occurrence. | $$\text{EMV} = P \times \text{Impact}_{\$}$$ |
| 109 | **Risk Management Maturity** | Assesses how structured, proactive, and repeatable an organization's project risk processes are (typically Level 1–5). | $$M_{\text{risk}} = \frac{1}{k} \sum_{j=1}^{k} L_j$$ |
| 110 | **Risk Response Effectiveness** | The percentage of materialized or mitigated risks whose response plans successfully prevented or contained impact. | $$\text{Response Eff. (\%)} = \left(\frac{R_{\text{contained}}}{R_{\text{materialized}}}\right) \times 100$$ |
| 111 | **Safety Incident Rate** | Measures the frequency of workplace injuries or safety incidents per standardized hours worked (OSHA 200,000-hour base). | $$\text{TRIR} = \frac{N_{\text{incidents}} \times 2 \times 10^5}{H_{\text{worked}}}$$ |
| 112 | **Compliance Level** | The percentage of regulatory, legal, and internal governance requirements met by the project. | $$\text{Compliance (\%)} = \left(\frac{A_{\text{compliant}}}{A_{\text{total}}}\right) \times 100$$ |
| 113 | **Cost of Non-Conformance** | All costs incurred because a project failed to meet quality or compliance standards (rework, penalties, scrap, warranty). | $$\text{CoNC} = C_{\text{internal failure}} + C_{\text{external failure}}$$ |
| 114 | **Project Complexity** | Quantifies the structural, technical, and stakeholder intricacy of a project to calibrate governance and risk buffers. | $$\text{Complexity} = \sum_{i=1}^{n} w_i \cdot F_i$$ |
| 115 | **Agility Index** | Measures a team's responsiveness to change, iterative delivery cadence, and adherence to agile practices. | $$\text{Agility (\%)} = \left(\frac{C_{\text{met}}}{C_{\text{total}}}\right) \times 100$$ |
| 116 | **Maturity Level** | Evaluates the overall capability and standardization of project delivery processes (e.g., CMMI Levels 1 to 5). | $$\text{Maturity} = \min_{i} \left(L_i\right)$$ |
| 117 | **Project Dependency** | Tracks the ratio of tasks or milestones blocked by or reliant on external teams or other projects. | $$\text{Dependency (\%)} = \left(\frac{T_{\text{external dep.}}}{T_{\text{total}}}\right) \times 100$$ |
| 118 | **Project Integration** | Measures how smoothly sub-systems, workstreams, or cross-functional deliverables combine without integration failures. | $$\text{Integration (\%)} = \left(\frac{I_{\text{successful}}}{I_{\text{planned}}}\right) \times 100$$ |
| 119 | **Knowledge Management Efficiency** | Measures the speed and consistency with which project teams capture and document institutional knowledge. | $$\text{KM Efficiency (\%)} = \left(\frac{D_{\text{documented}}}{D_{\text{completed}}}\right) \times 100$$ |
| 120 | **Vendor Performance** | Evaluates external suppliers based on on-time delivery, quality compliance, and SLA adherence. | $$\text{Vendor Score} = w_1 \text{OTD} + w_2 \text{Quality} + w_3 \text{Cost}$$ |
| 121 | **Procurement Efficiency** | Measures the speed and cost-effectiveness of sourcing, contracting, and onboarding project vendors or materials. | $$\overline{T}_{\text{proc}} = \frac{1}{N} \sum_{i=1}^{N} \left(t_{\text{signed}, i} - t_{\text{req}, i}\right)$$ |
| 122 | **Contract Compliance** | The percentage of contractual obligations, SLAs, and milestones fulfilled according to signed agreements. | $$\text{Contract Compliance (\%)} = \left(\frac{\text{SLA}_{\text{met}}}{\text{SLA}_{\text{total}}}\right) \times 100$$ |
| 123 | **Software Quality** | Measures the overall reliability, maintainability, and defect-free performance of delivered software. | $$\text{SQI} = 100 - \left(\frac{\sum w_i D_i}{\text{Size}} \times 100\right)$$ |
| 124 | **IT Infrastructure Stability** | Measures the uptime and availability of servers, environments, and networks supporting project delivery. | $$\text{Availability (\%)} = \left(\frac{T_{\text{total}} - T_{\text{downtime}}}{T_{\text{total}}}\right) \times 100$$ |
| 125 | **Data Quality** | Measures the accuracy, completeness, and consistency of project or migrated data records. | $$\text{Data Quality (\%)} = \left(\frac{R_{\text{valid}}}{R_{\text{audited}}}\right) \times 100$$ |
| 126 | **Cybersecurity Effectiveness** | Measures how well security controls prevent, detect, and remediate vulnerabilities in project deliverables. | $$\text{Remediation Rate (\%)} = \left(\frac{V_{\text{patched on time}}}{V_{\text{critical found}}}\right) \times 100$$ |
| 127 | **Technical Debt** | The implied future cost of rework caused by choosing an expedient, suboptimal solution instead of a cleaner design. | $$\text{TDR (\%)} = \left(\frac{C_{\text{remediation}}}{C_{\text{development}}}\right) \times 100$$ |
| 128 | **System Usability Score (SUS)** | A standardized 0–100 score measuring how intuitive and easy to use a system is for end users. | $$\text{SUS} = 2.5 \left[\sum_{i \in \text{odd}} (q_i - 1) + \sum_{j \in \text{even}} (5 - q_j)\right]$$ |
| 129 | **User Acceptance Testing (UAT) Success Rate** | The percentage of UAT test cases passed by end users or clients prior to production sign-off. | $$\text{UAT Pass (\%)} = \left(\frac{TC_{\text{passed}}}{TC_{\text{executed}}}\right) \times 100$$ |
| 130 | **Function Point Productivity** | Measures software development output by dividing delivered functional size (Function Points) by effort expended. | $$P_{\text{FP}} = \frac{\text{FP}_{\text{delivered}}}{E_{\text{person-hours}}}$$ |
| 131 | **Code Review Coverage** | The percentage of committed code changes peer-reviewed before merging into the main codebase. | $$\text{Review Coverage (\%)} = \left(\frac{\text{PR}_{\text{reviewed}}}{\text{PR}_{\text{merged}}}\right) \times 100$$ |
| 132 | **Deployment Frequency** | How often a team successfully releases code or product updates to production or end users. | $$f_{\text{deploy}} = \frac{N_{\text{deployments}}}{\Delta T}$$ |
| 133 | **Change Failure Rate (CFR)** | The percentage of production deployments or changes that result in a failure requiring rollback, hotfix, or patch. | $$\text{CFR (\%)} = \left(\frac{N_{\text{failed deployments}}}{N_{\text{total deployments}}}\right) \times 100$$ |
| 134 | **Mean Time to Recovery (MTTR)** | The average time required to restore normal service after a system failure or production incident occurs. | $$\text{MTTR} = \frac{T_{\text{unplanned downtime}}}{N_{\text{incidents}}}$$ |
| 135 | **Project Flexibility** | Measures the project's capacity to absorb scope, priority, or resource changes without major cost or schedule disruption. | $$\text{Flexibility (\%)} = \left(\frac{\text{CR}_{\text{absorbed in baseline}}}{\text{CR}_{\text{approved}}}\right) \times 100$$ |
| 136 | **Scope Realization** | The percentage of planned baseline scope items actually delivered and accepted at project closure. | $$\text{Scope Realization (\%)} = \left(\frac{S_{\text{accepted}}}{S_{\text{baseline}}}\right) \times 100$$ |
| 137 | **Project Management Office (PMO) Maturity** | Evaluates how standardized, governed, and value-driven an organization's PMO practices are (typically Level 1–5). | $$M_{\text{PMO}} = \frac{1}{k} \sum_{j=1}^{k} D_j$$ |
| 138 | **Project Culture** | Assesses psychological safety, accountability, transparency, and continuous learning within the project environment. | $$\text{Culture (\%)} = \left(\frac{\sum_{i=1}^{N} C_i}{C_{\max}}\right) \times 100$$ |
| 139 | **Lessons Learned Effectiveness** | Measures how effectively documented lessons from past projects prevent recurring issues in new projects. | $$\text{Lessons Eff. (\%)} = \left(\frac{L_{\text{applied}}}{L_{\text{logged}}}\right) \times 100$$ |
| 140 | **Project Cycle Time** | The average time required to move a project task or deliverable from active start to completion. | $$\overline{\text{CT}}_{\text{proj}} = \frac{1}{N} \sum_{i=1}^{N} \left(t_{\text{end}, i} - t_{\text{start}, i}\right)$$ |
| 141 | **Process Efficiency** | The ratio of active value-adding work time to total lead time (including wait and queue times). | $$\eta_{\text{process}} = \left(\frac{T_{\text{value-added}}}{T_{\text{lead}}}\right) \times 100$$ |
| 142 | **Return on Investment (ROI - Project Level)** | Measures the net financial return generated by a project relative to its total cost. | $$\text{ROI}_{\text{proj}} (\%) = \left(\frac{B_{\text{net}} - C_{\text{project}}}{C_{\text{project}}}\right) \times 100$$ |

### Flow, Kanban & Agile Delivery

Measures the movement of work, queueing, flow efficiency, iteration performance, throughput, and predictable delivery.

| # | KPI | Purpose / measurement | Formula |
|---:|---|---|---|
| 143 | **Lead Time** | Total elapsed time from the moment a work item or customer request is created/committed to the backlog until it is fully delivered to production. | $$\text{LT} = t_{\text{delivery}} - t_{\text{request}}$$ |
| 144 | **Cycle Time** | Active elapsed time from when a team begins actively working on an item until it is ready for delivery. | $$\overline{\text{CT}} = \frac{1}{N} \sum_{i=1}^{N} \left(t_{\text{done}, i} - t_{\text{start}, i}\right)$$ |
| 145 | **Throughput** | The total number of work items, user stories, or deliverables completed per unit of time (day, week, or sprint). | $$\lambda = \frac{N_{\text{completed}}}{\Delta T}$$ |
| 146 | **Work in Progress (WIP)** | The total number of work items that have been started but are not yet finished at a given point in time. | $$\text{WIP} = \lambda \times \overline{\text{CT}} \quad (\text{Little's Law})$$ |
| 147 | **Team Capacity** | The total productive effort (in hours, days, or story points) a team has available to commit during a sprint or planning period. | $$\text{Capacity} = \sum_{i=1}^{M} \left(D_i \times f_{\text{focus}}\right)$$ |
| 148 | **Cadence (Delivery Pace / Velocity)** | The regular, predictable rhythm and average rate of work completed per fixed timebox or iteration. | $$\overline{V} = \frac{1}{k} \sum_{s=1}^{k} P_s$$ |
| 149 | **Flow Efficiency** | The percentage of total lead time spent actively working on an item versus waiting in queues or blocked states. | $$\eta_{\text{flow}} = \left(\frac{T_{\text{touch}}}{\text{LT}}\right) \times 100$$ |
| 150 | **Work Item Age (Aging WIP)** | The total elapsed time an unfinished item has spent in progress since work first started on it. | $$\text{Age}_i = t_{\text{now}} - t_{\text{start}, i}$$ |
| 151 | **Queue Time (Wait Time)** | The total non-value-adding time a work item sits idle waiting between active workflow stages. | $$T_{\text{queue}} = \text{LT} - T_{\text{touch}}$$ |
| 152 | **Flow Load** | Measures the balance between incoming demand and existing work in progress across active value streams. | $$\text{Flow Load} = \text{WIP}_{\text{active}} + Q_{\text{committed}}$$ |
| 153 | **Flow Distribution** | The percentage breakdown of completed work across categories (e.g., Features, Defects, Technical Debt, Risks) over a period. | $$\text{Dist}_c (\%) = \left(\frac{N_c}{N_{\text{total}}}\right) \times 100$$ |
| 154 | **Blocked Time Rate** | The proportion of total cycle time during which work items are stalled due to external dependencies or impediments. | $$\text{Blocked Rate (\%)} = \left(\frac{T_{\text{blocked}}}{\text{CT}}\right) \times 100$$ |
| 155 | **Commitment Reliability (Say-Do Ratio)** | Measures how reliably a team delivers the work it committed to at the start of an iteration or cadence. | $$\text{Say-Do (\%)} = \left(\frac{W_{\text{completed}}}{W_{\text{committed}}}\right) \times 100$$ |
| 156 | **Sprint / Iteration Burndown Rate** | Tracks the daily rate at which remaining planned work is completed across an iteration. | $$r_{\text{burn}} = \frac{W_0 - W_t}{\Delta t}$$ |
| 157 | **Takt Time** | The maximum allowable pace or time per unit required to complete work items to match customer demand. | $$T_{\text{takt}} = \frac{T_{\text{available}}}{D_{\text{customer}}}$$ |

## 5. KPI governance checklist

- **Name**: use one stable metric name across reports.
- **Definition**: document inclusion and exclusion rules.
- **Formula**: use the exact expression and version it.
- **Source**: identify the system, table, owner, and refresh cadence.
- **Aggregation**: define sum, average, weighted average, median, or end-of-period value.
- **Period**: define the reporting interval and cut-off time.
- **Unit**: use currency, percentage, count, time, points, or per-unit values consistently.
- **Direction**: specify whether higher or lower is better.
- **Target**: set an actionable threshold rather than a decorative benchmark.
- **Segmentation**: preserve the dimensions needed for diagnosis.
- **Baseline**: compare against plan, prior period, forecast, peer, or control limit.
- **Owner**: assign a person responsible for data quality and action.

## 6. Using the board well

### For study

Use the front of a card as a recall prompt. State the formula aloud, then flip the card. Shuffle the cards and filter one category at a time.

### For a leadership review

Start with outcomes, then move to drivers:

```text
Strategic outcome
  -> customer or financial result
  -> operational process result
  -> activity or control indicator
```

For example, a retention objective may be examined through churn, product usage, customer health, service quality, and expansion.

### For project delivery

Combine earned-value, schedule, cost, quality, risk, benefit, and resource metrics. Avoid measuring only task completion: completion can be green while scope, risk, cost, or benefit realization is deteriorating.

### For SaaS

Separate growth, retention, monetization, engagement, and efficiency. A high growth rate may conceal low retention; strong gross margin may coexist with weak payback or excessive acquisition spend.

### For cash

Link cash metrics to the timing of sales, collections, purchasing, supplier payments, wages, taxes, debt service, and investment.
Profit metrics alone do not establish short-term liquidity.

## 7. Interpretation cautions

- **Ratios can improve for the wrong reason.** A denominator change may improve a ratio even when absolute performance deteriorates.
- **Averages can hide distribution.** Use medians, percentiles, cohorts, and segments where relevant.
- **Survivorship and cut-off effects can distort values.** Define the population and snapshot point.
- **Metrics can create incentives.** Local optimization may improve the KPI while damaging the system.
- **No KPI is self-contained.** Use balancing indicators to prevent gaming.
- **Correlation is not causation.** A driver metric may lead a result but not cause it.
- **Targets need context.** Volume, seasonality, pricing, mix, and stage of growth can change interpretations.

## 8. Minimal KPI system

A practical board can organize metrics into a small hierarchy:

| Level | Question | Example |
|---|---|---|
| Outcome | Did we achieve the objective? | Revenue, profit, customer retention |
| Performance | Are we meeting the plan? | Schedule variance, cost variance |
| Flow | Is work moving efficiently? | Lead time, cycle time, throughput |
| Quality | Is the result reliable? | Defect density, escape rate |
| Risk | What threatens the objective? | Risk exposure, overdue actions |
| Resource | Do we have sustainable capacity? | Utilization, productivity, burn rate |

## 9. Source and implementation

This guide was generated from `KPI Master Catalog v1.04.html` and contains all 157 card records represented in the page.
