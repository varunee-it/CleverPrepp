# Software Testing Specification: CleverPrep

**Project:** CleverPrep — AI-Powered Personalized Learning & Exam Preparation Platform  
**Academic Program:** M.Sc. (IT), Dhirubhai Ambani University  
**Project Guide:** Prof. Ankush Chander  
**Test Framework:** Node.js Native Test Runner (`node:test`) & Assertions (`node:assert/strict`)

---

## 1. Business Rule Testing Coverage

**Testing Coverage Summary:** Of the **5 business rules**, **4 rules (Rules 1–4)** directly execute production service/controller code using in-memory Mongoose model stubs, and **1 rule (Rule 5)** is **partially tested** because it only exercises an isolated local helper rather than the production Express controller. None of the 5 rules are tested against a live MongoDB database or full HTTP stack.

| Business Rule                                                   | Test `file:line`                                                                                 | Coverage Status & What Prevents Complete Testing                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Daily streak requires at least 50 XP**                     | [backend/tests/dailyStreak.test.js:14-155](backend/tests/dailyStreak.test.js#L14-L155)           | **Unit-tested against production service** (`recordStudyActivity`, `getLocalDateString`; 6 subtests: $<50$ XP, $=50$ XP, $>50$ XP same-day guard, consecutive day, missed day reset, timezone boundaries). _Limitation:_ Uses in-memory stubs (`User.findById`, `StudySession.*`) rather than live MongoDB, and does not cover lazy streak decay in `authController.getProfile` ([authController.js:578-589](backend/controllers/authController.js#L578-L589)).                                                                                                                                         |
| **2. Focus sessions award a maximum of 500 XP per day**         | [backend/tests/focusCap.test.js:14-122](backend/tests/focusCap.test.js#L14-L122)                 | **Unit-tested against production service** (`recordStudyActivity`; 5 subtests: standard `2 XP/min` rate, clamping near 500 XP, 0 XP post-cap, next-day reset, `isEligibleForXP: false`). _Limitation:_ Uses in-memory stubs and passes `isEligibleForXP: false` directly rather than exercising `focusController.completeFocusSession` ([focusController.js:199-282](backend/controllers/focusController.js#L199-L282)) to test pause subtraction and the 15-minute minimum rule.                                                                                                                       |
| **3. Duplicate study activities cannot award XP twice**         | [backend/tests/idempotency.test.js:13-149](backend/tests/idempotency.test.js#L13-L149)           | **Unit-tested against production service & schema** (`recordStudyActivity` + `StudySession.schema`; 4 subtests: first submit awards 20 XP, duplicate `idempotencyKey` awards 0 XP, distinct keys, `unique: true` & `sparse: true` schema path check). _Limitation:_ In-memory `StudySession.findOne` stubs cannot test real MongoDB `E11000` duplicate-key enforcement under concurrent requests.                                                                                                                                                                                                       |
| **4. Completed quizzes cannot be resubmitted without a retake** | [backend/tests/quizResubmission.test.js:14-192](backend/tests/quizResubmission.test.js#L14-L192) | **Unit-tested against production controllers** (`submitQuiz`, `resetQuiz`; 5 subtests: incomplete submit `200`, resubmission blocked `400`, retake reset `200`, post-reset submit `200`, missing quiz `404`). _Limitation:_ Invokes controller functions directly with mock `req`/`res` objects and stubbed models; bypasses Express routing, `protect` JWT middleware, and live MongoDB persistence.                                                                                                                                                                                                   |
| **5. Email/password login requires verified email**             | [backend/tests/authVerification.test.js:29-103](backend/tests/authVerification.test.js#L29-L103) | **Partially tested (isolated helper only)** (6 test cases: unverified `false/false` rejected `400`, missing fields rejected `400`, verified allowed `200`, legacy `emailVerified`/`isEmailVerified` flags allowed `200`, Google OAuth flag allowed `200`). _Limitation:_ Tests a copied local function `evaluateEmailVerification` ([lines 9-27](backend/tests/authVerification.test.js#L9-L27)) instead of `authController.login` ([authController.js:166-259](backend/controllers/authController.js#L166-L259)); `PendingUser` lookup, `bcrypt` password verification, and JWT issuance are untested. |

---

## 2. Test Execution Command & Summary

### Command

```bash
npm test --prefix backend
```

_(Configured in [backend/package.json:8](backend/package.json#L8) as `node --test tests/_.test.js`.)\*

### Verified Results

```text
✔ 5 test files executed
✔ 26 individual test cases passed (6 + 6 + 5 + 4 + 5)
✔ 30 total test nodes passed in node:test (26 leaf test cases + 4 parent suite nodes)
✔ 0 failed, 0 skipped, 0 cancelled, 0 todo
✔ Observed duration: 1861.56 ms (~1.86 s; deterministic in-memory execution with stubbed models)
```

> **Note on Runner Count:** Node's native test runner (`node:test`) reports `tests 30` because `dailyStreak.test.js`, `focusCap.test.js`, `idempotency.test.js`, and `quizResubmission.test.js` each wrap their subtests in a parent `test()` block (`4` parent suite nodes + `26` individual test cases = `30`). `authVerification.test.js` defines `6` top-level `test()` cases with no parent wrapper.

---

## 3. Analysis of One Weak Test

- **Identified Weak Test:** [backend/tests/authVerification.test.js:9-103](backend/tests/authVerification.test.js#L9-L103) (`evaluateEmailVerification`).
- **Why It Is Weak:**
  1. **Isolated Helper Instead of Production Code:** Unlike Rules 1 through 4—which import and execute `recordStudyActivity`, `submitQuiz`, and `resetQuiz`—`authVerification.test.js` copies the `Boolean(user.isEmailVerified || user.emailVerified)` conditional into a local helper function (`evaluateEmailVerification` at [lines 9-27](backend/tests/authVerification.test.js#L9-L27)) instead of calling the actual `login(req, res, next)` controller in [backend/controllers/authController.js:166-259](backend/controllers/authController.js#L166-L259). If `authController.login` changes or breaks, this test still passes.
  2. **Missing Login Pipeline Coverage:** Because the Express controller and route middleware are never executed, the test omits Mongoose database lookups (`User.findOne({ email }).select("+password")` and `PendingUser.findOne`), `bcryptjs` password comparison (`user.comparePassword` / `bcrypt.compare`), `express-validator` / `authLimiter` middleware, and JWT generation (`generateToken`).
- **Improvement Path:** Refactor into an HTTP integration test using **`supertest`** paired with **`mongodb-memory-server`** so tests exercise the full `POST /api/auth/login` Express route, real password hashing/comparison, and JWT issuance.

---

## 4. Untested Scenarios & Architectural Boundaries

1. **Live MongoDB Integration & Transaction Rollbacks:** All automated backend tests use in-memory Mongoose method stubs. Real MongoDB queries, aggregation pipelines (`Document.aggregate` in `documentController.js`, `StudySession.aggregate` in `studyProgressService.js`), `PendingUser` TTL expiration, GridFS PDF streaming, and multi-document transaction rollbacks are not covered by the automated suite.
2. **Concurrent Duplicate Idempotency Requests:** `node:test` executes tests sequentially in a single-threaded process. Simultaneous HTTP requests carrying the same `idempotencyKey` arriving in the same millisecond—before MongoDB persists the unique index entry—remain untested.
3. **External Gemini & Edge-TTS Network Failures / Rate Limits:** Live socket drops, timeouts, malformed JSON responses, and HTTP `429` rate limits from `@google/genai` (`geminiService.js`), `node-edge-tts` / ElevenLabs (`ttsService.js`), and `fluent-ffmpeg` audio merging are not simulated in automated tests.
4. **Frontend Browser-Based End-to-End (E2E) & Component Testing:** The `frontend/` workspace ([frontend/package.json](frontend/package.json)) has no automated unit, component, or browser-based E2E tests (e.g., Playwright or Cypress) covering React Router guards, `StudySessionManager` timer persistence, `RetryQueue` offline replay, or Axios JWT-expiration redirects.
