# Yusef Syed

I red-team AI agents and audit LLM evals. Open to paid internships or contract roles from January 2027 in any US city (based in Toronto); part-time contract work now. U.S. and Canadian citizen.

**[Résumé (PDF)](resume/Yusef_Syed_Resume.pdf)** · [Email](mailto:yusefmsyed@gmail.com) · [LinkedIn](https://www.linkedin.com/in/yusef-syed-4b811a289/)

## Proof

| | |
|---|---|
| Security | **[CVE-2026-148141](https://github.com/pydantic/pydantic-ai/security/advisories/GHSA-7rc6-jpf2-2wcw)** (high, CVSS 7.5) in Pydantic AI Harness: its browser tools let a page reach private addresses the egress policy refuses. Credited reporter on 4 published advisories; the others are in the [official MCP git server](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-8wv7-r664-7594) (high, 7.8) and FastMCP ([high](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-j4mm-jcg5-fw93), [medium](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-53cj-f5h2-r9x2)) |
| Agent red teaming | Part-time contract red-teaming multi-tool LangGraph agents with Inspect AI for a YC-backed AI startup (client confidential). Merged a [promptfoo fix](https://github.com/promptfoo/promptfoo/pull/12549) so concurrent red-team runs no longer read each other's config |
| Evals that score correctly | Merged fixes in [Google ADK](https://github.com/google/adk-python/pull/8074), [NVIDIA NeMo Agent Toolkit](https://github.com/NVIDIA/NeMo-Agent-Toolkit/pull/2641) and [W&B RAI Toolkit](https://github.com/wandb/rai-toolkit/pull/106) |
| Open source | **33 merged PRs in 17 repos**, including Google ADK, NVIDIA, Microsoft PyRIT, promptfoo, Hugging Face Transformers and Sentry ([full list](RESEARCH_EVIDENCE.md#merged-upstream)) |
| Prompt-injection research | [ToolEffectBench](https://github.com/YusefSyed/tool-effect-bench) ([paper](https://doi.org/10.5281/zenodo.23966727)): scores injection by what the agent changed in an offline sandbox, not what it said; 17 models, 5,628 runs |
| Systems | [effect-tracer](https://github.com/YusefSyed/effect-tracer) (Rust, ptrace/seccomp, Ed25519): caught 19 of 20 seeded bypasses at 1.1-1.9x overhead in seccomp mode |

Built with AI coding agents that I direct and review; maintainers reviewed and merged every PR.

## Work with me

- **Agent red-team trial (fixed price, about a week):** I attack your agent with planted instructions in documents and tool results, destructive actions split across harmless-looking calls, and actions on the wrong account. You get findings, worst first, plus every attack as a rerunnable test paired with a harmless look-alike.
- **Eval audit:** I check whether your evals score what you think: judge replies that fail to parse, errors scored as passes, correct tool calls marked as misses. Three of my merged fixes were exactly these bugs.

Email [yusefmsyed@gmail.com](mailto:yusefmsyed@gmail.com) with what your agent does and I'll reply with a short scope.

## Papers and projects

- [ToolEffectBench: Scoring Prompt Injection on Tool-Using Agents from Persisted State](https://doi.org/10.5281/zenodo.23966727) and [Checks for Checkers: Sealed Paired Comparisons of AI Agent Verification Tools](https://doi.org/10.5281/zenodo.23966747) (sole author, Zenodo, 2026).
- Built an evaluation harness for prompt-injection defences on self-hosted open models.
- [Scopehaven open edition](https://github.com/YusefSyed/scopehaven-oss) (Node.js CLI and GitHub Action, Apache-2.0): flags an AI agent acting on the wrong account, tenant or refund, using the app's own records.
- [Providence](https://devpost.com/software/providence-tn6m4h): 1st Place, Aramco Americas Challenge (Best Beginner Hack), Hack the North.

More detail: [RESEARCH_EVIDENCE.md](RESEARCH_EVIDENCE.md). First year at the University of Toronto, intended Math + CS.
