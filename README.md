# Prompt-to-RAG Starter on AWS

A prompt for creating a beginner-friendly, Kendra-backed enterprise RAG starter on AWS.

The prompt guides a developer through the first mile of building an internal knowledge assistant: configuring AWS access, preparing an S3 document source, connecting Amazon Kendra, validating Amazon Bedrock Claude access, and then scaffolding a small RAG application with citations and a user-facing input interface.

## What It Generates

- A Kendra-backed RAG starter app
- Amazon S3 document setup guidance
- `.env.example` and AWS login guidance
- Validation scripts for AWS, S3, Kendra, and Bedrock Claude
- A Streamlit, React, API-only, desktop, or Slack input interface
- Security, cost, cleanup, and troubleshooting notes

## Why This Exists

Many RAG examples start at the chatbot layer. This prompt starts earlier: it guides developers through AWS configuration, S3 document setup, Kendra retrieval, Bedrock Claude validation, and then scaffolds a cited RAG interface.

The goal is not to generate a large production architecture in one shot. The goal is to help a developer move step by step from AWS setup to a working Kendra-backed RAG starter.

## AWS Services Used

- Amazon S3
- Amazon Kendra
- Amazon Bedrock
- AWS IAM
- AWS CLI
- AWS Lambda and Amazon API Gateway, optional
- Amazon Cognito, optional
- Amazon CloudWatch, optional

## Recommended Use

Paste the contents of [`PROMPT.md`](./PROMPT.md) into a coding assistant inside an empty folder or an existing project.

The assistant should first ask setup questions, generate `.env.example`, guide AWS login, validate S3/Kendra/Bedrock access, and only then scaffold the application.

## Example Inputs

See [`examples/sample-user-input.md`](./examples/sample-user-input.md).

## Expected Output

See [`examples/expected-output-summary.md`](./examples/expected-output-summary.md).

## License

MIT
