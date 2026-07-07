# Smart Order Matcher — Automated Order Comparison via RAG

*[Ler em Português](README.md)*

An assistant that receives price quote requests by email, in any format (PDF, Excel, image), extracts the requested items, and uses vector search (RAG) to find the exact match for each item in the official product catalog, automatically replying with a comparison table.

*Company names and sensitive data were replaced with fictitious data for confidentiality.*

## The problem

Customer quote requests arrive by email in completely different formats: a PDF generated straight from an ERP, a PDF that's actually a scanned image, an Excel sheet, or even a photo of an order taken on a phone. In every case, someone has to open the file, understand what's being requested, and compare each item against thousands of products in the official catalog to find the right match — manual, repetitive, and error-prone work.

## What the assistant does

- Receives the email and validates whether the sender belongs to the company
- Identifies the attachment type (image, editable PDF, non-editable/scanned PDF, Excel) and triggers the correct extraction pipeline for each
- For files that aren't directly readable, triggers a dedicated OCR worker (sub-workflow) that splits pages, sends them to Azure Computer Vision, and polls the asynchronous result
- Uses an AI agent that acts as a technical catalog analyst: identifies the functional class of each requested item (pipe, fitting, valve, etc.) and searches, via RAG against a vector database (Qdrant), for the exact match in the official catalog — without letting the model "invent" a product code that doesn't exist
- Generates a comparison table (customer request vs. official product found) and automatically replies to the email with a draft containing the attachment

## Architecture

```mermaid
flowchart TD
    EMAIL[Quote request email] --> VALID{Sender belongs to the company?}
    VALID -->|no| REJECT[Unauthorized access email]
    VALID -->|yes| TYPE{Attachment type}

    TYPE -->|image| OCR[OCR Worker: sub-workflow]
    TYPE -->|non-editable/scanned PDF| OCR
    TYPE -->|editable PDF| EXTRACT_PDF[Direct text extraction]
    TYPE -->|Excel| EXTRACT_XLS[Direct spreadsheet extraction]

    OCR --> ITEMS[List of requested items]
    EXTRACT_PDF --> ITEMS
    EXTRACT_XLS --> ITEMS

    ITEMS --> AGENT[Agent: Product Comparison]
    AGENT <-->|RAG - vector search| QDRANT[(Qdrant: official catalog)]
    AGENT --> TABLE[Comparison table: request x catalog]
    TABLE --> DRAFT[Reply draft with attachment]

    S3[(Product catalog - S3 xlsx)] -.periodic sync.-> EMBED[Embedding DB]
    EMBED -->|generates embeddings| QDRANT
```

## Tech stack

| Layer | Tools |
|---|---|
| Orchestration | n8n |
| AI / Agents | Azure OpenAI, LangChain (n8n-nodes-langchain), agent with vector search tool |
| Vector search / RAG | Qdrant, `text-embedding-3-large` embeddings |
| OCR | Azure Computer Vision (asynchronous reading) |
| File extraction | PDF (text and image), Excel |
| Source storage | AWS S3 (product catalog) |
| Integration | Microsoft Graph API (reading and replying to email) |

## Repository structure

```
workflows/   → the 3 workflows exported from n8n (JSON), described in workflows/README.md
```

## Notable technical decisions

- **RAG with strict matching constraints**: the agent is instructed to never invent or approximate a product code — it only accepts a match that comes explicitly from the vector query against the official database, avoiding the classic hallucination problem in technical catalog scenarios.
- **Extraction pipeline branched by file type**: instead of a single generic path, each attachment format (image, readable PDF, scanned PDF, Excel) has its own handling, converging afterward into a single item format before reaching the agent.
- **OCR as a reusable sub-workflow**: the OCR worker is isolated in its own flow, called via `executeWorkflow`, allowing reuse and independent testing of the image/scanned-PDF extraction pipeline.
- **Vector database updated independently**: the `Embedding DB` flow runs separately, on demand, syncing the catalog directly from S3 to Qdrant whenever the official product list changes, without coupling that update to the main service flow.

## What I learned / challenges

- Modeling an extraction pipeline that handles very different input formats without duplicating logic
- Tuning a RAG agent to be strict enough to never hallucinate in a technical domain where a wrong code has a real cost
- Handling asynchronous OCR APIs (sending the image, waiting, polling for the result)
