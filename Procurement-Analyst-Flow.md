
The Procurement Analyst is a data-focused role that supports the procurement/sourcing team by analyzing spending, supplier performance, and market data to drive better decisions. In manufacturing, a Procurement Analyst might be tasked with consolidating all the procurement data (both direct and indirect) to identify cost-saving opportunities, ensure procurement KPI tracking, and provide insights for strategy.

```mermaid
sequenceDiagram
  autonumber
  participant Timer as Month-End Scheduler
  participant ERP as ERP / AP System
  participant Analyst as Procurement Analyst
  participant BI as BI / Visualization
  participant SSM as Strategic Sourcing Manager
  participant Buyer
  participant Supplier
  participant Finance
  participant Exec as Executive Mgmt

  Timer->>ERP: Trigger data extraction
  ERP-->>Analyst: PO, invoice & inventory data
  Analyst->>Analyst: Clean & normalise data
  Analyst->>BI: Load & model data
  BI-->>Analyst: Spend dashboards & KPIs
  SSM->>Analyst: Request cost-saving analysis
  Analyst-->>SSM: Insights & opportunities
  SSM->>Buyer: Implement sourcing actions
  Buyer-->>Supplier: Negotiate terms / PO changes
  Supplier-->>Buyer: Updated pricing & commitments
  Buyer-->>Analyst: Confirm new terms
  Analyst->>Finance: Share projected savings
  Finance-->>Analyst: Validate realised savings
  Analyst->>Exec: Monthly performance report
  Exec-->>Analyst: Feedback & new questions

```

| #  | Step (Actor → Actor)              | Purpose                                                                                                                         |
|----|-----------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| 1  | Month-End Scheduler → ERP/AP      | Kicks off the routine reporting cycle by requesting fresh transactional data.                                                   |
| 2  | ERP/AP → Analyst                  | Delivers raw purchase orders, invoices, and inventory records for the period.                                                   |
| 3  | Analyst (self-loop)               | Cleans, deduplicates, and standardises data—e.g., fixing supplier-name mismatches, classifying spend.                           |
| 4  | Analyst → BI                      | Loads the curated dataset into BI or analytics tools, building a reusable data model.                                           |
| 5  | BI → Analyst                      | Returns auto-refreshed dashboards showing spend, savings, inventory turns, and other KPIs.                                      |
| 6  | SSM → Analyst                     | Sourcing Manager asks for a deep-dive (e.g., “Where can we save 5 % next quarter?”).                                            |
| 7  | Analyst → SSM                     | Supplies opportunity analysis: Pareto charts, should-cost models, consolidation ideas.                                          |
| 8  | SSM → Buyer                       | Converts insights into actions—launches an RFP, changes contract terms, or shifts volume.                                       |
| 9  | Buyer → Supplier                  | Conducts negotiations or amends purchase orders per the sourcing plan.                                                          |
| 10 | Supplier → Buyer                  | Confirms new pricing, lead times, service levels.                                                                               |
| 11 | Buyer → Analyst                   | Feeds back finalised terms so savings can be tracked versus baseline.                                                           |
| 12 | Analyst → Finance                 | Sends projected cost-savings figures, linking them to GL accounts/budget lines.                                                 |
| 13 | Finance → Analyst                 | Confirms that savings hit the P&L, closing the financial validation loop.                                                       |
| 14 | Analyst → Exec                    | Issues a concise monthly report: total spend, realised savings, supplier risk hot-spots.                                        |
| 15 | Exec → Analyst                    | Leadership asks follow-up questions or commissions new analyses, restarting the cycle.                                          |
