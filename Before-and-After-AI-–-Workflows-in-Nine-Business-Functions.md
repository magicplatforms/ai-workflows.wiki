Got it. I’ll update each streamlined sequence diagram to include one additional participant that helps illustrate the workflow more clearly—without adding unnecessary complexity. I’ll let you know as soon as the updated diagrams are ready.


# Before and After AI – Workflows in Nine Business Functions

This page compares simplified sequence diagrams of workflows **before AI adoption** and **after AI adoption** across nine key business functions. Each diagram highlights the core participants in the process, with an additional AI participant in the "After AI" scenario illustrating how the workflow changes. The diagrams are rendered in Mermaid syntax for clarity.

**Note:** Each sequence diagram is split into a **Before AI** section (first two interactions) and an **After AI** section (next two interactions), showing the high-level impact of AI on the process.

\[\[*TOC*]]

## Sales

In the traditional sales process, a sales representative must manually retrieve information for a customer. With AI, an intelligent assistant can instantly provide the customer with the needed product details by querying the CRM system.

```mermaid
sequenceDiagram
    participant Customer
    participant SalesRep as "Sales Rep"
    participant AISales as "AI Sales Assistant"
    participant CRM as "CRM System"
    Note over Customer, CRM: Before AI
    Customer -> SalesRep: Request product info
    SalesRep -> CRM: Manually checks information
    Note over Customer, CRM: After AI
    Customer -> AISales: Request product info
    AISales -> CRM: Retrieves information instantly
```

## Human Resources

Without AI, HR staff manually input each candidate’s data into an Applicant Tracking System (ATS) and handle initial resume screening. With an AI screener, candidates apply through the AI which automatically shortlists qualified applicants for the HR specialist to review.

```mermaid
sequenceDiagram
    participant Candidate
    participant HR as "HR Specialist"
    participant AIScreener as "AI Screener"
    participant ATS
    Note over Candidate, ATS: Before AI
    Candidate -> HR: Apply for job
    HR -> ATS: Manually enters applicant data
    Note over Candidate, ATS: After AI
    Candidate -> AIScreener: Submit application
    AIScreener -> HR: Provides auto-screened shortlist
```

## Legal

Before AI, a lawyer manually researches legal precedents or documentation in a database to advise a client. After AI adoption, a legal AI assistant can instantly fetch relevant case information from the legal database, streamlining the advice process for the lawyer and client.

```mermaid
sequenceDiagram
    participant Client
    participant Lawyer
    participant AILegal as "AI Legal Assistant"
    participant LegalDB as "Legal Database"
    Note over Client, LegalDB: Before AI
    Client -> Lawyer: Request legal advice
    Lawyer -> LegalDB: Research precedents manually
    Note over Client, LegalDB: After AI
    Client -> AILegal: Request legal advice
    AILegal -> LegalDB: Retrieve relevant cases instantly
```

## Finance/Banking

Previously in banking, a loan officer would manually evaluate a customer's loan application using the bank’s systems and risk rules. Now an AI underwriter automatically performs the risk assessment through the banking system, speeding up the loan decision process for the customer.

```mermaid
sequenceDiagram
    participant Customer
    participant BankOfficer as "Bank Officer"
    participant AIUnderwriter as "AI Underwriter"
    participant BankSystem as "Bank System"
    Note over Customer, BankSystem: Before AI
    Customer -> BankOfficer: Apply for loan
    BankOfficer -> BankSystem: Perform manual risk check
    Note over Customer, BankSystem: After AI
    Customer -> AIUnderwriter: Apply for loan
    AIUnderwriter -> BankSystem: Perform automated risk assessment
```

## Education

In a traditional classroom setting, a student asks a teacher a question and the teacher might consult reference materials or personal knowledge for the answer. With an AI tutor, the student can ask the AI directly and get an instant answer drawn from the educational knowledge base.

```mermaid
sequenceDiagram
    participant Student
    participant Teacher
    participant AITutor as "AI Tutor"
    participant KnowledgeBase as "Knowledge Base"
    Note over Student, KnowledgeBase: Before AI
    Student -> Teacher: Ask question
    Teacher -> KnowledgeBase: Consult references manually
    Note over Student, KnowledgeBase: After AI
    Student -> AITutor: Ask question
    AITutor -> KnowledgeBase: Retrieve answer instantly
```

## Software Development

Before AI, a developer’s code would be built and then passed to a QA tester for manual testing and feedback. After AI, the developer can use an AI coding assistant to analyze the code immediately and receive instant feedback on potential issues before it even goes to QA.

```mermaid
sequenceDiagram
    participant Developer
    participant AICode as "AI Code Assistant"
    participant CodeRepo as "Code Repository"
    participant QA as "QA Tester"
    Note over Developer, QA: Before AI
    Developer -> CodeRepo: Commit code
    CodeRepo -> QA: Deliver build for manual testing
    Note over Developer, QA: After AI
    Developer -> AICode: Analyze code for bugs
    AICode -> Developer: Provide immediate feedback
```

## Healthcare

In a conventional scenario, a patient describes symptoms to a doctor who then records notes in the EMR and orders any necessary tests. With an AI diagnostic tool, a patient can input symptoms into the system, and the AI provides a preliminary diagnosis or alert to the doctor, aiding in faster triage and decision-making.

```mermaid
sequenceDiagram
    participant Patient
    participant Doctor
    participant AIDiagnostic as "AI Diagnostic"
    participant EMR as "EMR System"
    Note over Patient, EMR: Before AI
    Patient -> Doctor: Describe symptoms
    Doctor -> EMR: Record notes & order tests
    Note over Patient, EMR: After AI
    Patient -> AIDiagnostic: Input symptoms
    AIDiagnostic -> Doctor: Provide preliminary diagnosis
```

## Supply Chain/Operations

Previously, an inventory system would alert an operations manager of low stock, and the manager would then manually place an order with the supplier. In the AI-enabled process, the same low-stock alert goes to an AI optimizer that automatically generates and sends a replenishment order to the supplier, removing the manual step.

```mermaid
sequenceDiagram
    participant Inventory as "Inventory System"
    participant OpsManager as "Ops Manager"
    participant AIOptimizer as "AI Optimizer"
    participant Supplier
    Note over Inventory, Supplier: Before AI
    Inventory -> OpsManager: Low stock alert
    OpsManager -> Supplier: Place order manually
    Note over Inventory, Supplier: After AI
    Inventory -> AIOptimizer: Low stock alert
    AIOptimizer -> Supplier: Place order automatically
```

## Insurance

Traditionally, when a customer requests an insurance quote, an agent manually calculates the premium using a policy database. With an AI advisor, the customer can obtain a quote directly, as the AI automatically calculates the premium via the database without the agent’s manual intervention.

```mermaid
sequenceDiagram
    participant Customer
    participant Agent as "Insurance Agent"
    participant AIAdvisor as "AI Advisor"
    participant PolicyDB as "Policy Database"
    Note over Customer, PolicyDB: Before AI
    Customer -> Agent: Request policy quote
    Agent -> PolicyDB: Calculate premium manually
    Note over Customer, PolicyDB: After AI
    Customer -> AIAdvisor: Request policy quote
    AIAdvisor -> PolicyDB: Calculate premium automatically
```
