# Iterative Use Case Creator

Turns a plain-English feature description into a **structured, validated use-case state** — then applies new context as a *controlled patch* with a real changelog, instead of regenerating everything from chat scroll.

Built by a Business Analyst (BFSI) to answer a specific frustration: AI chat tools treat requirements as conversation. Every new detail regenerates the whole document, interpretations get silently baked in, and nobody can answer the simplest BA question — *"what changed, and why?"*

This tool treats requirements as **state**, not conversation.

## What it does (MVP)

1. **Generate V1** — paste a feature description; the app produces a structured use-case state: context register, assumptions, use cases (each with a BA-standard description) with main/alternate/exception flows, postconditions, and open questions.
2. **Add one piece of context** — e.g. *"The £25,000 daily limit is cumulative across all transfers made on the same calendar day."*
3. **Generate V2** — a classifier decides what kind of input this is; an iterator patches the existing state with stable IDs; the app computes an **ID-aware semantic diff** and renders a changelog of what actually changed, with the AI's rationale attached only to real changed paths.
4. **Export Excel** — download any version as a multi-sheet workbook (Use Cases, Flows, Context, Assumptions, Open Questions, Changelog) ready to drop into a BA's working files.

![Empty workspace](docs/screenshots/01-empty-workspace.png)
![V1 generated with context register](docs/screenshots/02-v1-generated.png)

## Architecture

| Layer | Tech |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind, three-panel workspace |
| API | Hono + tRPC, server-side AI gateway |
| Contracts | Zod schemas shared by frontend, backend, and AI output validation (`contracts/usecase.ts`) |
| AI | AI SDK `generateObject` with structured output; two-call orchestration (classifier → iterator) |
| State | Browser-local versioning (V1 → V2); no database in the MVP |

## Key engineering decisions

**1. Structured output is enforced, not hoped for.** The AI must return a Zod-validated JSON state (schema v1.3). Output is re-validated server-side — referential integrity, unique IDs, valid cross-links — before it ever becomes a version.

**2. Source-of-truth separation.** Explicit user facts live in the *context register*; material interpretations live as labelled *assumptions*; unresolved business decisions live as *open questions*. The model is forbidden from silently choosing an interpretation (e.g. it may not decide the transfer was "below £10,000" when the input never said so — that outcome belongs in an alternate flow).

**3. Never trust the model's self-report.** The AI proposes change explanations, but the changelog is computed by an ID-aware diff in app code. An AI explanation is displayed only if its path overlaps a real changed path — otherwise it's counted and discarded. In the verified V1→V2 run, this produced 6 real changes with correct rationale.

**4. Submit-and-poll job architecture.** The original design ran the AI call inside one synchronous HTTP request. Measured wall time was **73.8s** — longer than the hosting platform's proxy timeout, which killed the request and returned an HTML error page. All three available models were benchmarked (73.8s / 83.6s / 56.8s); none could beat the timeout reliably, and iteration makes *two* AI calls. The fix was architectural, not a retry button: the server starts a background job, returns a job ID in ~40ms, and the client polls a fast status endpoint every 2 seconds.

**5. Diagnose in layers.** The timeout bug was isolated by reproducing the exact client request with timing (`scripts/model-test.ts` is the model bake-off harness), separating client / app / platform / network causes before changing code.

## Test evidence

- Prompt/system-prompt iterated through scored versions (v1.0 → v1.4) with a fixed scorecard: source fidelity, flow logic, exception quality, traceability, assumption transparency. **Full evolution log: [docs/prompt-evolution.md](docs/prompt-evolution.md).**
- Real failure captured and fixed: v1.0 invented actors and duplicated flows; v1.3 hid interpretations; a validator reject (dot-vs-slash path notation) was turned into a prompt contract example.
- End-to-end browser verification: V1 generation, V2 iteration (classifier + iterator), changelog diff, version switching, reset, mobile stacking, zero console errors.

## Honest limitations

- Browser-local storage only (no accounts, no database).
- In-memory job store — a server restart mid-job loses the job (the UI detects this and asks you to retry).
- MVP scope is V1 → V2 only: no rollback UI, no multi-round history, no contradiction detection yet.

## Roadmap

Multi-round versioning → rollback & full diff view → contradiction detection → saturation signals → Mermaid diagram export.

## Running locally

```bash
npm install
npm run dev      # http://localhost:3000
npm run check    # typecheck
npm run build    # production build
```

Server-side env vars are required for the AI gateway — see `.env.example`. **API keys live only in environment/secrets storage; they are never committed.**

## Repo hygiene

`.env` is gitignored and must never be uploaded (including via GitHub's web UI drag-and-drop, which ignores `.gitignore`).

## License

MIT — see [LICENSE](LICENSE). Free to use, learn from, and adapt.
