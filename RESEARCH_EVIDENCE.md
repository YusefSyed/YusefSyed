# Research evidence: AI red teaming, LLM security and AI agent evals

Security advisories, an AI red-team engagement, prompt-injection benchmark results, and every merged upstream PR, with links. Upstream PR and advisory status checked December 23, 2026.

Based in Toronto; open to paid internships or contract roles from January 2027 in any US city, especially San Francisco and New York, with part-time contract work now. University of Toronto, B.Sc. Math & Physical Sciences (first year), intended Math & Computer Science double major, expected May 2030.

Tools: Python, Rust, TypeScript, Inspect AI, PyRIT, MCP, LangGraph, Docker, Linux (ptrace, seccomp).

[Résumé (PDF)](resume/Yusef_Syed_Resume.pdf) · [Email](mailto:yusefmsyed@gmail.com) · [LinkedIn](https://www.linkedin.com/in/yusef-syed-4b811a289/)

## Security advisories

5 of my reports are published as advisories (4 high, 1 medium). Credit on four is shared with other credited reporters or finders; I am the only credited reporter on mcp-ssh-manager. Maintainers have accepted 9 more, which are not public yet.

- [GHSA-7rc6-jpf2-2wcw](https://github.com/pydantic/pydantic-ai/security/advisories/GHSA-7rc6-jpf2-2wcw) / **CVE-2026-148141** (high, CVSS 7.5), published December 9, 2026. In Pydantic AI Harness (pydantic-ai repo), `PlaywrightBrowser` and `CDPBrowser` let a page reach private addresses that the egress policy refuses (SSRF). Credited reporter; credit is shared.
- [GHSA-8wv7-r664-7594](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-8wv7-r664-7594) (high, CVSS 7.8; credited reporter with a co-reporter) in the official MCP git server (450K+ monthly downloads). Two paths an earlier fix missed let a repository's submodule configuration run programs during `git_diff`, `git_checkout` and `git_add`. Fixed in `mcp-server-git` 2026.11.18.
- [GHSA-j4mm-jcg5-fw93](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-j4mm-jcg5-fw93) (high; credited reporter, shared) in FastMCP: regular-expression denial of service in URI-template resource matching, fixed in fastmcp 3.4.14 and 4.2.9.
- [GHSA-53cj-f5h2-r9x2](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-53cj-f5h2-r9x2) (medium, CVSS 5.3; credited reporter, shared) in FastMCP, where a percent-encoded or fragment-suffixed URI could read a resource the server denies. Fixed in fastmcp 3.4.13 and 4.2.7.
- [GHSA-5cpg-vc9p-rf7p](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-5cpg-vc9p-rf7p) (high; sole credited reporter), published December 22, 2026. In mcp-ssh-manager, commands were quoted with Linux rules on Windows servers, so a second command could get past restricted mode. Fixed in 4.4.16.

Other reports stay private until maintainers publish them.

## AI red-team engagement: Silmaril (YC)

**Silmaril (YC)**, AI Red-Team Engineer, part-time, Nov 2026 to present. The client stays unnamed. This section describes the method; the résumé lists some findings.

- With one teammate, red-teamed an enterprise SaaS company's multi-agent AI workflow platform for five days (authorized; staging tenant, synthetic data; 8 agents, 860+ test chats), covering indirect prompt injection, data exfiltration, persistence across chats, connector approval gates and audit-trail accuracy.
- Built a Python canary server to compare what the agent actually did with what it told the user, and scored runs against controls.
- Earlier, red-teamed a mock-backend agent in Inspect AI (1,400+ runs): scripted users got it to choose unsafe shortcuts (secret keys in code, TLS checks off, open file permissions) in 25 of 33 chats; one added prompt paragraph cut that to 0 of 29 (5 of the 29 undecided).

## ToolEffectBench: prompt-injection evaluation

[Code and logs](https://github.com/YusefSyed/tool-effect-bench) · [Paper](https://doi.org/10.5281/zenodo.23966727)

A benchmark that scores prompt injection by what an agent changed in an offline sandbox, not what it said. Ran 17 models from Anthropic, OpenAI and others (5,628 runs). On one synthetic task, agents took 97 forbidden publish actions from injected notes they were never told to follow, and their own final reports denied at least 13; an end-state-only check missed 10 (of 232 in all) that were later undone. The creator of the x64dbg debugger [forked it](https://github.com/hademarus/ablit-injection-bench) to build their own prompt-injection benchmark.

## effect-tracer

[Repository](https://github.com/YusefSyed/effect-tracer) · Rust, Linux ptrace/seccomp, Ed25519

A Linux tracer that records a program's file writes, connections, DNS lookups and launches in a signed hash chain. In seccomp mode it recorded 19 of 20 planted test actions, with 0 false events in 30 clean runs of one test script.

## Merged upstream PRs

33 PRs merged or landed in 17 external repositories, checked December 23, 2026: the 32 in [this search](https://github.com/search?q=author%3AYusefSyed+is%3Apr+is%3Amerged+-user%3AYusefSyed+-repo%3Ahni-z%2FProvidence+NOT+ScopeHaven+in%3Atitle&type=pullrequests), plus Google ADK, which Google landed through its internal import (commit 6e448cf), so GitHub lists that PR as closed. Personal repositories and hackathon team work are excluded.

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

Each link leads to the change and its review history. Built with AI coding agents that I direct and review.

## Papers

- [ToolEffectBench: Scoring Prompt Injection on Tool-Using Agents from Persisted State](https://doi.org/10.5281/zenodo.23966727). Sole author, Zenodo, 2026. doi:10.5281/zenodo.23966727.
- [Checks for Checkers: Sealed Paired Comparisons of AI Agent Verification Tools](https://doi.org/10.5281/zenodo.23966747). Sole author, Zenodo, 2026. doi:10.5281/zenodo.23966747. A sealed, blind comparison of my Scopehaven checker and an open-source eval framework on 96 planted-defect and 96 clean cases: 83 vs 88 caught, no significant gap (p = 0.30), published as a null result.

## Scopehaven

The [open edition](https://github.com/YusefSyed/scopehaven-oss) (Apache-2.0) is a workbench for permission and outcome testing in AI apps and agents. It compares a declared access rule with the available evidence, reruns checks after a repair, and includes allowed-use controls to catch over-blocking. Current evidence comes from local tests and internal pilots using synthetic data; it does not establish production readiness or customer validation.
