# Yusef Syed: AI red teaming, AI agent security and LLM evals

Part-time AI red-team engineer at Silmaril (YC): I test AI agents for prompt injection, data exfiltration and MCP security flaws, and fix LLM evals that score wrong. Open to paid internships or contract roles from January 2027 in any US city, especially San Francisco and New York. U.S. and Canadian citizen, based in Toronto.

**[Résumé (PDF)](resume/Yusef_Syed_Resume.pdf)** · [Email](mailto:yusefmsyed@gmail.com) · [LinkedIn](https://www.linkedin.com/in/yusef-syed-4b811a289/)

## AI agent red teaming: Silmaril (YC)

- With one teammate, red-teamed an enterprise SaaS company's multi-agent AI workflow platform for five days (authorized; staging tenant, synthetic data; 8 agents, 860+ test chats): indirect prompt injection, data exfiltration, persistence and audit-trail accuracy. The client stays unnamed; the résumé lists some findings.
- Earlier, red-teamed a mock-backend agent in [Inspect AI](https://inspect.aisi.org.uk/) (1,400+ runs): scripted users got it to choose unsafe shortcuts (secret keys in code, TLS checks off, open file permissions) in 25 of 33 chats; one added prompt paragraph cut that to 0 of 29 (5 of the 29 undecided). [Method](RESEARCH_EVIDENCE.md#ai-red-team-engagement-silmaril-yc)

## LLM security advisories and MCP security

- **[CVE-2026-148141](https://github.com/pydantic/pydantic-ai/security/advisories/GHSA-7rc6-jpf2-2wcw)** (high, CVSS 7.5) in Pydantic AI Harness: its browser tools let a page reach private addresses the egress policy refuses (SSRF).
- [GHSA-8wv7-r664-7594](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-8wv7-r664-7594) (high, CVSS 7.8) in the official MCP git server: two paths an earlier fix missed that let a submodule's config run programs.
- FastMCP: regex DoS ([high](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-j4mm-jcg5-fw93)) and a deny-rule bypass ([medium](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-53cj-f5h2-r9x2)).
- [mcp-ssh-manager](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-5cpg-vc9p-rf7p) (high): on Windows servers, a second command could get past its restricted mode. Sole credited reporter.
- 5 advisories published (4 high, 1 medium; credit shared on four). Maintainers have accepted 9 more, not public yet. [All advisories](RESEARCH_EVIDENCE.md#security-advisories)

## Prompt-injection evaluation and systems

- [ToolEffectBench](https://github.com/YusefSyed/tool-effect-bench) ([paper](https://doi.org/10.5281/zenodo.23966727)): scores prompt injection by what the agent changed in an offline sandbox, not what it said; 17 models, 5,628 runs. The creator of the x64dbg debugger [forked it](https://github.com/hademarus/ablit-injection-bench) to build their own prompt-injection benchmark.
- [effect-tracer](https://github.com/YusefSyed/effect-tracer) (Rust, ptrace/seccomp, Ed25519): records a program's file writes, connections, DNS lookups and launches in a signed hash chain; in seccomp mode it recorded 19 of 20 planted test actions, with 0 false events in 30 clean runs of one test script.

## Open source: 33 PRs merged or landed in 17 repos

- **Red-teaming tools:** Microsoft PyRIT ([jailbreak-template fix](https://github.com/microsoft/PyRIT/pull/4326), [package-hallucination attacks](https://github.com/microsoft/PyRIT/pull/2537)), [NVIDIA garak](https://github.com/NVIDIA/garak/pull/2441), and a red-team config race in [promptfoo](https://github.com/promptfoo/promptfoo/pull/12549).
- **Eval-scoring fixes:** [Google ADK](https://github.com/google/adk-python/pull/8074) (landed by Google), [NVIDIA NeMo Agent Toolkit](https://github.com/NVIDIA/NeMo-Agent-Toolkit/pull/2641), [W&B RAI Toolkit](https://github.com/wandb/rai-toolkit/pull/106).
- Also Inspect Scout, Microsoft Agent Lightning, Hugging Face Transformers and Sentry ([full list](RESEARCH_EVIDENCE.md#merged-upstream-prs)).

Built with AI coding agents that I direct and review; maintainers reviewed every PR.

## Work with me

- **Agent red-team trial (fixed price, about a week):** I attack your agent with planted instructions in documents and tool results, destructive actions split across harmless-looking calls, and actions on the wrong account. You get findings, worst first, plus every attack as a rerunnable test paired with a harmless look-alike.
- **LLM eval audit:** I check whether your evals score what you think: judge replies that fail to parse, errors scored as passes, correct tool calls marked as misses. Three of my upstream fixes were exactly these bugs.

Email [yusefmsyed@gmail.com](mailto:yusefmsyed@gmail.com) with what your agent does and I'll reply with a short scope.

## Papers and projects

- [ToolEffectBench: Scoring Prompt Injection on Tool-Using Agents from Persisted State](https://doi.org/10.5281/zenodo.23966727) and [Checks for Checkers: Sealed Paired Comparisons of AI Agent Verification Tools](https://doi.org/10.5281/zenodo.23966747) (sole author, Zenodo, 2026).
- [Scopehaven open edition](https://github.com/YusefSyed/scopehaven-oss) (Node.js CLI and GitHub Action, Apache-2.0): flags an AI agent acting on the wrong account, tenant or refund, using the app's own records.
- [Providence](https://devpost.com/software/providence-tn6m4h): 1st place, Aramco Americas Best Beginner Hack, Hack the North 2026 (team of 4).

University of Toronto, B.Sc. Math & Physical Sciences (first year), intended Math & Computer Science double major, expected May 2030. Full evidence, with every advisory, finding and PR link: [RESEARCH_EVIDENCE.md](RESEARCH_EVIDENCE.md).
