# Plan: Prompt Compression + Projects

Status: built 2026-12-08, uncommitted. Compact prompt NOT yet evaluated against the LLM (run the eval before deploying).
Order: Phase 1 (prompt compression) → Phase 2 (projects).

Context: single user. The Groq free tier (`llama-3.3-70b-versatile`) is the bottleneck.
The active prompt in `finance-ai-backend/src/lib/ai/prompt.ts` is about 23 KB (about 6k tokens) per message.

---

## Phase 1 — Compress the AI prompt

Goal: about 1.5–2k tokens per call with no loss in accuracy on real messages.

### Steps
1. **Delete the commented-out old prompt** in `prompt.ts`. It's dead code (rollback is in git).
2. **Rely on the code instead of the prompt.** Remove the prompt rules that `ai/output.ts` (`parseModelOutput`) already enforces:
   - unknown category → `other`
   - missing currency → INR
   - numbers → strings, commas stripped
   - missing title → "Receipt"
   - Keep the INR rule **once** (non-INR → irrelevant still needs the model).
3. **Cut the examples from ~45 to 6–8**, one per distinct behaviour:
   - receipt with Total/Subtotal ignored, tax kept, quantity line, discount
   - casual one-liner ("uber to office 286")
   - bank/UPI SMS (debited amount only)
   - who paid whom ("Paid Rahul 500" vs "Rahul paid me 500")
   - income with a relative/month-only date
   - irrelevant: non-INR, future/expected, loan/self-transfer
4. **Shorten the category lists** to `name: 3–4 keywords` lines.
5. **Turn on Groq JSON mode** (`response_format: { type: "json_object" }` in `ai/Model.ts`).
   Replace the "STRICT OUTPUT FORMAT" section with just the three output shapes.
6. **Pre-filter in code** (in `broker.consumer.AiAnalyzer.ts`, before `chain.invoke`):
   no digits and no amount words (`k`, `lakh`, `L`, `cr`, `crore`) → mark irrelevant and skip the LLM call.
7. Keep the old prompt reachable through git for a quick rollback.

### Testing (keep API usage low)
- Build a fixture file of about 25 real past messages from MongoDB (`user_data` + income), with expected outputs.
  Cover every example category above, plus a few messy real receipts.
- Run **only the new prompt** against the fixtures. The stored DB results are the baseline, so the old prompt doesn't need re-running.
- 25 calls × ~2k tokens ≈ 50k tokens. That fits in one day's free quota; spread it over two days if needed.
- Compare in code: the type, item count and totals must match. Category differences get reviewed by hand.
- Unit-test the pre-filter with no API calls.

### Done when
- Prompt ≤ ~2k tokens (measure the character count / 4 as a rough estimate)
- Fixture pass rate is as good as current behaviour
- Deployed through Dokploy

---

## Phase 2 — Projects (e.g. Construction, Goa Trip)

### Decisions (fixed)
- An expense belongs to **at most one** project.
- Projects have **no date ranges**. Membership comes only from tagging.
- **Budget is optional** and set by the user from the UI.
- **No sharing** (single user).
- Assignment is **per receipt**, not per item.
- Expenses keep their normal categories and still appear in the normal views, with a project badge.
- **AI stays unaware of projects** (zero extra tokens).

### Data (MongoDB)
- New `projects` collection: `chat_id`, `name`, `slug` (for `#tag` matching), `budget?`, `archived`, timestamps.
- `user_data`: add an optional `project_id` (indexed). No migration needed.
- User: add an optional `active_project_id` for active mode.

### Ingestion (finance-ai-backend)
- Before the LLM call: a regex finds `#tag`, matches it to a non-archived project slug, and removes the tag from the text.
- If there's no tag and `active_project_id` is set, use the active project.
- An unknown `#tag` sends a bot reply ("no project 'xyz' — create it?"). Don't create projects silently.
- Bot commands (handled in code, no LLM): `start project <name>`, `stop project`, `projects` (list).
- Save `project_id` on the `user_data` document.

### API (finance-ai-api)
- Projects: create / rename / set or clear budget / archive / list.
- Expense: assign or unassign a project (for re-tagging missed expenses).
- Project summary: total, category breakdown, spent vs budget (same aggregation style as `analytics/router.py`).
- Existing expense list endpoints return `project_id` / project name.

### Frontend (Next.js now; mobile app later as a thin client on the same API)
- Project badge on expenses in the normal dashboard.
- Projects page: list with totals and budget bars.
- Project detail: total, category split, expense list, optional budget editor.
- Project picker on each expense for re-tagging.

### Open questions
- Archive behaviour: should archived projects disappear from tag matching and lists but stay viewable? (proposed: yes)
- Should active mode turn itself off automatically, or stay on until `stop project`?
