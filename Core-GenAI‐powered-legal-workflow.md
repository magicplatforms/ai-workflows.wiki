Below are **five copy-ready Mermaid *sequence diagrams*** you can paste directly into a GitHub Wiki page.
Each one captures a core GenAI-powered legal workflow drawn from the stories above.

---

### 1. AI-Assisted Document Review & e-Discovery

```mermaid
sequenceDiagram
    participant Client
    participant Lawyer
    participant GenAI as GenAI-Review Engine
    participant DocRepo as Secure Doc Repository
    participant Court

    Client->>Lawyer: Provide 1.6 M docs
    Lawyer->>DocRepo: Upload & index
    Lawyer->>GenAI: Initiate clustering + PII scan
    GenAI-->>DocRepo: Tag docs, flag hot items
    GenAI-->>Lawyer: Key threads in 36 min
    Lawyer->>Court: File targeted brief/TRO
```

---

### 2. Predictive Litigation Strategy

```mermaid
sequenceDiagram
    participant Partner
    participant Associate
    participant GenAI as Outcome Predictor
    participant JudgeDB as Historical Rulings DB
    participant Client

    Associate->>JudgeDB: Pull judge history
    Associate->>GenAI: Send facts + precedents
    GenAI-->>Partner: 87 % win ↔ settle matrix
    Partner->>Client: Advise settlement
    Client-->>Partner: Approve strategy
```

---

### 3. Instant AI Contract Generation & Review

```mermaid
sequenceDiagram
    participant GC as General Counsel
    participant GenAI as Contract Copilot
    participant ClauseLib as Clause Library
    participant Counterparty

    GC->>GenAI: Input deal parameters
    GenAI->>ClauseLib: Retrieve templates
    ClauseLib-->>GenAI: Jurisdiction-specific clauses
    GenAI-->>GC: Draft in 12 minutes
    GC->>Counterparty: Share AI-generated agreement
```

---

### 4. Real-Time Client Service Portal

```mermaid
sequenceDiagram
    participant ClientGC as Corporate GC
    participant Portal as 24/7 AI Portal
    participant MatterDB as Matter Status DB
    participant Partner

    ClientGC->>Portal: "Show indemnity risks"
    Portal->>MatterDB: Query latest docs
    MatterDB-->>Portal: Structured data set
    Portal-->>ClientGC: Plain-English digest
    Portal-->>Partner: Alert: GC viewed report
```

---

### 5. AI-Driven Global Compliance Monitoring

```mermaid
sequenceDiagram
    participant RegFeed as Global Reg Feed
    participant ComplianceAI as Compliance AI
    participant CCO as Chief Compliance Officer
    participant BusinessUnit

    RegFeed-->>ComplianceAI: 1 000+ daily updates
    ComplianceAI-->>CCO: Real-time impact map
    CCO->>BusinessUnit: Updated controls & guidance
    BusinessUnit-->>ComplianceAI: Confirm implementation
    ComplianceAI-->>CCO: 80 % fewer violations logged
```

---

**Tip:**
If your GitHub Wiki requires the \`\`\`\`mermaid\` block to be indented or wrapped differently, just retain the exact code inside each block—Mermaid will render the sequences correctly.
