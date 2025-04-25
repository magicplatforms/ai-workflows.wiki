```mermaid
sequenceDiagram
    %%  Indirect Procurement – Procure-to-Pay flow
    actor STK as Stakeholder / Requester
    participant IPS as Indirect Procurement Specialist
    participant EPS as E-Procurement System
    participant APP as Approvers (Dept & Finance)
    participant SUP as Supplier / Service Provider
    participant AP as Accounts Payable

    STK ->> IPS: Identify need & clarify requirements
    STK ->> EPS: Submit purchase requisition
    EPS ->> IPS: Notify requisition pending review
    IPS -->> STK: Request extra info (if needed)
    IPS ->> EPS: Validate requisition data
    EPS ->> APP: Route for policy/budget approvals
    APP -->> EPS: Approve | Reject
    EPS -->> IPS: Approval result
    IPS -->> STK: Communicate approval status

    alt Preferred contract or catalog exists
        IPS ->> SUP: Place order via existing contract
    else New / complex requirement
        IPS ->> SUP: Issue RFQ / RFP & negotiate
        SUP -->> IPS: Submit quotes / proposals
        IPS ->> SUP: Select supplier & agree terms
    end

    IPS ->> EPS: Create & release Purchase Order
    EPS ->> SUP: Send PO
    SUP -->> IPS: Confirm order acceptance
    SUP -->> STK: Deliver goods / perform service
    STK ->> EPS: Confirm receipt / service completion
    EPS ->> IPS: Receipt confirmation notice

    SUP -->> AP: Submit invoice
    AP  ->> EPS: 3-way match (PO | Receipt | Invoice)
    EPS -->> AP: Match OK
    AP  -->> SUP: Release payment

    IPS ->> IPS: Periodic spend analysis & category mgmt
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
