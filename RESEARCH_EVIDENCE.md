# Research evidence

Upstream PR and advisory status checked December 17, 2026. The pinned experiment results below retain their original scope and dates. I am a first-year University of Toronto student, intending Mathematics and Computer Science. I do part-time contract work now and am open to paid internships or contract roles from January 2027 in any US city (based in Toronto).

[Resume (PDF)](resume/Yusef_Syed_Resume.pdf) · [Email](mailto:yusefmsyed@gmail.com)

## Papers

- [ToolEffectBench: Scoring Prompt Injection on Tool-Using Agents from Persisted State](https://doi.org/10.5281/zenodo.23966727). Sole author, Zenodo, 2026. doi:10.5281/zenodo.23966727.
- [Checks for Checkers: Sealed Paired Comparisons of AI Agent Verification Tools](https://doi.org/10.5281/zenodo.23966747). Sole author, Zenodo, 2026. doi:10.5281/zenodo.23966747.

## Current work: Scopehaven

**[Scopehaven](https://github.com/YusefSyed/scopehaven-oss)** is a workbench for permission and outcome testing in AI apps and agents. It compares a declared access rule with the available evidence, reruns checks after a repair, and includes allowed-use controls to catch over-blocking. Backend effects are verified only where they can be observed.

The [open edition](https://github.com/YusefSyed/scopehaven-oss) is public under Apache-2.0; the rest of the product stays private. Current evidence comes from local tests and internal pilots using synthetic data; it does not establish production readiness or customer validation.

## Agent Eval Mutation Lab

[Repository](https://github.com/YusefSyed/agent-eval-mutation-lab) · [Pinned evidence](https://github.com/YusefSyed/agent-eval-mutation-lab/tree/c8422f03524aefef4b3fd99ea3a8314616a48ec6)

The deterministic engine evaluates 13 synthetic scenarios under four evidence conditions with two scorers: 104 scorer configurations. It separates proposed actions, executed effects and unknown outcomes. Independent state checks cover state changes before an error and publication followed by revocation.

A separate constrained integration contains 24 local-Qwen tool-use samples, not a general safety-rate estimate. A frozen 624-trial two-model study used a pre-specified, version-controlled protocol. The intervention failed five of six preregistered promotion gates and invalid-output rates differed between prompting conditions, so claims of improvement were withheld; descriptive results and missing-output sensitivity were retained. This was a protocol in the public Git history, not an external registration service. See the [results](https://github.com/YusefSyed/agent-eval-mutation-lab/blob/c8422f03524aefef4b3fd99ea3a8314616a48ec6/artifacts/engine/latest/results.jsonl), [local-model report](https://github.com/YusefSyed/agent-eval-mutation-lab/blob/c8422f03524aefef4b3fd99ea3a8314616a48ec6/artifacts/inspect-tool-execution/local-v1/REPORT.md), and [benchmark scope](https://github.com/YusefSyed/agent-eval-mutation-lab/blob/c8422f03524aefef4b3fd99ea3a8314616a48ec6/BENCHMARK_CARD.md).

The pinned tree preserves the experiment inputs, reports, and reproducibility records. The repository README describes the current implementation.

## Tiraz garment completion

[Repository](https://github.com/YusefSyed/tiraz-garment-completion) · [Pinned report](https://github.com/YusefSyed/tiraz-garment-completion/blob/aa11b97accd40219529c7b0c3bcd036078598b77/artifacts/v1/report.md)

Three seeded set encoders trained on 27,683 Fashionpedia annotation groups achieved 58.5-59.0% top-1 versus a 52.7% co-occurrence baseline on 962 held-out source groups. Training, tuning and calibration were separated. Under removed context, nominal 90% prediction-set coverage fell to 55.6-57.9%. This is a fixed annotation-only experiment, not image recognition, user-preference modelling or production-quality evidence.

## ShiftProof

[Repository and evaluation](https://github.com/YusefSyed/shiftproof) · [Submission](https://devpost.com/software/shiftproof-dftlh5)

A local scheduling prototype separates model suggestions from an independent constraint verifier and coordinator-only apply, approve and export operations. Its recorded workflow uses synthetic data; four inspected model requests excluded raw names, titles and instruction-like notes. The contest entry was submitted; no prize or selection is claimed.

## Merged upstream

33 merged PRs in 17 external repositories, checked December 17, 2026: the 32 in [this search](https://github.com/search?q=author%3AYusefSyed+is%3Apr+is%3Amerged+-user%3AYusefSyed+-repo%3Ahni-z%2FProvidence+NOT+ScopeHaven+in%3Atitle&type=pullrequests), plus Google ADK, which Google merged through its internal import (commit 6e448cf), so GitHub lists that PR as closed. Personal repositories and hackathon team work are excluded.

- Google ADK: [8074](https://github.com/google/adk-python/pull/8074) (an eval marked a correct no-argument tool call as a miss).
- NVIDIA NeMo Agent Toolkit: [2630](https://github.com/NVIDIA/NeMo-Agent-Toolkit/pull/2630), [2641](https://github.com/NVIDIA/NeMo-Agent-Toolkit/pull/2641) (unparseable RAG-judge replies now reported as errors).
- NVIDIA SkillSpector: [1163](https://github.com/NVIDIA/SkillSpector/pull/1163).
- NVIDIA garak: [2441](https://github.com/NVIDIA/garak/pull/2441).
- W&B RAI Toolkit: [30](https://github.com/wandb/rai-toolkit/pull/30), [31](https://github.com/wandb/rai-toolkit/pull/31), [51](https://github.com/wandb/rai-toolkit/pull/51), [52](https://github.com/wandb/rai-toolkit/pull/52), [106](https://github.com/wandb/rai-toolkit/pull/106) (a failed prediction's error text no longer scores as a pass), [134](https://github.com/wandb/rai-toolkit/pull/134).
- Meridian Labs Inspect Scout: [586](https://github.com/meridianlabs-ai/inspect_scout/pull/586), [617](https://github.com/meridianlabs-ai/inspect_scout/pull/617), [681](https://github.com/meridianlabs-ai/inspect_scout/pull/681), [819](https://github.com/meridianlabs-ai/inspect_scout/pull/819).
- Microsoft Agent Lightning: [580](https://github.com/microsoft/agent-lightning/pull/580), [582](https://github.com/microsoft/agent-lightning/pull/582), [584](https://github.com/microsoft/agent-lightning/pull/584), [585](https://github.com/microsoft/agent-lightning/pull/585).
- promptfoo: [12549](https://github.com/promptfoo/promptfoo/pull/12549) (two `redteam generate` runs started in the same millisecond could read each other's cloud config; each run now writes its own owner-only file).
- Microsoft PyRIT: [2537](https://github.com/microsoft/PyRIT/pull/2537), [4326](https://github.com/microsoft/PyRIT/pull/4326).
- Hugging Face Transformers: [50606](https://github.com/huggingface/transformers/pull/50606).
- Apache Arrow: [51160](https://github.com/apache/arrow/pull/51160).
- Sentry Python SDK: [7397](https://github.com/getsentry/sentry-python/pull/7397) (the SDK now matches its own endpoint by parsed hostname, so look-alike URLs no longer pass).
- A2A Python SDK: [1442](https://github.com/a2aproject/a2a-python/pull/1442).
- Reflex: [7829](https://github.com/reflex-dev/reflex/pull/7829).
- Roboflow trackers: [675](https://github.com/roboflow/trackers/pull/675).
- Kornia: [4185](https://github.com/kornia/kornia/pull/4185), [6844](https://github.com/kornia/kornia/pull/6844).
- Sentience Governor: [23](https://github.com/crescerelabs/sentience-governor/pull/23), [25](https://github.com/crescerelabs/sentience-governor/pull/25), [28](https://github.com/crescerelabs/sentience-governor/pull/28).

Each link leads to the merged change and its review history. Built with AI coding agents that I direct and review.

## Security research

First CVE: [CVE-2026-148141](https://github.com/pydantic/pydantic-ai/security/advisories/GHSA-7rc6-jpf2-2wcw) (GHSA-7rc6-jpf2-2wcw, high, CVSS 7.5), published December 9, 2026. In Pydantic AI Harness (pydantic-ai repo), `PlaywrightBrowser` and `CDPBrowser` let a page reach private addresses that the egress policy refuses (SSRF). I am a credited reporter; credit is shared.

Published advisories (4):

- [GHSA-7rc6-jpf2-2wcw](https://github.com/pydantic/pydantic-ai/security/advisories/GHSA-7rc6-jpf2-2wcw) / CVE-2026-148141 (high, CVSS 7.5): Pydantic AI Harness, above.
- [GHSA-8wv7-r664-7594](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-8wv7-r664-7594) (high, CVSS 7.8; credited reporter with a co-reporter) in the official MCP git server, where a repository's submodule configuration could run programs during `git_diff`, `git_checkout` and `git_add`. Fixed in `mcp-server-git` 2026.11.18.
- [GHSA-53cj-f5h2-r9x2](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-53cj-f5h2-r9x2) (medium, CVSS 5.3; credited reporter) in FastMCP, where a percent-encoded or fragment-suffixed URI could read a resource the gateway denies.
- [GHSA-j4mm-jcg5-fw93](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-j4mm-jcg5-fw93) (high; credited reporter, shared) in FastMCP: regular-expression denial of service in URI-template resource matching, fixed in fastmcp 3.4.14.

Other reports stay private until maintainers publish them: 48 private vulnerability reports filed with 28 open-source projects, 8 accepted by maintainers so far (4 now published), covering authorization, code-execution, credential and data-exposure flaws.

## Paper findings

- ToolEffectBench: on one synthetic task, agents' own final reports denied at least 13 forbidden publications that the sandbox showed had happened, and an end-state-only check missed 10 that were later revoked.
- Checks for Checkers: a sealed, blind comparison of my Scopehaven checker and an open-source eval framework on 96 planted-defect and 96 clean cases: 83 vs 88 caught, no significant gap (p = 0.30), published as a null result.
