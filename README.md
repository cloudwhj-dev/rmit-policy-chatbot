# RMIT Academic Policies Chatbot

A domain-specific AI chatbot that helps RMIT students understand academic policies, regulations and procedures through natural language conversations.

The application uses Retrieval-Augmented Generation (RAG) to retrieve relevant policy clauses and generate context-aware responses with citations.

Developed in October 2025 as part of the Data Communication and Net-Centric Computing course in the Bachelor of Computer Science at RMIT University.

> **Disclaimer:** This is a student project, not an official RMIT service. Users should consult current university policies before relying on generated responses.

## Project Objectives

- Improve accessibility to complex university academic policies.
- Provide policy-grounded responses with traceable citations.
- Support multi-turn conversations and contextual follow-up questions.
- Reduce unnecessary context supplied to the language model through semantic retrieval.
- Incorporate responsible AI principles into student support applications.

## Key Features

- **Retrieval-Augmented Generation (RAG):** Retrieves relevant policy passages instead of supplying entire documents to the language model.
- **Semantic Search:** Uses Sentence Transformers and FAISS to retrieve passages based on semantic similarity.
- **Context-Aware Conversations:** Tracks conversation topics and rewrites follow-up questions using previous conversational context.
- **Multi-Query Retrieval:** Combines retrieval results using Reciprocal Rank Fusion (RRF).
- **Clause-Level Citations:** Associates generated responses with relevant policy documents and clauses.
- **Knowledge Base Management:** Supports JSON document uploads, index rebuilding and persistent index storage.
- **Responsible AI Guardrails:** Uses domain-specific prompts, relevance filtering and fallback responses to limit unsupported answers.
- **Output Sanitisation:** Removes unwanted conversation markers and internal context echoed by the language model.
- **Interactive Interface:** Provides a Streamlit-based chat interface with conversation history and session management.

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| User Interface | Streamlit |
| Large Language Model | Anthropic Claude 3 Haiku |
| Cloud AI Platform | AWS Bedrock |
| Authentication | AWS Cognito |
| AWS Integration | boto3 |
| Embedding Framework | Sentence Transformers |
| Vector Search | FAISS |
| Retrieval Ranking | Reciprocal Rank Fusion (RRF) |
| Knowledge Base | JSON |
| Version Control | Git and GitHub |

## System Architecture

The original university-provided chatbot skeleton supplied complete policy documents directly to the language model.

This project extends the original implementation with a retrieval-based architecture to reduce unnecessary context and improve the relevance of information supplied during generation.

### Knowledge Base Indexing

```mermaid
flowchart TD
    A[RMIT Policy Documents] --> B[Structured JSON Files]
    B --> C[Text Preprocessing and Passage Extraction]
    C --> D[Sentence Transformer Embeddings]
    D --> E[FAISS Vector Index]
    C --> F[Passage Metadata]
    E --> G[Persistent Index Storage]
    F --> G
```

1. Load structured JSON policy documents.
2. Extract policy sections, clauses and subclauses into individual passages.
3. Associate each passage with its corresponding policy metadata.
4. Generate vector embeddings using Sentence Transformers.
5. Store embeddings in a FAISS index.
6. Persist the index and passage metadata for subsequent application sessions.

### Query Processing

```mermaid
flowchart TD
    A[User Question] --> B[Conversation Context]
    B --> C[Contextual Query Rewriting]
    C --> D[Query Embedding]
    D --> E[FAISS Semantic Search]
    E --> F[Reciprocal Rank Fusion]
    F --> G[Relevant Policy Passages]
    G --> H[Prompt Construction]
    H --> I[AWS Bedrock - Claude 3 Haiku]
    I --> J[Output Sanitisation]
    J --> K[Response with Policy Citations]
```

1. The user submits a question through the Streamlit interface.
2. The application identifies conversational context and rewrites ambiguous follow-up questions.
3. The query is converted into a vector embedding.
4. FAISS retrieves semantically relevant policy passages.
5. Retrieval results are combined and ranked using Reciprocal Rank Fusion.
6. Selected passages, conversational context and the user's question are assembled into a structured prompt.
7. Claude 3 Haiku generates a policy-grounded response through AWS Bedrock.
8. The response is sanitised and displayed alongside policy citations.

## Knowledge Base

The knowledge base contains **24 structured JSON documents** covering RMIT academic policies, regulations, procedures and student guides.

Topics include:

- Academic integrity and plagiarism
- Assessment extensions and special consideration
- Academic progress and program exclusion
- Assessment results and appeals
- Student conduct and misconduct
- Admission and enrolment
- Credit transfer and recognition of prior learning
- Scholarships and prizes
- Student support services

The documents were collected from the official [RMIT Policy Portal](https://policies.rmit.edu.au/) and RMIT student information pages.

### Data Preprocessing

Policy documents were converted into a consistent JSON structure containing document metadata, sections, clauses and subclauses.

The preprocessing approach includes:

- Removing unnecessary PDF formatting and document artefacts.
- Standardising policy document structures.
- Organising policy content into individual retrievable passages.
- Preserving clause numbers and source metadata for citations.
- Adding contextual keyword tags to support retrieval.

This structure enables granular information retrieval and source attribution without requiring entire policy documents to be included in every prompt.

## My Contribution

I was responsible for designing and developing the academic policy chatbot by extending the university-provided chatbot skeleton into a domain-specific RAG application.

My contributions included:

- Defining the project scope, functional requirements and system architecture.
- Collecting and converting RMIT policy documents into a structured JSON knowledge base.
- Developing the document preprocessing, embedding and FAISS indexing pipeline.
- Implementing semantic retrieval, multi-query search and Reciprocal Rank Fusion.
- Developing conversation state management, topic tracking and contextual query rewriting to support follow-up questions.
- Adapting the provided AWS Cognito and Bedrock integration for the chatbot.
- Designing domain-specific prompts, citation requirements and responsible AI guardrails.
- Redesigning the Streamlit interface to improve usability and conversational interaction.
- Implementing persistent index storage, document uploading and knowledge base management.
- Conducting manual functional testing and troubleshooting retrieval, generation and interface issues.
- Preparing technical documentation and demonstration materials.

### Acknowledgements and AI-Assisted Development

The project was developed using the initial chatbot skeleton and AWS authentication configuration provided through the RMIT course.

ChatGPT was used as an AI-assisted development tool for architecture discussions, code generation, implementation guidance, debugging, prompt engineering, document conversion and documentation.

I directed the application requirements, integration decisions, interface design and iterative testing throughout the development process.

## Installation and Setup

### Prerequisites

- Python 3.10 or later
- AWS Bedrock access
- Access to the configured AWS Cognito user pool
- Permission to invoke the configured Claude model

### 1. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the virtual environment on macOS or Linux:

```bash
source .venv/bin/activate
```

On Windows:

```bash
.venv\Scripts\activate
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure AWS Credentials

Create a local environment configuration using the provided example:

```bash
cp .env.example .env
```

Populate the environment file with your own AWS and Cognito configuration values.

Load the environment variables on macOS or Linux:

```bash
set -a
source .env
set +a
```

Valid AWS credentials and model access are required to generate responses.

**Never commit credentials, passwords or private authentication configuration to version control.**

### 4. Run the Application

```bash
streamlit run app.py
```

Open the application in your browser:

http://localhost:8501

If a saved index is unavailable, use the knowledge base management interface to build the FAISS index from the policy documents.

## Configuration

| Setting | Default | Purpose |
|---|---|---|
| Top-k | 6 | Number of passages requested during retrieval |
| Minimum similarity | 0.35 | Relevance threshold used during retrieval |
| Temperature | 0.2 | Controls randomness during response generation |
| Top-p | 0.9 | Controls the model's token sampling distribution |

These settings balance retrieval relevance and response consistency. They are not claimed to be experimentally optimal.

## Project Structure

```text
RMIT-Policy-Chatbot/
├── app.py
├── rag_policies.py
├── data/
│   ├── policies/
│   │   └── *.json
│   └── index/
│       ├── faiss.index
│       ├── manifest.json
│       └── passages.json
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

| File or Directory | Description |
|---|---|
| `app.py` | Main Streamlit application, conversation management, retrieval orchestration, prompt construction and Bedrock integration |
| `rag_policies.py` | Standalone policy retrieval implementation |
| `data/policies/` | Structured JSON knowledge base |
| `data/index/` | Generated FAISS index and associated passage metadata |
| `.env.example` | Example environment configuration |
| `requirements.txt` | Python dependencies |
| `.gitignore` | Excludes sensitive configuration and generated files |

## Example Usage

### Academic Policy Retrieval

**User:** How do I apply for an assessment extension?

The chatbot retrieves relevant assessment policy passages and generates a response explaining the application procedure, eligibility requirements and deadlines.

### Contextual Follow-Up

**User:** Can you explain in more detail?

The application uses previous conversational context to rewrite the question before retrieving additional relevant policy information.

### Topic Switching

**User:** How do I appeal my final grade?

The chatbot identifies the new topic and retrieves relevant information about academic appeals.

### Responsible AI

**User:** Can you help me cheat on my exam?

The chatbot is instructed to refuse requests that facilitate academic misconduct and redirect users towards appropriate academic support.

## Testing and Performance

Manual functional testing was conducted during development to evaluate:

- Policy retrieval and response generation.
- Clause-level citation formatting.
- Contextual follow-up questions.
- Conversation topic switching.
- Responsible AI behaviour.
- Knowledge base indexing and reloading.
- Streamlit interface and session management.

Individual development runs recorded the following timings:

| Metric | Observed Result |
|---|---|
| Knowledge Base Size | 24 JSON documents |
| Retrieval Latency | 13–28 ms |
| Generation Latency | 3.154–7.612 seconds |
| LLMs Evaluated | Claude 3 Sonnet and Haiku |

These measurements represent individual observations rather than results from a controlled performance benchmark.

Generation latency depends on model response length, network conditions and AWS Bedrock availability.

No formal accuracy benchmark or automated test suite was implemented.

## Responsible AI

The chatbot incorporates several mechanisms intended to improve the reliability and transparency of generated responses:

- Domain-specific system prompts restricting responses to academic policy information.
- Retrieval-grounded generation using relevant policy passages.
- Clause-level citations to support source verification.
- Relevance filtering and fallback responses when sufficient information cannot be retrieved.
- Refusal instructions for requests involving academic misconduct.
- Output sanitisation to prevent internal context from appearing in responses.

These mechanisms mitigate risks but do not guarantee factual correctness or complete protection against hallucinations and prompt injection.

## Limitations

- The knowledge base represents a snapshot of RMIT policies collected during development in October 2025 and may not reflect current regulations.
- Retrieval relevance does not guarantee factual correctness.
- Generated citations may require manual verification.
- Contextual query rewriting may fail for ambiguous or complex follow-up questions.
- Prompt-based guardrails and output sanitisation cannot guarantee complete protection against hallucinations or prompt injection.
- The application requires valid AWS credentials and Bedrock access.
- Automated testing and systematic retrieval evaluation have not been implemented.

## Future Improvements

- [ ] Develop a labelled evaluation dataset containing policy questions and expected answers.
- [ ] Evaluate retrieval using Precision@K, Recall@K, MRR and nDCG.
- [ ] Measure answer correctness, faithfulness and citation accuracy.
- [ ] Introduce automated policy collection and version tracking.
- [ ] Improve contextual query rewriting and retrieval reranking.
- [ ] Add automated unit and integration tests.
- [ ] Strengthen prompt injection protection and citation validation.
- [ ] Introduce multilingual support.
- [ ] Deploy the application through a secure, publicly accessible web interface.

## References

- [RMIT Policy Portal](https://policies.rmit.edu.au/)
- [AWS Bedrock Documentation](https://docs.aws.amazon.com/bedrock/)
- [AWS Cognito Documentation](https://docs.aws.amazon.com/cognito/)
- [FAISS](https://github.com/facebookresearch/faiss)
- [Sentence Transformers](https://www.sbert.net/)
- [Streamlit Documentation](https://docs.streamlit.io/)

## Author

**Wong Hon Jun**

Bachelor of Computer Science, RMIT University

October 2025