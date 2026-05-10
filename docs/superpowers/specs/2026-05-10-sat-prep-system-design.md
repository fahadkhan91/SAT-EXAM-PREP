# SAT Prep System — Design Specification

**Date:** 2026-05-10  
**Author:** Fahad Khan  
**Target User:** Hassan (son, aiming for 1600)  
**Goal:** Production-grade AI-driven SAT performance optimization platform

---

## 1. System Overview

A full-stack web application that combines a structured SAT question bank, adaptive mock exam engine, PDF extraction pipeline, vector-powered RAG layer, and 11-layer AI analytics intelligence to help a student systematically reach a perfect 1600 score.

The system tracks not just right/wrong answers but timing psychology, careless mistake patterns, fatigue curves, and compares performance against elite 1600-scorer benchmarks — generating Claude-powered actionable coaching after every exam.

**Question sources:** College Board 8 official Digital SAT practice tests (pre-seeded) + Khan Academy SAT practice materials (imported via PDF upload pipeline) + admin-uploaded custom worksheets and past papers.

---

## 2. Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14 (App Router), Tailwind CSS, React Query, Recharts, Zustand |
| Backend | FastAPI, Pydantic v2, SQLAlchemy 2.0, Alembic |
| PDF Extraction | PyMuPDF, pdfplumber, pytesseract (OCR fallback) |
| Primary Database | PostgreSQL 16 + pgvector extension |
| Session / Queue | Redis, Celery (async PDF processing) |
| AI | Claude API (coach + extraction structuring), OpenAI text-embedding-3-small (vectors) |
| Proxy | Nginx (reverse proxy, static serving) |
| Infrastructure | Docker Compose, Git + GitHub |
| Testing | pytest (backend), Vitest + Playwright (frontend) |
| Logging | Structured JSON logging (backend), Sentry-ready |

### Deployment

All services defined in a single `docker-compose.yml`. Local: `docker compose up`. Cloud migration: push compose file + volumes to any VPS (DigitalOcean, Hetzner, etc.) — no code changes required.

### Git Remote

`https://github.com/fahadkhan91/SAT-EXAM-PREP.git`  
Commits created at each logical implementation milestone with conventional commit messages.

---

## 3. Repository Structure

```
SAT-PREP-SYSTEM/
├── backend/
│   ├── app/
│   │   ├── api/          # FastAPI routers (auth, exams, questions, analytics, upload, admin)
│   │   ├── core/         # Config, security, logging
│   │   ├── models/       # SQLAlchemy ORM models
│   │   ├── schemas/      # Pydantic schemas
│   │   ├── services/     # Business logic (exam engine, scoring, pdf, rag, ai_coach)
│   │   ├── tasks/        # Celery async tasks (pdf extraction, analytics snapshots)
│   │   └── db/           # Session, migrations (Alembic)
│   ├── tests/
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/
│   ├── app/              # Next.js App Router pages
│   ├── components/       # Shared UI components
│   ├── lib/              # API client, hooks, utils
│   ├── Dockerfile
│   └── package.json
├── nginx/
│   └── nginx.conf
├── docker-compose.yml
├── .env.example
└── docs/
```

---

## 4. Data Model

### 4.1 users
```
id              uuid PK
name            varchar
email           varchar UNIQUE
password_hash   varchar
role            enum(student, admin)
target_score    int (default 1600)
created_at      timestamp
```

### 4.2 questions
```
id                   uuid PK
section              enum(math, english)
subsection           varchar          -- e.g. "Algebra", "Grammar & Usage"
tags                 text[]           -- fine-grained topic tags
content              text
options              jsonb            -- {A: ..., B: ..., C: ..., D: ...}
correct_answer       varchar
explanation          text
recommended_time_secs int             -- per-question target time (e.g. 70s)
initial_difficulty   enum(easy, medium, hard, killer)
adaptive_difficulty  float (0.0–1.0) -- recalculated after each exam
module_target        enum(module_1, module_2_standard, module_2_hard, any)
                                     -- which module this question is suited for
position_hint        int              -- approximate position within module (1=early/easy, 27=late/hard)
times_seen           int DEFAULT 0
times_correct        int DEFAULT 0
source               varchar          -- "College Board PT3", "Khan Academy", "Uploaded: worksheet.pdf"
source_page          int              -- PDF page number if extracted
is_active            bool DEFAULT true -- soft delete
embedding            vector(1536)     -- pgvector: text-embedding-3-small
created_at           timestamp
approved_at          timestamp        -- null = pending admin review
approved_by          uuid FK→users
```

### 4.3 exams
```
id                    uuid PK
user_id               uuid FK→users
type                  enum(full, math_only, english_only, quick_practice, simulation)
status                enum(active, completed, abandoned)
started_at            timestamp
completed_at          timestamp
math_score            int (200–800)
english_score         int (200–800)
total_score           int (400–1600)

-- Module tracking (mirrors real Digital SAT structure)
rw_m1_raw_score       int              -- RW Module 1 raw (0–27)
rw_m2_path            enum(standard, hard)
rw_m2_raw_score       int              -- RW Module 2 raw (0–27)
math_m1_raw_score     int              -- Math Module 1 raw (0–22)
math_m2_path          enum(standard, hard)
math_m2_raw_score     int              -- Math Module 2 raw (0–22)
score_table_ref       varchar          -- which CB conversion table used (e.g. "PT5")

metadata              jsonb            -- exam config snapshot
```

### 4.8 score_conversion_tables
```
id            uuid PK
source        varchar          -- "CB_PT1" through "CB_PT8" (College Board Practice Tests)
section       enum(math, english)
m2_path       enum(standard, hard)
m1_raw        int              -- Module 1 raw score (0–27 RW / 0–22 Math)
m2_raw        int              -- Module 2 raw score (0–27 RW / 0–22 Math)
scaled_score  int              -- official College Board scaled score (200–800)

-- Composite PK: (source, section, m2_path, m1_raw, m2_raw)
```
Pre-seeded from all 8 published College Board Digital SAT practice test answer key PDFs. One row per unique (m1_raw, m2_raw, path) combination. Scoring service looks up the row matching the student's actual module raws and path to produce a College Board-accurate section score.

### 4.4 exam_questions
```
id                    uuid PK
exam_id               uuid FK→exams
question_id           uuid FK→questions
position              int
user_answer           varchar
is_correct            bool
time_spent_secs       int              -- per-question timer
difficulty_at_time    float            -- adaptive_difficulty snapshot at exam time
score_contribution    float            -- weighted score points
mistake_type          enum(conceptual, timing_pressure, careless, guessing, vocab_gap, null)
flagged_for_review    bool DEFAULT false
```

### 4.5 analytics_snapshots
```
id                  uuid PK
user_id             uuid FK→users
recorded_at         timestamp
math_accuracy       float
english_accuracy    float
avg_time_per_q_math   float
avg_time_per_q_eng    float
weak_tags           text[]
strong_tags         text[]
projected_score     int
score_range_low     int
score_range_high    int
confidence_pct      float            -- 1600 predictor confidence
readiness_1600_pct  float
burnout_risk        enum(low, medium, high)
score_volatility    enum(low, medium, high)
careless_rate       float
consistency_index   float
```

### 4.6 question_imports
```
id               uuid PK
imported_by      uuid FK→users
filename         varchar
format           enum(pdf, csv, json)
questions_total  int
questions_added  int
questions_duped  int
questions_failed int
imported_at      timestamp
status           enum(processing, pending_review, completed, failed)
error_log        text
celery_task_id   varchar
```

### 4.7 benchmark_data
```
id            uuid PK
score_band    enum(avg, s1400, s1500, s1600)
section       enum(math, english)
tag           varchar
avg_time_secs float
avg_accuracy  float
updated_at    timestamp
```

---

## 5. Core Features

### 5.1 Mock Exam Engine

**Exact Digital SAT Module Structure (mirrors College Board format):**

| Section | Module | Questions | Time | Notes |
|---|---|---|---|---|
| Reading & Writing | Module 1 | 27 | 32 min | Mixed easy→hard, all students |
| Reading & Writing | Module 2 Hard | 27 | 32 min | If M1 raw ≥ 17/27 (~63%) |
| Reading & Writing | Module 2 Standard | 27 | 32 min | If M1 raw < 17/27 |
| *(10-min break)* | | | | |
| Math | Module 1 | 22 | 35 min | Mixed easy→hard, all students |
| Math | Module 2 Hard | 22 | 35 min | If M1 raw ≥ 14/22 (~64%) |
| Math | Module 2 Standard | 22 | 35 min | If M1 raw < 14/22 |

Module 2 path is determined the moment Module 1 is submitted — it is binary (hard or standard), not gradient. The threshold approximates College Board's undisclosed cutoff based on published practice test data.

**Question Ordering within Each Module:**
Questions are ordered easy → medium → hard within each module (matching real SAT structure). `position_hint` on the question record drives ordering: Module 1 spans positions 1–27, questions sorted ascending by position_hint. Module 2 (hard) draws from higher-difficulty pool; Module 2 (standard) from lower.

**Exam Types:**
- **Full SAT** — RW Module 1 → (gate) → RW Module 2 + 10-min break + Math Module 1 → (gate) → Math Module 2
- **Math Only** — Math Module 1 → (gate) → Math Module 2
- **English Only** — RW Module 1 → (gate) → RW Module 2
- **Quick Practice** — user-defined: section, difficulty mix, question count, no adaptive gating
- **Simulation Mode** — full-screen lock, no pause, full adaptive module structure, official layout

**Question Selection Algorithm:**
1. Filter by section and `module_target` (module_1 or module_2_standard/hard)
2. Sort by `position_hint` ascending within module — easy→hard ordering preserved
3. Deprioritise questions seen in last 3 exams by this user
4. For Module 1: weight towards weak tags from latest analytics snapshot
5. For Module 2 hard: enforce minimum 40% hard/killer questions
6. For Module 2 standard: enforce maximum 20% hard questions

### 5.2 Timer System

- **Section countdown** stored in Redis with TTL = section time limit
- **Per-question stopwatch** starts on question load, saved on advance/submit
- **Auto-submit** fires when section countdown reaches 0
- **Crash-safe**: reopening active exam restores remaining time from Redis
- Frontend polls via Server-Sent Events (SSE) every second

### 5.3 Scoring Engine — Official College Board Conversion Tables

The system does **not** use weighted multipliers. It replicates the real SAT scoring exactly using College Board's official raw→scaled score conversion tables from all 8 published Digital SAT practice tests.

**How it works:**

1. When a module is submitted, the service counts raw correct answers: `m1_raw` and `m2_raw` per section
2. The Module 2 path (hard or standard) is already recorded on the exam row
3. Service queries `score_conversion_tables` for a matching row:
   ```sql
   SELECT scaled_score FROM score_conversion_tables
   WHERE section = $section
     AND m2_path = $path
     AND m1_raw = $m1_raw
     AND m2_raw = $m2_raw
     AND source = $table_ref
   ```
4. If exact match not found (edge case): interpolate between nearest two rows
5. Section scores stored as `math_score` and `english_score` (200–800 each)
6. `total_score = math_score + english_score` (400–1600)

**Score range by module path:**

| Path | Approx. Section Score Range |
|---|---|
| Hard Module 2 | ~550–800 |
| Standard Module 2 | ~200–600 |

**Score table rotation:** The system defaults to the PT5 conversion table (most representative mid-difficulty form). Admin can switch the active table reference per exam type in settings. This matches what College Board does — each real test sitting uses a specific form's table.

**`score_contribution` on exam_questions:** Still recorded as 1 (correct) or 0 (incorrect) raw — no weights. The difficulty analytics (Layer 6 matrix, benchmarking) use `adaptive_difficulty` separately from scoring, keeping analytics and official scoring cleanly separated.

### 5.4 Recommended Time per Question

Each question carries `recommended_time_secs` (set on import, editable by admin). Post-exam review shows:
- Recommended: 70s | You took: 120s → colour-coded indicator
  - Green: ≤ recommended
  - Yellow: 100–150% of recommended
  - Red: > 150% of recommended
- Analytics surface "slowest question types" across all exams

### 5.5 Adaptive Difficulty Update

After every exam completion, a Celery background task:
1. Retrieves all exam_questions answered in the exam
2. For each question: `new_adaptive = (1 - times_correct/times_seen)` with exponential smoothing (α=0.3)
3. Writes updated `adaptive_difficulty` back to question
4. Regenerates analytics snapshot for the user

---

## 6. PDF Extraction Pipeline

### 6.1 Flow

```
Upload PDF → Celery task queued → Detect type (text vs scanned)
  → Text PDF: pdfplumber extracts raw text per page
  → Scanned PDF: PyMuPDF renders pages to image → pytesseract OCR
  → Raw text chunks sent to Claude API for structured extraction
  → Claude returns: question, choices, answer, explanation, topic, difficulty, section, source_page
  → pgvector cosine similarity check (threshold: 0.95) → flag duplicates
  → Questions written to DB with status=pending_review
  → Admin notified → Admin reviews, edits, approves in UI
  → On approval: embedding generated → stored in questions.embedding → question active
```

### 6.1b Question Sources

| Source | Method | Notes |
|---|---|---|
| College Board Practice Tests 1–8 | Pre-seeded JSON at setup | ~1,000+ questions, all sections. Publicly available from collegeboard.org |
| Khan Academy SAT Practice | PDF upload via admin panel | Khan Academy provides free SAT worksheets and practice sets. Download as PDF from khanacademy.org/sat, upload to system. Automated scraping not used (ToS compliance) |
| Custom worksheets / past papers | PDF upload via admin panel | Any SAT-format PDF — tutor worksheets, school papers, third-party books |
| Manual entry | Admin question editor | Direct input for individual questions |

Khan Academy content integrates through the same PDF extraction pipeline as any other upload — no special handling required. The `source` field on the question record stores `"Khan Academy"` for tracking.

### 6.2 Claude API Extraction Prompt

Claude receives a raw text chunk from a PDF page and returns structured JSON:
```json
{
  "questions": [
    {
      "content": "...",
      "options": {"A": "...", "B": "...", "C": "...", "D": "..."},
      "correct_answer": "B",
      "explanation": "...",
      "topic": "Linear equations",
      "difficulty": "medium",
      "section": "math",
      "source_page": 4
    }
  ]
}
```

### 6.3 Admin Review UI

- Table of all pending questions from an import job
- Inline editable fields (click to edit any field)
- Duplicate warning badge with similarity % and link to matching question
- Bulk approve / approve one / reject / flag for re-extraction
- Import job status panel (processing → pending review → completed)

### 6.4 Duplicate Prevention

On each candidate question:
1. Generate embedding via text-embedding-3-small
2. `SELECT id, content, 1 - (embedding <=> $1) AS similarity FROM questions WHERE is_active=true ORDER BY similarity DESC LIMIT 3`
3. If top result similarity > 0.95: mark as duplicate, show warning in admin UI
4. Admin can override (approve anyway) or reject

---

## 7. RAG Pipeline

pgvector powers three use cases:

| Use Case | Trigger | Vector Query |
|---|---|---|
| Duplicate detection | On PDF import | Cosine similarity > 0.95 → flag |
| AI explanations | Wrong answer submitted | Top-3 similar questions → Claude context |
| Weakness-based retrieval | AI Coach drill generation | Embed weak tag → nearest neighbours → drill set |

All embeddings: OpenAI `text-embedding-3-small` (1536 dimensions), stored in `questions.embedding` (vector column via pgvector).

---

## 8. AI Intelligence Layers

### Layer 1: Adaptive Difficulty Panel
- Live `current_difficulty` for Math and English, displayed on dashboard
- Recalculated every 5 questions during active exam (rolling 5-question accuracy window)
- Labels: EASY / MEDIUM / HARD / HARD+

### Layer 2: Adaptive Confidence Score
Composite score (0–100%): weighted blend of accuracy (40%), consistency (25%), speed vs benchmark (20%), difficulty level (15%).

### Layer 3: 1600 Predictor Engine
After each exam, the analytics snapshot stores:
- `projected_score`: weighted moving average of last 5 exam scores
- `score_range_low/high`: projected ± 1.5 standard deviations
- `confidence_pct`: based on number of exams and score stability
- `readiness_1600_pct`: composite — hard question accuracy, killer accuracy, careless rate, timing consistency
- `burnout_risk`: derived from exam frequency and score trend direction
- `score_volatility`: standard deviation of last 5 scores (low/medium/high)
- `estimated_days_to_1600`: regression on score trend slope

### Layer 4: Careless Mistake Detection
`mistake_type` classified per exam_question by the scoring service using rule-based logic:

| Type | Rule |
|---|---|
| `careless` | time_spent < 30s AND is_correct=false AND topic accuracy historically > 80% |
| `timing_pressure` | question in last 20% of section time AND speed spike AND is_correct=false |
| `conceptual` | time_spent > avg AND is_correct=false AND same tag wrong > 2 times |
| `guessing` | time_spent < 10s |
| `vocab_gap` | section=english AND slow AND wrong AND passage-type question |

`careless_rate` stored in analytics snapshot. Target: < 5%.

### Layer 5: Time Pressure Heatmap
Post-exam analytics compute accuracy by question position within the section. Stored as a JSON array in exam results. Dashboard renders a bar chart coloured green → red showing fatigue curve. Fatigue alert fires when accuracy in the last third of questions drops > 15% vs first third.

### Layer 6: Question Difficulty × Accuracy Matrix
Four rows (Easy / Medium / Hard / Killer) × two columns (Math / English). Accuracy per cell calculated from all exam_questions for the user. Status badges: Mastered (>90%) / Developing (70–90%) / Focus Area (50–70%) / Critical (<50%).

### Layer 7: AI Coach Recommendations
After every exam completion, a Celery task calls Claude API with:
- Last 5 analytics snapshots
- Weak tags, careless rate, timing patterns, mistake type distribution
- Benchmark gaps (user vs 1600-scorer speed per tag)

Claude returns 2–4 actionable recommendations in structured JSON, displayed on the AI Coach screen. Examples:
- "You consistently lose time in evidence-based reading questions. Focus on passage mapping drills. Recommended: 20 questions/day."
- "You are attempting hard algebra too slowly. Target speed: under 75 seconds."

### Layer 8: Tactical Strategy Engine
Rule-based strategy tips personalised to the student's profile:
- Skip-and-return recommendations for known weak question types
- Time banking rules based on section timing patterns
- Estimated score gain per strategy (computed from historical timing data)
- Elimination strategy triggers (flagged when guessing rate > 15%)

### Layer 9: Elite Benchmarking
`benchmark_data` table stores avg time and accuracy per tag per score band (avg / 1400 / 1500 / 1600). Populated from seeded reference data. Displayed as horizontal bar charts comparing Hassan's performance to each band per skill.

### Layer 10: Weakness Recovery Tracker
Per tag: accuracy 14 days ago vs accuracy today, computed from exam_questions joined with question tags, filtered by date range. Displayed with delta and direction arrow. Tags with no change for 14 days highlighted as "needs focus."

### Layer 11: Focus & Fatigue Detection
- Best practice window: computed from exam start times and accuracy — the 2-hour window with consistently highest accuracy recommended
- Fatigue alert threshold: accuracy drop > 15% after 45 mins of exam time
- Pattern stored in analytics_snapshot for trend display

---

## 9. Exam Simulation Mode

- Full-screen browser lock (Fullscreen API + keyboard trap)
- No pause, no navigation away
- Strict section timer, auto-submit on expiry
- 10-minute break screen between modules
- Digital SAT layout: passage left / question right for reading; clean single-question view for math
- Calculator availability follows SAT rules (Math Module 2 only)
- Reference sheet toggle (Math)
- Passage annotation (highlight, strikethrough)
- Answer review screen before section submit
- Module 2 path determined by Module 1 raw score at submission: RW ≥ 17/27 → hard, Math ≥ 14/22 → hard (binary gate, identical to real SAT)
- Calculator allowed on Math Module 2 only; reference sheet available both Math modules

---

## 10. Application Screens

| Screen | Route | Key Features |
|---|---|---|
| Dashboard | `/` | Score summary, AI insights, predictor, quick-start exam |
| Exam Launch | `/exam/new` | Type selector, difficulty preview, estimated time |
| Exam Mode | `/exam/[id]` | Full-screen timer, question navigator, annotation |
| Results Review | `/exam/[id]/results` | Per-question time vs recommended, mistake type, AI explanation |
| Analytics | `/analytics` | 11 intelligence layers, charts, heatmap, matrix |
| AI Coach | `/coach` | Recommendations, drill generator, tactical strategy |
| Topic Practice | `/practice` | Tag-filtered question sets, difficulty selector |
| PDF Upload | `/admin/upload` | Drag-drop PDF, extraction progress, admin review table |
| Question Bank | `/admin/questions` | Browse, search (semantic + keyword), edit, activate/deactivate |
| User Management | `/admin/users` | Accounts, roles, per-student analytics view |

---

## 11. API Design (Key Endpoints)

```
POST   /api/auth/register
POST   /api/auth/login
GET    /api/auth/me

POST   /api/exams/                    # create exam (returns exam_id + questions)
GET    /api/exams/{id}                # get exam state
POST   /api/exams/{id}/answer         # submit answer for one question
POST   /api/exams/{id}/submit         # submit entire section/exam
GET    /api/exams/{id}/results        # full results with analytics

GET    /api/analytics/dashboard       # current user snapshot
GET    /api/analytics/trends          # score history
GET    /api/analytics/heatmap/{exam}  # time pressure heatmap for one exam
GET    /api/analytics/benchmark       # user vs score bands

GET    /api/coach/recommendations     # latest AI coach output
GET    /api/coach/drill               # weakness-based question set

POST   /api/admin/upload              # upload PDF → returns task_id
GET    /api/admin/upload/{task_id}    # extraction job status
GET    /api/admin/pending             # pending questions for review
PATCH  /api/admin/questions/{id}      # edit question fields
POST   /api/admin/questions/{id}/approve
POST   /api/admin/questions/{id}/reject

GET    /api/questions/                # paginated question bank (admin)
GET    /api/questions/{id}
PATCH  /api/questions/{id}
```

---

## 12. Error Handling & Logging

- All API errors return `{detail: string, code: string}` JSON with appropriate HTTP status
- Structured JSON logs on backend: `{timestamp, level, service, user_id, request_id, message}`
- Celery task failures logged to `question_imports.error_log`
- Frontend: React Error Boundaries on exam mode and analytics panels
- Redis session loss during exam: on reconnect, remaining time restored from Redis; if Redis lost, exam auto-abandoned with full credit for answered questions

---

## 13. Testing Strategy

**Backend (pytest):**
- Unit tests: scoring engine, mistake classifier, difficulty updater, PDF extraction parser
- Integration tests: exam flow (create → answer → submit → results), PDF import pipeline
- API tests: all endpoints with auth

**Frontend (Vitest + Playwright):**
- Component tests: timer, question navigator, answer submission
- E2E: full exam flow, PDF upload flow, analytics dashboard render

**Coverage target:** ≥ 80% for scoring engine and exam state machine (critical paths).

---

## 14. Git Workflow

- Commits created at each logical implementation milestone
- Conventional commits: `feat:`, `fix:`, `chore:`, `test:`, `docs:`
- Remote: `https://github.com/fahadkhan91/SAT-EXAM-PREP.git`
- Branch: `main` for stable, feature branches for parallel work
- `.gitignore` covers: `.env`, `__pycache__`, `node_modules`, `.superpowers/`, `*.pyc`

---

## 15. Implementation Phases

| Phase | Scope |
|---|---|
| 1 | Repo init, Docker Compose, DB schema + Alembic migrations, auth (JWT) |
| 2 | Question bank seeder: College Board PT1–PT8 JSON + score_conversion_tables seeder |
| 3 | Exact Digital SAT exam engine: 2-module adaptive structure, binary M2 gate, question ordering |
| 4 | Official scoring via conversion table lookup; timer system (Redis/SSE); simulation mode |
| 5 | PDF extraction pipeline (PyMuPDF + OCR + Claude structuring) + admin review UI |
| 6 | Khan Academy PDF import support; pgvector setup, embeddings, duplicate detection |
| 7 | Analytics engine (all 11 layers) + benchmark_data seeder |
| 8 | Claude API integration: AI Coach recommendations + tactical strategy engine |
| 9 | Frontend: all 10 screens, responsive (Next.js App Router + Tailwind) |
| 10 | Tests (pytest + Playwright), structured logging, error handling, final polish |

---

## 16. Out of Scope (v1)

- Mobile native apps (iOS/Android) — responsive web covers mobile
- Real-time multiplayer / head-to-head exam mode
- Payment / subscription system
- Automated question generation (questions come from real SAT sources only)
- Automated scraping of Khan Academy or any third-party site (ToS compliance — manual PDF upload used instead)
- IRT (Item Response Theory) theta estimation — official CB conversion tables give equivalent accuracy without the complexity
