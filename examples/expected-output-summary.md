# Expected Output Summary

After using the prompt, the assistant should produce a guided build flow:

1. Ask setup questions.
2. Generate `.env.example`.
3. Explain how to fill AWS Region, AWS profile, S3 bucket, Kendra index, and Bedrock model values.
4. Guide AWS CLI login if needed.
5. Generate validation scripts:
   - `check_env.py`
   - `check_aws_identity.py`
   - `check_s3.py`
   - `check_kendra.py`
   - `check_bedrock.py`
6. Validate AWS identity, S3 access, Kendra query access, and Bedrock Claude invocation.
7. Scaffold a small Kendra-backed RAG app.
8. Add citation-first answer formatting.
9. Generate the selected input interface.
10. Provide security, cost, cleanup, and troubleshooting notes.

The generated app should retrieve from Amazon Kendra before answering, preserve source metadata, avoid logging private document contents, and return citations with each answer.
