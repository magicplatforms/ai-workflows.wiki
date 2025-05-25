# Top 10 Enterprise Legal Software Platforms Leveraging Generative AI

*Ready‑to‑paste GitHub Wiki markdown*

> The tools below illustrate how large‑language‑model (LLM) features are already being woven into everyday legal workflows.  Each section contains:
> • **What the product does**
> • **Representative case study**
> • **Mermaid sequence diagram** showing where the software fits in a lawyer’s routine.

---

## 1. Thomson Reuters **Westlaw Precision + CoCounsel**

*AI‑enhanced legal research*

### What it does

Westlaw Precision now embeds CoCounsel, an LLM assistant that answers natural‑language research questions, suggests claims/defenses, and drafts memos with linked authorities.

### Case study

A litigation associate pastes a complex fact pattern. CoCounsel returns a list of possible causes of action, each with live KeyCite links. The lawyer refines the query, receives a drafted multi‑jurisdiction memo, verifies a few citations, and finalizes the research in under an hour instead of a day.

### Workflow

```mermaid
sequenceDiagram
    participant Attorney
    participant AI as Westlaw CoCounsel
    participant DB as Westlaw Content
    Attorney ->> AI: Enter narrative fact pattern
    AI ->> DB: Retrieve cases & statutes
    DB -->> AI: Authoritative results
    AI -->> Attorney: Suggested claims + citations
    Attorney ->> AI: "Draft memo & compare NY vs CA"
    AI -->> Attorney: Polished memo with KeyCite flags
```

---

## 2. LexisNexis **Lexis+ AI**

*Conversational research & first‑draft generation*

### What it does

Adds a chat layer to Lexis content. Lawyers ask plain‑English questions, get cited answers, and can request instant drafts of client emails, letters, or memos.

### Case study

Counsel tasked with comparing California privacy law to GDPR types a single question. Lexis+ AI replies with a point‑by‑point summary plus citations, then—on request—creates a client‑ready advisory email.

### Workflow

```mermaid
sequenceDiagram
    participant Lawyer
    participant AI as Lexis+ AI
    participant DB as Lexis Content
    Lawyer ->> AI: Ask multi‑part legal question
    AI ->> DB: Search / synthesize
    DB -->> AI: Sources
    AI -->> Lawyer: Answer + citations
    Lawyer ->> AI: "Draft client email"
    AI -->> Lawyer: Draft doc inside chat
```

---

## 3. Casetext **CoCounsel**

*All‑purpose GPT‑4 legal assistant*

### What it does

Offers task‑specific "skills"—legal‑research memo, document review, contract analysis, data extraction—running on GPT‑4 but tuned with legal data.

### Case study

In‑house lawyer asks: “Under Title VII, when does protest activity lose protection?” CoCounsel delivers a memo with the black‑letter answer, analysis, and linked cases in minutes—ready for HR the same day.

### Workflow

```mermaid
sequenceDiagram
    participant Lawyer
    participant AI as CoCounsel
    participant DB as Casetext DB
    Lawyer ->> AI: Natural‑language legal question
    AI ->> DB: Find authorities
    DB -->> AI: Statutes & cases
    AI -->> Lawyer: Memo draft w/ hyperlinks
    Lawyer ->> AI: Upload contracts for review
    AI -->> Lawyer: Chart of issues / clause hits
```

---

## 4. **Harvey**

*Large‑firm AI co‑pilot (Allen & Overy, others)*

### What it does

Firm‑tuned GPT‑4 environment for drafting, research, diligence and regulatory Q\&A. Integrates with internal precedents.

### Case study

Associate prompts Harvey: "Draft an email to PE client explaining MAE under Delaware vs New York law." Harvey returns a near‑final draft; the lawyer spot‑checks citations, tweaks tone, and sends.

### Workflow

```mermaid
sequenceDiagram
    participant Associate
    participant Harvey
    participant KM as Firm Knowledge Base
    Associate ->> Harvey: Draft request
    Harvey ->> KM: Apply house style / precedents
    Harvey -->> Associate: Draft email
    Associate ->> Harvey: "Add recent case cite"
    Harvey -->> Associate: Revised draft
```

---

## 5. Litera **Kira (Smart Summaries)**

*AI clause extraction + generative summaries*

### What it does

Kira’s ML finds >1,400 clause types; new LLM layer turns those extractions into plain‑English risk summaries.

### Case study

Deal team loads 300 vendor contracts. Kira flags every change‑of‑control clause, then one‑click‑generates a paragraph summarizing frequency, outliers, and required consents—hours of associate time saved.

### Workflow

```mermaid
sequenceDiagram
    participant Team
    participant Kira
    Team ->> Kira: Upload contract set
    Kira -->> Team: Extract key clauses
    Team ->> Kira: Generate summary
    Kira -->> Team: Narrative of risks / stats
```

---

## 6. **Luminance**

*Self‑serve drafting & AI contract Q\&A*

### What it does

Unsupervised ML plus generative chatbot “Ask Lumi.” Detects anomalies, redrafts clauses, lets business users auto‑generate compliant docs.

### Case study

Koch Industries’ sales user completes a template NDA in minutes. When the counterparty returns edits, Ask Lumi flags deviations from policy and suggests replacement language. Legal only reviews edge cases.

### Workflow

```mermaid
sequenceDiagram
    participant Business
    participant Lumi as Luminance AI
    participant Legal
    Business ->> Lumi: Generate NDA from template
    Lumi -->> Business: Draft NDA
    Business ->> Lumi: Upload counterparty edits
    Lumi -->> Legal: Highlight risky deviations
    Legal ->> Lumi: Accept/replace clauses
```

---

## 7. RelativityOne **aiR**

*Generative‑AI eDiscovery assistant*

### What it does

aiR for Review and aiR for Privilege let reviewers ask natural‑language questions, auto‑summarize docs, and prioritize hot evidence inside Relativity’s review queue.

### Case study

Investigators reviewing 100k emails prompt aiR: “Show messages on revenue recognition concerns.” AI surfaces key threads, summarizes each, and shows >96 % recall while cutting 750+ review hours.

### Workflow

```mermaid
sequenceDiagram
    participant Reviewer
    participant aiR
    participant Docs
    Reviewer ->> aiR: Ask topical question
    aiR ->> Docs: Analyze corpus
    Docs -->> aiR: Relevant docs
    aiR -->> Reviewer: Hit list + summaries
    Reviewer ->> aiR: Follow‑up / elusion test
    aiR -->> Reviewer: Metrics & validation
```

---

## 8. **Ironclad AI Assist**

*One‑click playbook redlining in CLM*

### What it does

Compares any inbound contract to company clause library; inserts tracked‑change redlines or rewrites selected text on request.

### Case study

Counsel uploads vendor MSA → clicks “Apply Playbook.” AI instantly redlines governing law, indemnity, data‑security addendum, etc. Lawyer reviews, tweaks two unusual clauses, and returns markup same day.

### Workflow

```mermaid
sequenceDiagram
    participant Counsel
    participant AI as Ironclad AI
    participant Playbook
    Counsel ->> AI: Upload third‑party draft
    AI ->> Playbook: Check clauses vs standards
    Playbook -->> AI: Preferred language
    AI -->> Counsel: Tracked‑change redlines
    Counsel ->> AI: Prompt clause rewrite
    AI -->> Counsel: Alternative wording
```

---

## 9. **Spellbook**

*GPT‑4 contract copilot inside Word*

### What it does

Scans open document, flags issues, drafts or rewrites clauses, and can auto‑redline an entire agreement.

### Case study

Solo lawyer runs Spellbook on a 30‑page SaaS license: AI inserts comments on indemnity, governing law, and missing data‑security terms, then drafts a compliant clause on demand—cutting review time by 70 %.

### Workflow

```mermaid
sequenceDiagram
    participant Lawyer
    participant Spellbook
    Lawyer ->> Spellbook: Launch review in Word
    Spellbook -->> Lawyer: Inline comments / flags
    Lawyer ->> Spellbook: “Add privacy clause”
    Spellbook -->> Lawyer: Draft clause inserted
    Lawyer ->> Spellbook: Auto‑redline whole doc
    Spellbook -->> Lawyer: Full tracked changes
```

---

## 10. **Clearbrief**

*AI fact‑checking & citation for briefs*

### What it does

Matches every factual assertion in a brief to the record; warns if support is missing; auto‑generates chronologies and witness summaries.

### Case study

While drafting a summary‑judgment motion, Clearbrief instantly links each sentence to deposition or email evidence. Unsupported statements are flagged, and a timeline of key events is generated in seconds—drastically reducing cite‑checking time.

### Workflow

```mermaid
sequenceDiagram
    participant Litigator
    participant Clearbrief
    participant Record
    Litigator ->> Record: Upload evidence set
    Litigator ->> Clearbrief: Draft sentence
    Clearbrief ->> Record: Search for support
    Record -->> Clearbrief: Matching excerpt
    Clearbrief -->> Litigator: Suggested citation
    Litigator ->> Clearbrief: Highlight opponent text
    Clearbrief -->> Litigator: Evidence confirming/contradicting
```

---

### Further Reading

* Each vendor’s website provides whitepapers and security documentation on how LLM features keep client data confidential.
* GitHub now supports Mermaid in wikis—just paste the fenced `mermaid` code blocks above.
