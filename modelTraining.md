# Azure design for the review-feedback assistant (React + .NET, PII-constrained)

Facts about Azure services below come from a web search, and I've marked them with ⓘ. The search returned only redirect links, so I can't give you direct URLs. Please confirm each ⓘ item in the current Microsoft Learn documentation before you commit to the design. Everything else is my own design recommendation.

## 1. Architecture

```
React UI ──► .NET API (ASP.NET Core)
               │
               ├─ Blob Storage (raw docs; private endpoint, CMK, lifecycle rules)
               │
               ├─ Ingestion pipeline (Durable Functions / Service Bus + worker)
               │     1. Normalise file formats
               │     2. Azure AI Document Intelligence → text, tables, layout
               │     3. PII handling (Azure AI Language PII detection/redaction)
               │     4. Chunk + embed → Azure AI Search
               │
               ├─ Suggestion service (.NET)
               │     • Deterministic rule checks
               │     • Cross-document consistency checks
               │     • Retrieval of similar past cases + policy clauses (Azure AI Search)
               │     • Azure OpenAI → structured JSON suggestions
               │
               ├─ Azure SQL / Cosmos DB (cases, suggestions, feedback, reason codes)
               └─ Observability (App Insights, evaluation dashboards)
```

## 2. Handling your document types

ⓘ Document Intelligence's Layout model supports PDF, images (JPEG/JPG, PNG, BMP, TIFF, HEIF), `.docx`, `.xlsx`, `.pptx` and HTML. It returns text, tables, selection marks and structure as JSON, which can be converted to Markdown for RAG.

| Your format          | Approach                                                                                                                                                                                                     |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| pdf, png, jpg, jpeg  | Send directly to Document Intelligence Layout (OCR).                                                                                                                                                         |
| docx, xlsx, pptx     | The search results list these as supported by Layout, so send them directly.                                                                                                                                 |
| **doc, xls**         | I didn't see these listed as supported. This is my inference, so check it. If they're unsupported, convert them to docx/xlsx or PDF first in the pipeline, using LibreOffice headless or a licensed library. |
| Structured form data | Skip OCR. Store it as typed fields and use it directly in the rule checks.                                                                                                                                   |

Store the extracted result per document as normalised Markdown or JSON. Keep page and cell references so every suggestion can point to the exact location, for example "Sheet2!C14" or "page 3".

## 3. Suggestion engine (three layers)

1. **Deterministic rules (cheap and reliable).** These cover mandatory fields, file types, expiry dates, amount limits and required attachments per request type. They handle most "missing information" cases without an LLM.
2. **Cross-document consistency.** First extract a canonical set of entities from each document: names, IDs, dates, amounts, addresses. Then compare them across the form and the documents. Use the LLM for extraction and your code for the comparison. This is more reliable than asking the LLM to "find inconsistencies" in a large prompt.
3. **Policy and compliance with RAG.** Index the policy documents, with version and effective date, plus past reviewer feedback. The LLM then checks the submission against the retrieved clauses and cites them.

ⓘ Use **Azure OpenAI Structured Outputs** (JSON schema with `strict: true`), so the .NET API always gets a parseable response. Each suggestion would look like this:

```json
{
  "suggestions": [
    {
      "category": "InconsistencyBetweenDocuments",
      "severity": "Blocker",
      "message": "Name on the ID differs from the name on the form.",
      "evidence": [
        { "doc": "id.pdf", "page": 1 },
        { "field": "applicantName" }
      ],
      "policyRef": "POL-12 §3.2",
      "suggestedFix": "Correct the form or upload a matching document.",
      "confidence": 0.82
    }
  ]
}
```

ⓘ Azure documents some schema limits: all properties must be required (use nullable types for optional ones), and there are caps on total properties and nesting depth. It also says some validation keywords, such as `minimum`, `maximum` and `pattern`, aren't supported. Keep the schema flat and simple.

## 4. Learning from reviewer feedback

**Data to capture for every case:**

- the form data and document versions
- the AI suggestions shown
- the requestor's response to each suggestion (fixed, ignored, dismissed)
- the Level 1 and Level 2 decisions, with reason codes and comments
- the policy version

**Turning free-text comments into signal:**

1. When a case is closed, have an LLM convert each reviewer comment into a structured record: `category`, `field/document`, `root cause`, `fix`. Use Structured Outputs for this too.
2. Add a mapping to a reason-code taxonomy. Start with your three categories (missing information, inconsistency, compliance) and add sub-codes as they emerge. Have a human review a sample of these mappings.
3. Index each record in Azure AI Search with metadata: request type, department, policy version, category, and whether it was confirmed.
4. Over time, add a lightweight reason-code picker for reviewers (dropdown plus free text). It costs them little and makes your data much cleaner.

**Improvement loop:**

- **Immediate:** new closed cases become retrievable examples. This is the "continuous learning", and it requires no retraining.
- **Weekly or monthly:** an offline evaluation job replays closed cases through the engine and measures how well it predicted the reviewers' send-backs. Use it to tune prompts, retrieval settings and rule thresholds.
- **Later (optional):** if you have lots of clean labelled data, fine-tune a smaller model or train a classifier. Do this on a schedule, behind an evaluation gate.

## 5. Retrieval setup

ⓘ Azure AI Search supports hybrid search (keyword BM25 plus vector, combined with Reciprocal Rank Fusion) and a semantic ranker as a second-stage re-ranker. It also supports security trimming. This works by storing permitted Entra ID group or user IDs on each indexed chunk and adding a filter at query time.

Suggested indexes:

- **Policy index:** clauses, with version and effective dates.
- **Case-feedback index:** reviewer feedback records from past cases.
- Don't index raw submission documents for cross-user retrieval unless you need to. Feedback records alone usually carry enough signal, and they are far safer.

## 6. PII and security

| Concern                                 | Recommendation                                                                                                                                                                                                                                               |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Models training on your data            | ⓘ The search results say prompts, completions and embeddings in Azure OpenAI aren't used to train the base models and aren't shared with other customers. Confirm this in Microsoft's current data-privacy documentation for your region and agreement.      |
| Data retention                          | ⓘ By default, Azure OpenAI has abuse monitoring that can temporarily retain flagged content. Customers can apply for modified abuse monitoring / zero data retention if eligible. Check eligibility with Microsoft if the PII rules are strict.              |
| PII in the knowledge base               | ⓘ Azure AI Language can detect and redact PII in text, and also directly in documents such as PDF and docx. Redact or pseudonymise before indexing feedback records and before sending text to the LLM wherever the suggestion doesn't need the real values. |
| But consistency checks need real values | Do the comparison in your .NET code on the raw extracted entities, inside your own boundary. Send only masked or tokenised values to the LLM when you can. Where the LLM must see PII, keep it within your Azure tenant and region.                          |
| Network                                 | Use private endpoints for Storage, Search, OpenAI, Document Intelligence and SQL. Use managed identities instead of keys. Use customer-managed keys if your policy requires them.                                                                            |
| Access control                          | Use Entra ID throughout. Apply security trimming on every index. Requestors should only get suggestions about their own submissions.                                                                                                                         |
| Audit                                   | Log which model version, prompt version, policy version and retrieved sources produced each suggestion. Avoid logging raw PII.                                                                                                                               |
| Retention                               | Set retention periods on feedback data and apply deletion requests to the indexes as well.                                                                                                                                                                   |

## 7. .NET and React integration

- **Endpoints:**
  - `POST /submissions/{id}/precheck` (async: returns a job ID, then you poll or use SignalR)
  - `GET /submissions/{id}/suggestions`
  - `POST /suggestions/{id}/feedback` (accepted, dismissed, "not applicable")
  - `POST /reviews/{id}/decision` (captures reason codes and comments)
- **UI:** show suggestions inline on the form, with severity, evidence links and a "Fix / Dismiss" action. Run the pre-check when the requestor clicks "Check before submit", and again after they edit.
- **Orchestration:** use Azure Durable Functions or a Service Bus-triggered worker for the document pipeline, because OCR and LLM calls take a while.
- **SDKs:** the .NET Azure SDKs cover Document Intelligence, AI Search, AI Language and OpenAI. Semantic Kernel or `Microsoft.Extensions.AI` can help with orchestration, but they're optional.

## 8. Rollout plan

1. **Discovery (a few weeks):** export historical send-backs and cluster them. Define the top issue types and the reason-code taxonomy. Collect the policy documents.
2. **Pipeline MVP:** ingestion, extraction, normalisation, PII handling and indexing.
3. **Shadow mode:** the engine predicts issues silently. Compare its predictions with actual reviewer outcomes. Fix recall and precision problems before any user sees a suggestion.
4. **Pilot:** release to one request type or a small group of requestors. Capture feedback in the UI.
5. **Scale and iterate:** add request types, build the dashboard and automate the evaluation.

## 9. Risks to plan for

- **Wrong suggestions erode trust.** Show only suggestions above a confidence threshold, label them as "suggestions", and make them easy to dismiss.
- **Scanned and handwritten documents.** OCR errors can cause false "inconsistency" flags. Include OCR confidence in the evidence and soften the wording when it's low.
- **Policy drift.** Tie every suggestion to a policy version and retire stale feedback records.
- **Reviewer inconsistency.** Different reviewers may flag different things. Look at agreement rates before treating comments as ground truth.
- **Prompt injection through uploaded documents.** Treat document text as untrusted data. Never let it change instructions or trigger actions.

## Next steps

I can go deeper on any of these:

1. The database schema for cases, suggestions and feedback.
2. The prompts and JSON schemas for entity extraction, suggestion generation and comment structuring.
3. A .NET code skeleton for the suggestion service and the Azure SDK calls.
4. An evaluation plan with metrics and a shadow-mode setup.

Which would be most useful? Also, roughly how many historical cases with reviewer comments do you have? That determines whether you can start with the retrieval-based approach straight away.
