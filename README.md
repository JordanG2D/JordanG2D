# Joshua Jordan

**Founder & Systems Architect at [Gen 2 Dynamics](https://github.com/Gen2Dynamics) · U.S. Army veteran · Dallas, Texas**

I design distributed software, evaluate AI agents and automate deployments. I’m especially interested in what happens when a worker stops halfway through a task or the same request arrives twice.

[Engineering portfolio](https://github.com/JordanG2D/engineering-portfolio) · [Company website](https://gen2dynamics.com/) · [jordan@gen2dynamics.com](mailto:jordan@gen2dynamics.com)

## Selected work

- **Can a retry charge twice?** [Compare PostgreSQL and Temporal](https://github.com/JordanG2D/engineering-portfolio/blob/main/projects/durable-policy-workflow.md) under the same simulated crashes and duplicate messages. The tests check the provider’s ledger as well as the workflow’s final state.
- **Can valid JSON hide a disagreement?** In a [16-case AI evaluation](https://github.com/JordanG2D/soc-triage-evals), both models returned valid structured output after a harness correction. Each matched 15 of 16 AI-authored reference decisions.
- **Can we recover a failed release?** The [platform automation lab](https://github.com/JordanG2D/platform-automation-lab/blob/main/docs/qualification.md) exercised a deliberately unhealthy release and verified recovery to the known-good image on OKD.

## Upstream work

Dreamshift once treated a token count of 402 in an HTTP 429 response as exhausted quota and stopped retrying. I compared the behavior before and after the fix and approved a narrower patch after review. Codex implemented and tested the change under my direction. [Dreamshift merged the fix and regression test](https://github.com/dreamshiftdev/dreamshift/pull/7825).

For OpenAI Codex, I reported a [Unix installer defect](https://github.com/openai/codex/issues/70494) and a [Linux workspace startup failure](https://github.com/openai/codex/issues/69241). The issue threads document the reproductions and current status.

At G2D, I set the scope and acceptance tests. AI agents help implement, test and review the work. The portfolio documents my role in each internal demonstration. The examples do not represent customer or federal past performance.
