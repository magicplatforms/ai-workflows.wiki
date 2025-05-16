```mermaid
sequenceDiagram
    %% Actors & services for summary creation
    actor Attorney
    participant CMS as Case Management System
    participant AI as AI Platform
    participant Parser as FastTrack Parser

    %% Steps
    Attorney->>CMS: Retrieve case metadata + medical PDFs
    CMS-->>Attorney: Data bundle
    Attorney->>AI: Upload medical records
    AI->>Parser: Parse PDFs → extract diagnoses, treatments, costs
    Parser-->>AI: Structured medical summary (JSON)
    AI-->>Attorney: Human-readable summary

```


```mermaid

sequenceDiagram
    %% Actors & services for demand-letter flow
    actor Attorney
    participant Builder as Linked Letter Builder
    participant Optimizer as Settlement Value Optimizer
    participant Voice as Custom Tone Engine
    participant Chat as AI Copilot
    participant Portal as Insurance Carrier Portal
    participant Dashboard as ROI Dashboard

    %% Draft & optimize letter
    Attorney->>Builder: Provide case data + medical summary
    Builder->>Optimizer: Estimate claim value & tailor language
    Optimizer->>Voice: Apply firm-specific tone / style
    Voice-->>Attorney: Draft demand letter

    %% Optional co-pilot improvements
    Attorney->>Chat: “Any extra points to strengthen the claim?”
    Chat-->>Attorney: Suggested edits / exhibits
    Attorney-->>Builder: Approve final version

    %% Submission & tracking
    Builder->>Portal: Export in carrier-specific format
    Portal-->>Builder: Acknowledgement / timestamp
    Builder->>Dashboard: Log offer uplift, cycle time, ROI
    Dashboard-->>Attorney: Real-time performance metrics

```


```mermaid
sequenceDiagram
    %% Actors & core services
    actor Attorney
    participant CMS as Case Management System
    participant AI as AI Platform
    participant Parser as FastTrack Parser
    participant Builder as Linked Letter Builder
    participant Optimizer as Settlement Value Optimizer
    participant Voice as Custom Tone Engine
    participant Chat as AI Copilot (Ask AI)
    participant Portal as Insurance Carrier Portal
    participant Dashboard as ROI Dashboard

    %% 1. Case data + medical records
    Attorney->>CMS: Retrieve case metadata & docs
    CMS-->>Attorney: Send data bundle
    Attorney->>AI: Upload medical records (PDF)

    %% 2. Summarize medical records
    AI->>Parser: Parse & generate medical summary
    Parser-->>AI: Structured summary JSON

    %% 3. Draft demand letter
    AI->>Builder: Create demand-letter draft (links summary)
    Builder->>Optimizer: Estimate value & optimize language
    Optimizer-->>Voice: Apply firm-specific tone/voice
    Voice-->>Attorney: Deliver draft letter

    %% 4. Optional co-pilot refinement
    Attorney->>Chat: “Anything else to strengthen the case?”
    Chat-->>Attorney: Suggestions / edits
    Attorney-->>AI: Approve final letter

    %% 5. Carrier submission
    AI->>Portal: Submit letter in carrier-specific format
    Portal-->>AI: Acknowledgement / timestamp

    %% 6. ROI tracking
    AI->>Dashboard: Log KPIs (offer uplift, cycle time, etc.)
    Dashboard-->>Attorney: Display real-time ROI metrics


```