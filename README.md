# RMIT Policy Chatbot

A chatbot that answers students' questions about RMIT academic policies and cites the clauses it used. Built for a Data Communications assignment in the RMIT Bachelor of Computer Science, October 2025.

This is a student project, not an official RMIT service. Check the current policy before relying on an answer.

## How it works

1. **Load:** policy documents are read from JSON and split into clauses and subclauses.
2. **Index:** each passage is turned into an embedding with `sentence-transformers` and stored in a FAISS index.
3. **Retrieve:** follow-up questions are rewritten with context from the chat, then matched against the index.
4. **Answer:** Claude 3 Haiku, through AWS Bedrock, answers from the retrieved clauses with citations.
5. **Clean up:** the answer is sanitised so hidden context doesn't appear in it.

## My contribution

TODO: describe your part, credit your teammates, and say where you used AI tools.

## Run it

You need Python 3.10 or later, and an AWS account with Bedrock and Cognito set up.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env      # then fill in your own values
set -a; source .env; set +a
streamlit run app.py
```

Open http://localhost:8501.

## Settings

| Setting | Default |
|---|---|
| Passages retrieved | 6 |
| Minimum similarity | 0.35 |
| Temperature | 0.2 |
| Top-p | 0.9 |

## Files

| File | Purpose |
|---|---|
| `app.py` | Streamlit app, retrieval, prompts and Bedrock calls |
| `rag_policies.py` | Standalone retrieval code |
| `data/policies/` | 24 policy files in JSON |

## Limitations

- There are no automated tests or measured accuracy results.
- The policy files are a snapshot and may be out of date.
