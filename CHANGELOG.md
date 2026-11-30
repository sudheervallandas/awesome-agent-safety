# Changelog

## 2026-11-30 — v0.3.0: community additions

- Merged PR #1: [receipts](https://github.com/mycelium-being/receipts) (MIT, new — evaluate) — flags invented quotes and unbacked done-claims.
- Merged PR #2: [HOL Guard](https://github.com/hashgraph-online/hol-guard) (Apache-2.0) — plugin scanning + pre-action approval controls for coding agents.
- Merged PR #3: [pay-safely](https://github.com/screwtapeai/pay-safely) (MIT, new — evaluate) — pre-payment seller checks for agents.
- Merged PR #6: [BotVow](https://github.com/Santiago1971/botvow) (MIT code / CC BY 4.0 spec, new — evaluate) — co-signed tamper-evident agent agreement records.
- Added [ARQUÍA-EVAL-001](https://github.com/argensite/arquia-eval-001) (MIT, new — evaluate) from #5 — offline authority-revocation tests.
- Declined #4 (Screwtape.ai commercial service): OSS exists for that function (pay-safely, PR #3), per CONTRIBUTING rules.

## 2026-10-08 — v0.2.1: review fixes

- Softened "every entry checked" to spot-checked + preprint labels.
- Fixed CaMeL entry to the paper's own numbers (77% AgentDojo with provable
  security vs 84% undefended); dropped the secondary-source 949-run claim.
- Moved general governance (NIST RMF, EU AI Act, safety cases, auditing,
  open problems) to the appendix; governance section is agent-scoped only.
- Guardrail table Status column marked "as of 2026-10".
- Trimmed overlapping intro paragraphs; agent-only rule now covers
  standards/controls applied to agent deployments.
- Spot-checked 6 more 2026 preprints against arXiv abstracts; trimmed two
  descriptions to abstract-confirmed claims.

## 2026-10-08 — v0.2.0: quality pass

- Removed duplicate entries (each paper linked once).
- Moved non-agent items (SORRY-Bench, Aegis2.0, AI Risk Repository, systemic-risks
  taxonomy, sycophancy, chat-LLM guardrail SoK) to a labeled appendix.
- Dropped point-in-time citation counts; kept publication years.
- Fixed OWASP Agentic Top 10 URL (was pointing at the general LLM project page).
- Added verified foundations: Greshake et al. indirect prompt injection (2023),
  CaMeL (Google DeepMind, 2025), Willison's lethal trifecta, WASP and OS-Harm
  benchmarks (both NeurIPS 2025).
- Spot-checked 2026 arXiv IDs (Chronos, A2ABreak) — both resolve; tagged preprint.
- Added guardrail comparison table and "why this list".

## 2026-10-08 — v0.1.0: initial list

- Holistic agent-only README: threat models, autonomy risks, prompt injection,
  memory/RAG/tool/MCP-A2A security, guardrails, evals, incidents, governance,
  frameworks; CONTRIBUTING, CC0/MIT LICENSE, link-check CI.
