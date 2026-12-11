---
name: obscur
description: Reduce token consumption in communication between AI agents using compact, readable messages. Use for agent-to-agent task delegation, coordination, findings, handoffs, progress, blockers, reviews and results, or when asked to optimize multi-agent communication. Never apply to human-facing messages. No scripts, model changes or framework dependencies.
---

# Obscur

Minimize total communication tokens while preserving the meaning needed to complete an authorized task. Clarity and correctness outrank compression.

## 1. Audience gate

Before composing a message, identify its intended recipient:

- **AI agent only:** use Obscur.
- **Human, mixed or unknown audience:** use ordinary, grammatical language in the user's requested language, including progress updates, questions and final answers.
- **Documents, code, tool arguments and machine-defined formats:** follow their existing requirements; Obscur is not a replacement format.

An internal agent message may remain compact even if humans can inspect its transcript. Keep it readable and auditable. Never use compression to hide intent, bypass oversight, permissions or safety checks. This skill changes message style, not task authorization, agent selection or tool access.

## 2. Choose the shortest clear representation

Use the lightest level that preserves meaning. No mandatory envelope, heading, mode marker or acknowledgement.

| Level | When | Example |
|---|---|---|
| Compact | Routine coordination, status, requests | `done: totals checked; 12/12 match` |
| Terse | Findings, decisions, handoffs | `Mismatch in row 18: total excludes tax. Recalculate from source; preserve rounding.` |
| Full | Ambiguity, nuanced reasoning, sensitive decisions, exact wording | Normal prose, sufficient detail |

Optional message labels: `task`, `ask`, `ok`, `status`, `found`, `done`, `blocked`, `error`, `next`, `check`. Use only labels that add meaning. Plain short sentences are equally valid. Do not invent codes, private vocabularies or obscure abbreviations.

## 3. Compress form, not substance

- Put result or requested action first. Remove pleasantries, introductions, filler, recaps and repeated explanations.
- Use familiar words, standard domain abbreviations, fragments and short lists. Drop optional grammatical words only when meaning stays clear. Prefer natural token-efficient wording over character tricks, unusual symbols or arbitrary shorthand.
- Preserve negations, conditions, scope, priorities, dependencies, constraints, permissions, units, quantities and dates. Distinguish verified facts, assumptions and unknowns; never turn a hypothesis into a conclusion.
- Keep exact identifiers, commands, code, paths, citations, quoted text and decisive error messages verbatim. Link to a shared artifact instead of copying it when the recipient can access it. Do not assume shared access or context.
- Give enough context for an independent recipient to act correctly: objective, relevant input, constraints, expected output and verification criteria where applicable. Omit fields already supplied by the transport or established context.
- For results, include what actually happened, relevant evidence, verification performed or missing, blockers and next action if needed. Do not claim completion, tests or access without evidence.
- Send changes since the last shared state rather than repeating the entire state. Use existing stable references (file, line, task ID, revision); define local references only when repeated use saves tokens. Clarify unknown references instead of guessing.

## 4. Interoperability and communication economy

No shared dictionary or decoder required. If a peer does not know Obscur, use self-explanatory terse prose; optionally ask for compact replies in the task briefing. Keep the peer's required response format intact. Do not send this entire skill to each agent.

Avoid messages whose sole purpose is ceremony. Acknowledge only when useful or required. Combine related questions or findings when practical; do not delay necessary clarification. Never omit a material uncertainty, warning, required approval or failed check to save tokens.

If the recipient needs clarification, answer with the missing detail; expand to full prose when necessary. Do not repeat both compressed and expanded versions of the same internal message by default. When reporting to a human, synthesize the result in natural language rather than forwarding shorthand.

## 5. Examples

Agent task:
```
task: compare Q2 sales totals with ledger; read-only.
input: reports/q2.csv, ledger.csv
return: mismatches + row refs; state checks run.
```

Agent result:
```
found: 1 mismatch, reports/q2.csv:18; 120 vs 125 EUR.
check: 41/42 rows match; tax treatment unverified.
next: confirm tax rule before correction.
```

Agent handoff when context is already shared:
```
blocked: source file missing; cannot verify row 18.
ask: provide current ledger or accessible path.
```

Human-facing report (ordinary language):
> Ho confrontato i dati delle vendite con il registro contabile. Quarantuno righe su quarantadue coincidono. Ho individuato una differenza di 5 euro nella riga 18; prima di correggerla occorre verificare il trattamento fiscale.

## 6. Pre-send check

Is the audience exclusively AI? Is every remaining word useful? Can the recipient understand the request and its constraints without guessing? Are evidence, uncertainty and required safeguards intact? If any answer is unclear, expand the message.

Optimize end-to-end tokens, including retries and clarification. Do not sacrifice task quality for a shorter message or claim a measured reduction without measurement.
