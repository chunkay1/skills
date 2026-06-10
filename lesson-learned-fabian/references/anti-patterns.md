# Anti-Patterns Reference

Common patterns to flag when the diff shows areas for improvement.
Present these gently — as "next time, consider..." not "you did it wrong."

---

## Silent Failures

**What it looks like:** A `catch` block that swallows an error without logging it,
or a promise that isn't awaited so errors disappear.

**Why it's a problem:** The cron job appears to succeed but data is missing or wrong.
You only find out when a client reports a missing registration.

**Cue in the diff:** `catch (e) {}` or `catch (e) { return; }` with no log.

**Suggest:** At minimum, `console.error(e)` and push to `results.failed`. Ideally,
include the registrant ID or session code so you know *which* record failed.

---

## Hardcoded Environment Values

**What it looks like:** Event IDs, API keys, instance URLs, or LIMIT values embedded
directly in logic rather than coming from config or environment variables.

**Why it's a problem:** When you move from sandbox to prod, or from one event to the
next, these values break silently or require a code change instead of a config change.

**Cue in the diff:** Literal strings like `"safety2026"`, `"sb_instance"`, `LIMIT 20`
appearing in logic files rather than config.

**Suggest:** Move to a `.env` file, a config object, or a constants file that's loaded
at startup.

---

## God Functions

**What it looks like:** A single function that queries Salesforce, transforms the data,
calls the Cvent API, logs the result, and updates MongoDB — all in one block.

**Why it's a problem:** Impossible to test individual steps, hard to read, and when one
part breaks the stack trace points to a massive function with too much context to untangle.

**Cue in the diff:** A function longer than ~50 lines, multiple levels of nesting,
or a function that contains `await` calls to 3+ different services.

**Suggest:** Name the sub-responsibilities and extract each into its own function.
The outer function becomes a clean pipeline that's easy to follow.

---

## Missing Await

**What it looks like:** An `async` function calls another async function but forgets `await`.

**Why it's a problem:** The call fires but you don't wait for the result. Data writes
may not complete. Errors are swallowed. The function returns before the work is done.

**Cue in the diff:** `someAsyncFunction()` without `await` inside an `async` function,
especially for database writes or API calls.

**Suggest:** Audit every function call inside `async` functions — if it returns a Promise,
it almost certainly needs `await`.

---

## Implicit Type Coercion Surprises

**What it looks like:** Comparisons using `==` instead of `===`, or concatenating a
number and string unintentionally.

**Why it's a problem:** JavaScript's loose equality can produce unexpected results.
`"0" == false` is `true`. These bugs are subtle and hard to trace.

**Cue in the diff:** `==` comparisons, especially when comparing API response values
(which often come back as strings) to booleans or numbers.

**Suggest:** Default to `===`. If you need to compare across types, convert explicitly first.

---

## Retry Without Backoff

**What it looks like:** A retry loop that fires immediately on failure, with no delay
between attempts.

**Why it's a problem:** If the API is rate-limited or temporarily down, hammering it
immediately makes the situation worse and may get your IP blocked.

**Cue in the diff:** A `while` or `for` retry loop with no `setTimeout` or `sleep` call.

**Suggest:** Add exponential backoff — wait 1s, then 2s, then 4s between retries.
The WQA discount code cron job has a good reference implementation.

---

## Polling Without a Timeout / Max Retries

**What it looks like:** A `setInterval` or recursive `setTimeout` that polls for a
DOM element or session storage value with no upper bound on how long it will try.

**Why it's a problem:** If the element never appears (Cvent page changes, script loads
in a different order), the polling loop runs forever, leaking memory and causing slowdowns.

**Cue in the diff:** A polling loop with no `maxAttempts` counter or no `clearInterval`
call when giving up.

**Suggest:** Always set a maximum number of attempts. Log a warning if polling times out
so you know the condition was never met.

---

## Overly Broad Catch

**What it looks like:** A single `try/catch` wrapped around a large block that could
fail for many different reasons, with no differentiation in how errors are handled.

**Why it's a problem:** A Cvent 400 (bad request) needs different handling than a 429
(rate limited) or a network timeout. Catching everything the same way means you can't
respond appropriately.

**Cue in the diff:** Large `try` blocks wrapping multiple API calls, with a single
`catch (e)` that handles all error types identically.

**Suggest:** Either narrow the `try` block to the specific risky operation, or check
`e.response?.status` inside the catch to branch based on error type.

---

## Config Drift Between Events

**What it looks like:** Adapter configs or cron job configs that were copied from a
previous event and have the old event's IDs, adapter IDs, or field mappings still in them.

**Why it's a problem:** The job runs without error but writes data to the wrong event
or maps fields incorrectly. This is especially tricky with DataHub adapter configs
where the adapter ID is deeply nested.

**Cue in the diff:** An adapter config file where the event slug or adapter ID doesn't
match the event name in the filename or directory.

**Suggest:** Add a comment at the top of adapter configs listing the event slug, adapter
ID, and account — makes auditing much faster.