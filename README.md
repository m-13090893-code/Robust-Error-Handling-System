# Activity 09 — Error Handling and Retry Logic

> **🛠️ Stack for this lesson** — Vanilla JS / browser fetch / public APIs.
> 📥 Template: [/learn/w35/template/activity-09-error-handling](/learn/w35/template/activity-09-error-handling)

A failure-injection sandbox. Six error scenarios are simulated (timeout, 500, 429, 401, 404, 400) with a stats panel and event log. The error simulator, backoff calculator, and circuit-breaker increment/reset helpers are wired up. You'll write the retry loop, error classifier, circuit-breaker check, and fallback strategy.

**Time:** ~75 minutes · **Concept:** Concept 09 — Production resilience patterns

---

## What You'll Build

Five TODOs inside the `ErrorHandler` class:

| # | TODO | Where |
|---|------|-------|
| 1 | Retry loop with exponential backoff | `makeRequestWithRetry` |
| 2 | Error classifier — retryable vs non-retryable | `isRetryableError` |
| 3 | Circuit breaker initial state | constructor |
| 4 | Circuit breaker open/half-open check | `isCircuitBreakerOpen` |
| 5 | Fallback recovery strategy | `demonstrateFallback` |

`incrementCircuitBreakerFailures`, `resetCircuitBreaker`, and `calculateBackoffDelay` are already implemented — your retry loop will call them.

## Run It

```bash
python3 -m http.server 8002
```

Open `http://localhost:8002` and click each scenario button.

## Verify

Your activity is done when:

- [ ] **Test Server Error** retries 3 times, with delays 1s → 2s → 4s (exponential), and the stats panel's `totalRetries` increases.
- [ ] **Test Unauthorized** fails immediately with zero retries — auth errors are non-retryable.
- [ ] **Test Rate Limiting** retries and eventually succeeds (the simulator passes after attempt 2).
- [ ] **Test Not Found** and **Test Bad Request** fail immediately without retries.
- [ ] After the circuit breaker opens (3 consecutive failures), the next request is blocked instantly with a "circuit open" log entry.
- [ ] Wait 30 seconds — the circuit closes and the next request goes through.
- [ ] **Demonstrate Fallback** returns a fallback data object (`{source: 'fallback', fallback: true, ...}`) when the primary fails.

## Stretch

Pick one and write a short note in your reflection about what you tried:
- Add jitter to the backoff (random 0–500ms added to each delay) and discuss why it matters in real production.
- Add a "half-open" probe: after the timeout, allow exactly one request through; if it succeeds, close the circuit; if it fails, reopen.
- Replace the simulator with a real flaky API (e.g. `https://httpstat.us/500` for forced failures) and verify your retry loop handles it.

## 🪞 Reflect on Your Work

Answer in 2-3 sentences each, in this README under your TODO commits. Your tutor reads these as part of grading.

1. **What did you learn that you didn't know before?** Pick the most surprising thing — a status code that's debatably retryable, the way `setTimeout` interacts with awaiting, the trade-off between aggressive retries and rate limiting.
2. **How did you collaborate with AI?** If you used Claude / ChatGPT / Cursor / Copilot, what part of the work did *you* contribute — the prompt, the verification, the design decision, the bug-fix? If you didn't use AI, what was the hardest thing to figure out alone?
3. **How do you know your code works?** Describe one specific thing you did to confirm — watching the timing log, manually triggering 3 failures to open the circuit, comparing exponential vs linear vs fixed backoff outputs.

> AI is a great collaborator. Owning your thinking, verifying the output, and explaining your design choices is what *learning* looks like in this course.

## Submit

When the Verify checklist is green, head to **[/learn/w35/certification](/learn/w35/certification)** and submit your activity link with screenshots showing each scenario behaving correctly.

<!-- claude-template-fix: readme-v3 -->
