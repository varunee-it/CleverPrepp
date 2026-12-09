# Software Design & Architecture: CleverPrep

**Project:** CleverPrep — AI-Powered Personalized Learning & Exam Preparation Platform  
**Academic Program:** M.Sc. (IT), Dhirubhai Ambani University  
**Project Guide:** Prof. Ankush Chander

---

## 1. System Architecture

CleverPrep follows a decoupled client-server architecture separating presentation, API routing, domain business logic, data persistence, and third-party AI/TTS providers.

```mermaid
flowchart TD
    subgraph Presentation ["Presentation Layer"]
        ClientApp["React 19 SPA (Vite + TailwindCSS v4)"]
    end

    subgraph ServerLayer ["Application & Domain Layer (Express 5)"]
        APIRouter["API Router (/api/*) + Auth Middleware"]
        Controllers["Domain Controllers (Document, Quiz, Flashcard Set, Focus Session, Podcast)"]
        StudyService["StudyProgressService (Experience Points, Daily Streak, Daily Caps)"]
        APIRouter --> Controllers --> StudyService
    end

    subgraph DataLayer ["Persistence Layer (MongoDB)"]
        MongoDB[("Mongoose Schema Models")]
        GridFS[("MongoDB GridFS (Document PDF Chunks)")]
        Controllers <--> GridFS
        Controllers & StudyService <--> MongoDB
    end

    subgraph ExternalVendors ["External AI & Speech Boundary"]
        GeminiAdapter["geminiService.js (@google/genai)"]
        TTSAdapter["ttsService.js (Edge-TTS / ElevenLabs)"]
        Controllers --> GeminiAdapter & TTSAdapter
    end

    ClientApp -->|REST Calls / JWT| APIRouter
```

---

## 2. Five Product Rules Enforced in Code

### Rule 1: Daily Streak Experience Points (XP) Threshold ($\ge 50$ XP)

- **Explanation:** To earn or increment a consecutive **Daily Streak**, a **User Profile** must accumulate at least **50 Experience Points (XP)** in its local calendar day.
- **Why It Exists:** Ensures each **User Profile** engages in meaningful study effort (such as reviewing 50 **Cards** or completing a 25-minute **Focus Session**) rather than superficial daily sign-ins.
- **Implementation:** [backend/services/studyProgressService.js:111-118](backend/services/studyProgressService.js#L111-L118) and [backend/config/gamification.js:2](backend/config/gamification.js#L2).

  ```javascript
  const todaySessions = await StudySession.find({ userId, localDate });
  const todayTotalPoints = todaySessions.reduce(
    (acc, curr) => acc + curr.pointsEarned,
    0,
  );

  if (todayTotalPoints >= STUDY_CONFIG.DAILY_STREAK_THRESHOLD) {
    /* advance Daily Streak */
  }
  ```

- **Violation Behavior:** If a **User Profile** earns $< 50$ **Experience Points (XP)** in a local calendar day, the **Daily Streak** is not incremented. Missing a calendar day resets `currentStreak` to `1` upon the next qualifying day (or `0` via streak decay on profile retrieval).

### Rule 2: Focus Session Daily Experience Points (XP) Cap (500 XP Anti-Farming)

- **Explanation:** A **User Profile** can earn at most **500 Experience Points (XP) per local calendar day** from **Focus Sessions** (`2 XP/min`, capped at 250 minutes).
- **Why It Exists:** Prevents artificial **Experience Points (XP)** and **Gamification Level** farming from unattended **Focus Session** timers left running in background browser tabs.
- **Implementation:** [backend/services/studyProgressService.js:73-80](backend/services/studyProgressService.js#L73-L80) and [backend/config/gamification.js:3](backend/config/gamification.js#L3).
  ```javascript
  if (todayFocusPoints + pointsEarned > STUDY_CONFIG.MAX_FOCUS_XP_PER_DAY) {
    pointsEarned = Math.max(
      0,
      STUDY_CONFIG.MAX_FOCUS_XP_PER_DAY - todayFocusPoints,
    );
    console.log(
      `[StudyProgress] Focus XP capped for user ${userId}. Earned: ${pointsEarned}`,
    );
  }
  ```
- **Violation Behavior:** The **Focus Session** duration is still recorded in the **Study Session** for analytics, but awarded **Experience Points (XP)** are clamped to the remaining daily allowance or `0` once the 500 XP cap is reached.

### Rule 3: Study Session Idempotency & Duplicate Prevention

- **Explanation:** Repeated recordings of the same **Study Session** (same `userId` and `idempotencyKey`) must not award **Experience Points (XP)** or advance the **Daily Streak** multiple times.
- **Why It Exists:** Prevents duplicate **Experience Points (XP)** awards caused by flaky network retries or client offline-queue re-transmissions.
- **Implementation:** [backend/services/studyProgressService.js:52-65](backend/services/studyProgressService.js#L52-L65) and [backend/models/StudySession.js:48-52](backend/models/StudySession.js#L48-L52) (`sparse: true, unique: true`).
  ```javascript
  if (idempotencyKey) {
    const existingSession = await StudySession.findOne({
      userId,
      idempotencyKey,
    });
    if (existingSession) {
      return {
        session: existingSession,
        xpEarned: 0,
        totalXP: user.studyStats?.totalPoints || 0,
        currentStreak: user.studyStats?.currentStreak || 0,
        todayXP: 0,
      };
    }
  }
  ```
- **Violation Behavior:** Returns the existing **Study Session** with `xpEarned: 0` and HTTP 200 without increasing the **User Profile** total **Experience Points (XP)**.

### Rule 4: Quiz Completion Lock & Retake Reset

- **Explanation:** Once a **Quiz** is completed and graded (`completedAt` is recorded), new **User Answers** cannot be graded against it again unless an explicit retake reset is performed.
- **Why It Exists:** Prevents **User Answer** tampering where a **User Profile** inspects the correct answers in **Quiz** results and re-grades the same **Quiz** for a 100% **Score**.
- **Implementation:** [backend/controllers/quizController.js:90-97](backend/controllers/quizController.js#L90-L97) and reset endpoint at [backend/controllers/quizController.js:280-307](backend/controllers/quizController.js#L280-L307).
  ```javascript
  if (quiz.completedAt) {
    return res.status(400).json({
      success: false,
      error: "Quiz already completed",
      statusCode: 400,
    });
  }
  ```
- **Violation Behavior:** Rejects the request with HTTP 400 (`"Quiz already completed"`). The **User Profile** must call `POST /api/quizzes/:id/retake` to clear `userAnswers`, reset `score` to `0`, and set `completedAt: null`.

### Rule 5: Mandatory Email Verification for Credential Sign-In

- **Explanation:** Email-and-password **User Profiles** must complete **Pending User** OTP email verification before receiving an authenticated JWT.
- **Why It Exists:** Prevents unverified **User Profiles** from consuming external AI and speech synthesis resources.
- **Implementation:** [backend/controllers/authController.js:222-231](backend/controllers/authController.js#L222-L231).
  ```javascript
  const isVerified = Boolean(user.isEmailVerified || user.emailVerified);
  if (!isVerified) {
    return res.status(400).json({
      success: false,
      error: "Please verify your email before signing in.",
      statusCode: 400,
      notVerified: true,
      email: user.email,
    });
  }
  ```
- **Violation Behavior:** Returns HTTP 400 (`notVerified: true`), and the client redirects the unverified **User Profile** to `/verify-email`.

---

## 3. Three Real Design Decisions

### Decision 1: MongoDB GridFS for Document Persistence

- **Issue Solved:** Uploaded **Document** PDFs cannot safely rely on local container disks (ephemeral container storage is wiped on restart), and raw binary PDFs can exceed MongoDB's 16 MB BSON limit.
- **Named Principle:** **Separation of Concerns & Infrastructure Decoupling.**
- **Before (Local Disk Storage):** Legacy **Document** persistence wrote PDF binaries to local disk (`uploads/documents/`) via `document.filePath`, still visible in the legacy delete/stream fallbacks at [backend/controllers/documentController.js:250-256](backend/controllers/documentController.js#L250-L256) and [backend/controllers/documentController.js:310-335](backend/controllers/documentController.js#L310-L335), alongside static `/uploads` mounting in [backend/server.js:67](backend/server.js#L67).
- **After (GridFS Persistence):** Uploaded **Document** buffers are streamed into MongoDB GridFS (`documents.files` and `documents.chunks`) via [backend/utils/gridfs.js:25-51](backend/utils/gridfs.js#L25-L51), invoked during upload at [backend/controllers/documentController.js:43-55](backend/controllers/documentController.js#L43-L55) and streamed back from GridFS at [backend/controllers/documentController.js:353-367](backend/controllers/documentController.js#L353-L367).
- **Why New Approach Is Better:** Splits **Document** binaries into 255 KB chunks inside MongoDB, providing self-contained, container-portable persistence without adding an external object-storage vendor such as AWS S3.

### Decision 2: Timezone-Aware Daily Streak & Experience Points (XP) Evaluation

- **Issue Solved:** Evaluating **Daily Streak** cutoffs at UTC midnight causes mid-day streak breaks for a **User Profile** in non-UTC timezones (e.g., 5:30 AM in India, UTC+5:30).
- **Named Principle:** **Single Responsibility Principle (SRP).**
- **Before (Root UTC Streak Fields):** Earlier streak logic stored root-level `lastStudyDate`, `currentStreak`, `longestStreak`, and `totalStudyDays` directly on `User` documents, evidenced by the migration script [backend/scripts/migrateStreaks.js:33-74](backend/scripts/migrateStreaks.js#L33-L74) and legacy helper [backend/controllers/authController.js:1136-1152](backend/controllers/authController.js#L1136-L1152).
- **After (Timezone-Injected `localDate` & `studyStats`):** The client attaches `X-Timezone` via [frontend/src/utils/axiosInstance.js:37](frontend/src/utils/axiosInstance.js#L37), auth middleware synchronizes `user.timezone` at [backend/middleware/auth.js:25-33](backend/middleware/auth.js#L25-L33), and `getLocalDateString()` at [backend/services/studyProgressService.js:9-16](backend/services/studyProgressService.js#L9-L16) computes `localDate` (`YYYY-MM-DD`) via `Intl.DateTimeFormat('en-CA', { timeZone })` for **Study Session** and `user.studyStats` updates.
- **Why New Approach Is Better:** Calendar-day boundaries for **Daily Streak** and daily **Focus Session** caps match the physical location of the **User Profile** rather than server UTC midnight.

### Decision 3: Centralized Study Progress Service (Single Source of Truth)

- **Issue Solved:** Multiple features award **Experience Points (XP)** (**Document** uploads, **Flashcard Set** reviews, **Quiz** completions, and **Focus Sessions**). Keeping streak or XP updates inside individual controllers causes duplicated rules and inconsistent **Daily Streak** calculations.
- **Named Principle:** **Single Responsibility Principle (SRP) & Don't Repeat Yourself (DRY).**
- **Before (Auth-Controller Streak Endpoint & Inline User Mutations):** Streak recording and user-level streak migrations originally lived in `authController.js`, evidenced by the deprecated `recordStudyActivity` endpoint stub in [backend/controllers/authController.js:1154-1165](backend/controllers/authController.js#L1154-L1165) (`// Deprecated: Streak is now calculated via backend studyProgressService.js based on point thresholds`) and the cleanup script [backend/refactor.cjs:5-34](backend/refactor.cjs#L5-L34) that stripped inline `migrateUserStreaks()` calls and legacy root-level streak fields from `authController.js`.
- **After (Centralized `studyProgressService` & `STUDY_CONFIG`):** All **Experience Points (XP)** weights, **Gamification Level** math, **Daily Streak** evaluation, daily **Focus Session** XP caps, and **Study Session** idempotency checks are consolidated in [backend/services/studyProgressService.js:46-163](backend/services/studyProgressService.js#L46-L163) and [backend/config/gamification.js:1-28](backend/config/gamification.js#L1-L28), and invoked uniformly from:
  - [backend/controllers/documentController.js:63-70](backend/controllers/documentController.js#L63-L70) (`upload_document`)
  - [backend/controllers/quizController.js:161-168](backend/controllers/quizController.js#L161-L168) (`quiz_completed`)
  - [backend/controllers/flashcardController.js:201-208](backend/controllers/flashcardController.js#L201-L208) (`flashcard_review`)
  - [backend/controllers/focusController.js:256-266](backend/controllers/focusController.js#L256-L266) (`focus_session`)
- **Why New Approach Is Better:** Consolidates **Experience Points (XP)** formulas, **Daily Streak** transitions, daily caps, and idempotency into one auditable domain service instead of spreading streak logic across authentication and feature controllers.

---

## 4. Architectural Boundary

```
[Domain Controllers & Services]
  (documentController, quizController, podcastController, studyProgressService)
             │
             │  Clean Domain Objects & Validated JSON
             ▼
┌────────────────────────────────────────────────────────┐
│             ARCHITECTURAL BOUNDARY ADAPTERS            │
│  backend/utils/geminiService.js                        │
│  backend/utils/ttsService.js                           │
└────────────────────────────────────────────────────────┘
             │
             │  Vendor SDK Calls (@google/genai, node-edge-tts, FFmpeg)
             ▼
[External AI Providers & Binaries]
```

- **Protected Dependency:** Core domain controllers never import `@google/genai` or speech synthesis SDKs directly. All instruction templates, JSON parsing, **Question** validation, and **Podcast** audio stitching are isolated inside [backend/utils/geminiService.js](backend/utils/geminiService.js) and [backend/utils/ttsService.js](backend/utils/ttsService.js). Vendor API changes do not leak into domain controllers.
- **Documented Boundary Exception:** [backend/controllers/podcastController.js:251-268](backend/controllers/podcastController.js#L251-L268) directly invokes `fs.existsSync` and `fs.createReadStream` to stream **Podcast** **Chapter** audio from `uploads/podcasts/` rather than delegating audio storage and streaming behind a dedicated storage adapter.

---

## 5. AI Development Tools

1. **Google Gemini (`gemini-3.1-flash-lite` via `@google/genai`):** Runtime AI engine in [backend/utils/geminiService.js](backend/utils/geminiService.js) for generating **Flashcard Sets**, 4-option **Quizzes**, **Summaries**, **Chat Conversation** replies, **Memory Summaries**, and **Podcast** scripts.
2. **ChatGPT (OpenAI) & Antigravity IDE (Google DeepMind):** Development-time AI assistants used for initial boilerplate generation, React component scaffolding, and documentation drafting.
3. **Engineering Governance:** All AI-assisted code was manually reviewed, refactored, and verified against project architecture. No AI code was accepted without human review.

---

## 6. Rejected AI Suggestion: AI Plagiarism Detection Feature

- **AI Suggestion:** Add an AI-powered plagiarism detection feature allowing **User Profiles** to upload assignments and check for copied external text.
- **Reason for Rejection:** CleverPrep's domain purpose is personalized active self-study, revision, and conceptual mastery—not assignment policing or grading external work. Plagiarism checking would require external web-crawling indexes and heavy server processing outside project scope.
- **Our Decision:** Prioritized core generative study aids: 4-option **Quizzes**, active-recall **Flashcard Sets**, grounded **Chat Conversations**, and dual-speaker **Podcasts**.
- **Design Principle Applied:** **Scope Management and Separation of Concerns (SoC).**
- **Architectural Outcome:** Preserves high architectural cohesion, keeping the backend focused on self-paced study workflows.

---

## Implemented Design Patterns

To avoid confusing general coding practices with formal patterns, CleverPrep separates **Design Principles** (SRP, DRY, and Separation of Concerns, covered in Sections 3 and 6) from verified **GoF Design Patterns** and **Architectural Patterns / Techniques** implemented in the codebase.

### 1. Verified GoF Design Patterns

#### Adapter Pattern

- **Implementation Location:** [backend/utils/geminiService.js](backend/utils/geminiService.js) and [backend/utils/ttsService.js](backend/utils/ttsService.js)
- **How It Works in CleverPrep:**
  - `geminiService.js` adapts the `@google/genai` SDK (`GoogleGenAI` at [lines 11-13](backend/utils/geminiService.js#L11-L13), whose `ai.models.generateContent()` returns raw text/markdown strings) into CleverPrep's domain-oriented interfaces: `generateFlashcards` ([lines 16-138](backend/utils/geminiService.js#L16-L138)) parses and normalizes output into `{ insights, cards }`; `generateQuiz` ([lines 193-346](backend/utils/geminiService.js#L193-L346)) translates `Q:/01-04:/C:/E:/D:` blocks into validated, deduplicated **Question** objects; and `generatePodcastScript` ([lines 472-654](backend/utils/geminiService.js#L472-L654)) strips markdown fences and maps JSON into **Podcast** **Chapters** and **Segments**. _(Simpler helpers in the same module—`generateSummary` at [lines 351-372](backend/utils/geminiService.js#L351-L372), `chatWithContext` at [lines 377-412](backend/utils/geminiService.js#L377-L412), `summarizeMemory` at [lines 416-442](backend/utils/geminiService.js#L416-L442), and `explainConcept` at [lines 446-468](backend/utils/geminiService.js#L446-L468)—wrap prompt construction and `.text` extraction.)_
  - `ttsService.js` adapts CleverPrep's **Chapter** `segments[]` and logical voice/accent settings (`'Indian'`, `'UK'`, `'Hinglish'`) to multiple incompatible external interfaces—`node-edge-tts` (`EdgeTTS` at [lines 109-122](backend/utils/ttsService.js#L109-L122)), ElevenLabs REST `fetch` ([lines 50-91](backend/utils/ttsService.js#L50-L91)), and `fluent-ffmpeg` filter graphs ([lines 259-288](backend/utils/ttsService.js#L259-L288))—behind `generateChapterAudio` ([lines 125-150](backend/utils/ttsService.js#L125-L150)) and `generateMultiVoiceChapterAudio` ([lines 152-332](backend/utils/ttsService.js#L152-L332)).
- **Why It Is Useful:** Domain controllers (`aiController.js`, `podcastController.js`) work with normalized **Flashcard Sets**, **Questions**, **Podcast** scripts, and MP3 file paths without importing vendor SDKs or parsing raw provider payloads.

#### Observer Pattern (In-Process)

- **Implementation Location:** [frontend/src/manager/StudySessionManager.js](frontend/src/manager/StudySessionManager.js) and [frontend/src/contexts/StudySessionContext.jsx](frontend/src/contexts/StudySessionContext.jsx)
- **How It Works in CleverPrep:**
  - `StudySessionManager` implements an **in-process Observer Pattern** (not a distributed Pub-Sub system or message broker). It keeps a listener array `this.listeners = []` ([line 29](frontend/src/manager/StudySessionManager.js#L29)), registers observers via `subscribe(listener)` which returns an unsubscribe cleanup function ([lines 76-83](frontend/src/manager/StudySessionManager.js#L76-L83)), and calls `notify()` ([lines 88-96](frontend/src/manager/StudySessionManager.js#L88-L96)) to inform all registered listeners whenever **Focus Session** state changes (`createSession`, `startSession`, `pauseSession`, `resumeSession`, `cancelSession`, `finalizeSession`, `tick`).
  - `StudySessionContext.jsx` registers its listener via `StudySessionManager.subscribe(...)` on mount and runs the returned unsubscribe cleanup on unmount ([lines 97-115](frontend/src/contexts/StudySessionContext.jsx#L97-L115)).
- **Why It Is Useful:** Decouples timer tick calculations and `localStorage` persistence from React components while preventing memory leaks through explicit unsubscribe cleanup.

---

### 2. Architectural Patterns & Techniques

#### Finite State Machine (FSM)

- **Implementation Location:** [frontend/src/manager/StudySessionManager.js](frontend/src/manager/StudySessionManager.js)
- **How It Works in CleverPrep:** Models the primary **Focus Session** lifecycle as `created → running ⇄ paused → finalizing → completed`, with cancellation (`created`, `running`, or `paused` → `cancelled`) handled as a separate transition via `cancelSession()` ([lines 347-367](frontend/src/manager/StudySessionManager.js#L347-L367)). Guard functions (`canStart`, `canPause`, `canResume`, `canComplete`, `canCancel`, `canReset` at [lines 38-60](frontend/src/manager/StudySessionManager.js#L38-L60)) prevent invalid transitions before `this.session.status` mutates ([lines 260-501](frontend/src/manager/StudySessionManager.js#L260-L501)). This is an explicit FSM implementation using status guards, **not** the GoF State Pattern with polymorphic state classes.
- **Why It Is Useful:** Prevents illegal transitions such as pausing an unstarted **Focus Session** or finalizing an already paused timer.

#### Service Layer

- **Implementation Location:** [backend/services/studyProgressService.js](backend/services/studyProgressService.js) and [backend/services/avatarStorageService.js](backend/services/avatarStorageService.js)
- **How It Works in CleverPrep:**
  - `studyProgressService.js` centralizes **Experience Points (XP)** formulas (`calculatePoints`, [lines 21-40](backend/services/studyProgressService.js#L21-L40)), timezone-aware `localDate` conversion (`getLocalDateString`, [lines 9-16](backend/services/studyProgressService.js#L9-L16)), **Daily Streak** and idempotency handling (`recordStudyActivity`, [lines 46-163](backend/services/studyProgressService.js#L46-L163)), and dashboard aggregations (`getUserAnalytics`, [lines 168-392](backend/services/studyProgressService.js#L168-L392)).
  - `avatarStorageService.js` encapsulates image validation, `sharp` WebP resizing, and file deletion (`AvatarStorageService`, [lines 9-71](backend/services/avatarStorageService.js#L9-L71)).
- **Why It Is Useful:** Keeps controllers thin and prevents duplicating gamification or image-processing rules across routes.

#### Middleware Pipeline

- **Implementation Location:** [backend/server.js](backend/server.js), [backend/middleware/auth.js](backend/middleware/auth.js), [backend/middleware/rateLimiter.js](backend/middleware/rateLimiter.js), and [backend/middleware/errorHandler.js](backend/middleware/errorHandler.js)
- **How It Works in CleverPrep:** Express processes incoming HTTP requests sequentially through CORS/JSON parsing ([server.js:38-64](backend/server.js#L38-L64)), route-level rate limiting (`authLimiter` / `emailLimiter`, [rateLimiter.js:3-25](backend/middleware/rateLimiter.js#L3-L25)), JWT verification and timezone sync (`protect`, [auth.js:4-62](backend/middleware/auth.js#L4-L62)), controller execution, 404 forwarding ([server.js:106-110](backend/server.js#L106-L110)), and centralized error formatting (`errorHandler`, [errorHandler.js:1-48](backend/middleware/errorHandler.js#L1-L48)).
- **Why It Is Useful:** Separates cross-cutting concerns (authentication, rate limiting, error normalization) from domain controllers.

#### Asynchronous Background Job Pipeline (In-Process)

- **Implementation Location:** [backend/controllers/podcastController.js](backend/controllers/podcastController.js), [backend/models/GenerationJob.js](backend/models/GenerationJob.js), and [backend/utils/backgroundAudioWorker.js](backend/utils/backgroundAudioWorker.js)
- **How It Works in CleverPrep:** Podcast generation runs asynchronously **within the Express backend process**—there is **no separate message broker or distributed job queue**. `GenerationJob` ([GenerationJob.js:3-22](backend/models/GenerationJob.js#L3-L22)) stores job status (`pending`, `processing`, `retrying`, `completed`, `failed`), progress, and error state in MongoDB. `generatePodcast` ([podcastController.js:39-63](backend/controllers/podcastController.js#L39-L63)) creates the `GenerationJob` record, starts `runGenerationPipeline(job._id)` ([lines 65-160](backend/controllers/podcastController.js#L65-L160)) without keeping the HTTP request open, and returns HTTP `201` with `jobId`. Once the **Podcast** script is saved, audio processing runs through the background worker `processPodcastAudio` ([backgroundAudioWorker.js:7-77](backend/utils/backgroundAudioWorker.js#L7-L77)) in batches (`CONCURRENCY_LIMIT = 2`), while clients poll `GET /api/podcasts/jobs/:id`.
- **Why It Is Useful:** Prevents HTTP request timeouts during multi-step LLM script generation and FFmpeg/TTS audio synthesis without requiring external queue infrastructure.
