# AI usage

| Task | Tool | What I accepted as-is | What I changed, and why |
|---|---|---|---|
| Frontend (HTML, CSS, JavaScript) | Claude Code | Generated page structure and styling | Used relative `/api/loans` paths and added a static test that fails if database terms or hard-coded addresses appear. |
| Backend (FastAPI app, configuration, database pool, retry monitor, endpoints, header middleware) | Claude Code | Most of the generated code, after review and passing tests | Tests found a malformed `DATABASE_URL` with a bad port being accepted, a lone surrogate character turning a 422 into a 500, and non-finite retry settings being accepted. Each was fixed and covered by a test. |
| Database migration and seed files | Claude Code | Schema and seed rows | The seed inserted rows in a different order than listed; fixed with a sort key. |
| Documentation (README, branching guide, issues, evidence) | Claude Code | Structure and wording after review | Removed claims that were not verified. |

Where the AI was wrong or misleading: it added unnecessary rollout restart code to `scripts/deploy.sh` and defaulted the image tag to `v1`; I noticed both while reviewing the script and testing the version tags. Its first fix for the lone-surrogate bug was unnecessary, because Pydantic already rejects that input; the failing tests showed the real cause was the error response could not be encoded.
