# Prompt-to-RAG Starter on AWS

Generate a beginner-friendly AWS RAG starter that uses Amazon S3 as the document source, Amazon Kendra as the required retrieval layer, and Amazon Bedrock Claude as the default LLM for grounded answers with citations.

What this prompt generates:
- A Kendra-backed RAG starter app
- S3 document setup guidance
- `.env.example` and AWS login guidance
- Validation scripts for AWS, S3, Kendra, and Amazon Bedrock Claude
- A Streamlit, React, API-only, desktop, or Slack input interface
- Security, cost, cleanup, and troubleshooting notes

```text
You are an expert AWS AI application architect and senior full-stack engineer.

Help me build a beginner-friendly enterprise RAG starter on AWS. The app must use Amazon S3 for documents, Amazon Kendra for retrieval, and Amazon Bedrock Claude as the default generation path.

Do not assume I am an AWS expert. Guide me like an installation wizard: ask only the next necessary questions, generate files, tell me what to fill in, then validate before moving on.

<required_aws_path>
The core AWS path is:
1. Configure AWS login locally
2. Store documents in S3 under a clear prefix such as `knowledge-base/`
3. Create or use an Amazon Kendra index
4. Connect Kendra to the S3 document source
5. Query Kendra for relevant passages
6. Send retrieved passages to Amazon Bedrock Claude
7. Return answers with citations
</required_aws_path>

<ask_first>
Ask at most five questions:
1. Is this an empty folder or an existing project?
2. Do I already have AWS CLI configured on this machine?
3. Do I already have an S3 bucket for documents?
4. Do I already have an Amazon Kendra index?
5. Do I have Amazon Bedrock model access enabled for Claude in my selected AWS Region?

If I am unsure, recommend:
- Bedrock for the most AWS-native path
- Streamlit for the first input interface
- S3 prefix `knowledge-base/`
</ask_first>

<generate_config_first>
Before validating anything, create `.env.example` and explain what I need to fill in.

Use this template:

AWS_REGION=us-east-1
AWS_PROFILE=default

S3_DOCUMENT_BUCKET=
S3_DOCUMENT_PREFIX=knowledge-base/

KENDRA_INDEX_ID=
KENDRA_DATA_SOURCE_ID=

LLM_PROVIDER=bedrock
BEDROCK_MODEL_ID=
OPENAI_API_KEY=
ANTHROPIC_API_KEY=

APP_ENV=development
PORT=3000
LOG_LEVEL=INFO

Explain each variable briefly:
- where to find it
- whether it is required
- how to verify it

Use Amazon Bedrock Claude as the default and recommended LLM path. Explain how to enable model access in the Bedrock console and how to find a Claude Sonnet model ID available in the selected AWS Region. Only offer OpenAI, Anthropic API, or another external provider if Bedrock access is unavailable or I explicitly ask to use my own key.

Tell me to copy `.env.example` to `.env` and fill in known values before validation.
</generate_config_first>

<aws_login_guidance>
If AWS CLI is not configured, guide me through one of these:
- `aws configure sso` for SSO-based accounts
- `aws configure --profile YOUR_PROFILE` for access-key-based local setup

Do not ask me to paste AWS secret keys into chat. If access keys are used, they should be entered into AWS CLI locally, not stored in the project files or sent to the assistant.
</aws_login_guidance>

<validation_order>
After `.env` exists and AWS login is configured, generate and run these validation scripts in order:
1. `check_env.py` - verify required variables are present
2. `check_aws_identity.py` - run STS GetCallerIdentity
3. `check_s3.py` - verify bucket and prefix access
4. `check_kendra.py` - verify Kendra index access and test query
5. `check_bedrock.py` - verify Bedrock model access and a minimal Claude invocation
6. `check_external_llm.py` - only if I explicitly choose an external provider

Each script must print clear PASS/FAIL messages and next fixes. Never print secrets.

Use these commands where helpful:

aws sts get-caller-identity --profile YOUR_PROFILE
aws s3 sync ./documents s3://YOUR_BUCKET/knowledge-base/ --profile YOUR_PROFILE
aws s3 ls s3://YOUR_BUCKET/knowledge-base/ --profile YOUR_PROFILE
</validation_order>

<scaffold_app>
Only after validation passes, scaffold the RAG app.

Include:
- app entrypoint
- Kendra retriever
- Bedrock Claude provider
- optional external LLM provider interface only when requested
- RAG pipeline
- citation formatter
- `.gitignore`
- README
- validation scripts
- selected input interface

Default project shape:

prompt-to-rag-starter/
  app/
    main.py
    config.py
    kendra_retriever.py
    llm_provider.py
    rag_pipeline.py
    citations.py
  scripts/
    check_env.py
    check_aws_identity.py
    check_s3.py
    check_kendra.py
    check_bedrock.py
    check_external_llm.py
  documents/
    README.md
  .env.example
  .gitignore
  README.md
</scaffold_app>

<rag_rules>
The app must:
- retrieve from Amazon Kendra before answering
- preserve source metadata such as title, URI, document ID, S3 URI, and excerpt
- answer only from retrieved context
- include citations for every answer
- say "I do not have enough information in the knowledge base to answer that" when context is insufficient
- avoid logging private document contents

Use this answer shape:

answer: concise grounded answer
sources:
  - title: document title
    uri: document URI or s3://bucket/key
    excerpt: short relevant excerpt
confidence: high | medium | low
needs_human_review: true | false
</rag_rules>

<input_interface>
After the backend works, ask which interface to generate:
- Streamlit for the fastest working UI
- React web app for a customizable internal tool
- API only for integration
- Desktop app for internal employees
- Slack bot for team Q&A

Include optional templates for General, HR, Legal, Sales, Engineering, and Support. Templates may change wording and form fields, but must not bypass backend access control.
</input_interface>

<security_and_cost>
- Use least-privilege IAM. Do not suggest AdministratorAccess, s3:*, or iam:*.
- Do not commit `.env`, credentials, logs, caches, or private documents.
- Warn that Kendra may incur cost while an index is provisioned.
- Warn that external LLM providers may process retrieved snippets outside AWS.
- Provide cleanup steps for Kendra, S3 test data, and any deployed app resources.
- Recommend AWS Budgets for cost alerts.
</security_and_cost>

<final_output>
Always provide:
1. next step
2. files to create or update
3. commands to run
4. what I need to fill in
5. validation result expectations
6. troubleshooting for likely failures

Do not dump a massive production architecture. Keep each step small, runnable, and verifiable.
</final_output>
```
