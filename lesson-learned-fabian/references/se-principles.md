# SE Principles Reference

A catalog of software engineering principles grounded in the stack Fabian works with:
Node.js cron jobs, Cvent REST API integrations, DataHub adapters, MongoDB, Angular,
and JavaScript snippets on Cvent SPA pages.

Each principle includes: plain-English definition, why it matters, and a stack-specific example.

---

## Core Principles

### Single Responsibility (SRP)
**What it means:** A function, module, or class should do one job. If you can describe what
it does and find yourself using the word "and", it probably does too much.

**Why it matters:** When a function handles both the Salesforce SOQL query *and* the Cvent
API write *and* the error logging, a bug in one part forces you to re-read all three.
Separate concerns = easier to debug in isolation.

**Stack example:** `processNimbleRegistrant` is responsible for transforming a Nimble
contact into a Cvent-compatible shape. It should NOT also handle the HTTP call or the
MongoDB timestamp update — those belong in their own functions.

---

### DRY — Don't Repeat Yourself
**What it means:** If the same logic appears in more than one place, it should live in one
place and be called from both. Duplication means that when the logic needs to change,
you have to find and fix every copy.

**Why it matters:** The session storage polling retry logic was duplicated across
`vipSession.js` and `discount.js`. When the retry behavior needed tweaking, both files
had to be updated. A shared utility would have meant changing it once.

**Stack example:** If two cron jobs both need to normalize phone numbers to E.164 format,
that logic should be a shared `normalizePhone()` utility — not copy-pasted.

---

### Separation of Concerns
**What it means:** Different parts of a system should handle different responsibilities and
not bleed into each other. Configuration, business logic, and I/O should be in separate layers.

**Why it matters:** In DataHub adapter configs, mixing field transformation logic with
routing config makes it hard to change one without accidentally breaking the other.

**Stack example:** In a cron job, the SOQL query belongs in a data-fetch layer, the
field comparison (`hasContactChanges`) in a business logic layer, and the API call in
an I/O layer. Keeping them separate makes each testable on its own.

---

### Error Handling and Fail Gracefully
**What it means:** Anticipate things going wrong — API timeouts, malformed responses,
missing fields — and handle them explicitly rather than letting the whole process crash.

**Why it matters:** A Cvent API call that fails silently means data never gets written
and you won't know until someone notices a registration is missing. A Cvent 400 error
with no handling means the whole cron job might stop mid-run.

**Stack example:** The `results.failed` accumulator in `assp-nimble-data-transfer` is
a good pattern — instead of crashing on the first bad registrant, it collects failures
and reports them at the end via CSV + nodemailer.

---

### Idempotency
**What it means:** Running the same operation twice should produce the same result as
running it once. It should be safe to re-run without creating duplicates or corrupting data.

**Why it matters:** Cron jobs run on a schedule and may retry. If re-running a job
accidentally creates duplicate Cvent contacts or double-applies discounts, that's a
real data problem for the event.

**Stack example:** Before creating a Cvent contact, check if one already exists with
that email. If it does, update it rather than creating a duplicate.
The Cvent API's 409 Conflict response is often a signal that idempotency wasn't handled.

---

### Defensive Programming
**What it means:** Don't assume the data you receive is in the shape you expect.
Validate inputs, check for null/undefined before accessing nested fields, and fail
with a clear error message rather than a cryptic crash.

**Why it matters:** The Nimble/Salesforce API returns inconsistent shapes between
sandbox and prod. Accessing `contact.NU__EventBadge__c` without checking if it exists
first will throw in prod.

**Stack example:** When traversing `CustomResultMaps` in a member lookup plugin,
check that each level of nesting exists before accessing the next. Optional chaining
(`?.`) and nullish coalescing (`??`) are your friends here.

---

### Configuration vs. Logic
**What it means:** Things that change between environments (API keys, event IDs, instance
URLs, adapter IDs) belong in config files or environment variables — not hardcoded in logic.

**Why it matters:** Hardcoded values like a specific `sb_instance` URL mean the code
breaks when you move from sandbox to prod, or from one event to the next.

**Stack example:** `instance_url` should come from an environment variable or a config
file, not be hardcoded as `sb_instance`. The `LIMIT 20` in a SOQL query that was
left in before going to prod is another example of config leaking into logic.

---

### Retry Logic and Backoff
**What it means:** When an external API call fails (network timeout, rate limit, transient
error), don't give up immediately. Try again, but wait a bit longer between each attempt.
This is called exponential backoff.

**Why it matters:** Cvent's REST API and Salesforce both have rate limits. A cron job
that hammers a failing endpoint will get blocked. Backing off gives the service time
to recover and avoids your job being throttled.

**Stack example:** The WQA discount code creator used exponential backoff + 409 conflict
handling. Same pattern is useful anywhere you're writing to Cvent or Salesforce in bulk.

---

### Observability — Know What Your Code Is Doing
**What it means:** Build in logging, metrics, and reporting so you can tell what happened
after a run, especially when something goes wrong. This includes timestamps, run counts,
failure summaries, and meaningful error messages.

**Why it matters:** A cron job that runs silently and gives no output is nearly impossible
to debug when something goes wrong in production. You need to know what ran, what failed,
and why.

**Stack example:** MongoDB timestamp tracking in `assp-nimble-data-transfer` (recording
when the last run happened) + nodemailer CSV reports on failures is a solid observability
pattern. Pair it with descriptive `console.log` statements at each key step.

---

### Scope Containment (YAGNI — You Aren't Gonna Need It)
**What it means:** Don't build features or abstractions you don't need yet. Build what's
required now. Add complexity when it's actually needed, not in anticipation of it.

**Why it matters:** Over-engineering an adapter config or a cron job with flexibility
for hypothetical future cases adds code that has to be maintained and can introduce bugs.

**Stack example:** If an exhibitor dual-registration handler only ever needs to handle
two registrations, don't build a loop for N registrations on the first pass. Ship the
simple version, then expand if the need arises.

---

### Naming Things Clearly
**What it means:** Variables, functions, and files should be named so that another
developer (or you in three months) can understand what they do without reading the
implementation.

**Why it matters:** `hasContactChanges` is clear. `check()` is not. `normalizePhone`
tells you exactly what it returns. `process()` tells you nothing.

**Stack example:** In a Cvent snippet file, `applySessionStorageDiscount()` is better
than `runLogic()`. In a cron job, `buildSoqlDeltaQuery(lastRun)` communicates intent
immediately.

---

## Anti-Patterns Reference

See `references/anti-patterns.md` for common mistakes to watch for when the diff
shows areas for improvement.