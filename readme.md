# ClipForge — Project Structure

```plaintext
clipforge/
│
├── apps/                          # Deployable applications
│   ├── api/                       # Core backend (Node.js/Express or Fastify)
│   │   ├── src/
│   │   │   ├── routes/            # API route handlers
│   │   │   ├── controllers/       # Business logic layer
│   │   │   ├── services/          # Core service modules
│   │   │   │   ├── ingestion/     # Video input handling
│   │   │   │   ├── detection/     # Highlight detection engine
│   │   │   │   ├── extraction/    # Clip cutting + formatting
│   │   │   │   ├── subtitles/     # Whisper subtitle pipeline
│   │   │   │   ├── overlay/       # Hook text + branding overlays
│   │   │   │   ├── narration/     # AI voiceover (future)
│   │   │   │   └── export/        # Final render + packaging
│   │   │   ├── jobs/              # Background job definitions
│   │   │   ├── middleware/        # Auth, error handling, rate limiting
│   │   │   ├── config/            # Env, constants, feature flags
│   │   │   └── utils/             # Shared helpers
│   │   ├── tests/
│   │   └── package.json
│   │
│   ├── worker/                    # Separate process for heavy video jobs
│   │   ├── src/
│   │   │   ├── processors/        # FFmpeg, PySceneDetect wrappers
│   │   │   ├── queue/             # Job queue consumers (BullMQ)
│   │   │   └── utils/
│   │   └── package.json
│   │
│   └── dashboard/                 # Admin/monitoring UI (future)
│       └── (Next.js or React)
│
├── packages/                      # Shared internal packages (monorepo)
│   ├── pipeline-core/             # Shared pipeline logic, types, interfaces
│   ├── video-utils/               # FFmpeg abstraction layer
│   ├── ai-clients/                # Whisper, TTS, LLM wrappers
│   └── shared-types/              # TypeScript types across apps
│
├── pipeline/                      # The actual media processing engine
│   ├── stages/
│   │   ├── 01_ingest.js           # Step 1 — intake video
│   │   ├── 02_detect.js           # Step 2 — highlight detection
│   │   ├── 03_extract.js          # Step 3 — clip extraction + 9:16
│   │   ├── 04_subtitles.js        # Step 4 — Whisper transcription
│   │   ├── 05_overlay.js          # Step 5 — hook text rendering
│   │   ├── 06_narrate.js          # Step 6 — AI narration (optional)
│   │   └── 07_export.js           # Step 7 — final render
│   ├── orchestrator.js            # Runs stages in sequence/parallel
│   └── pipeline.config.js         # Stage toggles, model settings
│
├── scripts/                       # One-off dev/ops scripts
│   ├── run_pipeline.sh
│   ├── test_detection.sh
│   └── setup_env.sh
│
├── media/                         # Local media I/O (gitignored)
│   ├── input/                     # Drop raw match footage here
│   ├── clips/                     # Intermediate cut clips
│   ├── subtitles/                 # Generated .srt / .ass files
│   ├── overlays/                  # Rendered overlay frames
│   └── final/                     # Upload-ready shorts
│
├── models/                        # Local AI models (gitignored)
│   ├── whisper/                   # Whisper tiny/base weights
│   └── tts/                       # Piper/Edge-TTS models
│
├── config/
│   ├── default.json               # Base config
│   ├── development.json
│   └── production.json
│
├── docs/
│   ├── PRD.md
│   ├── ARCHITECTURE.md
│   ├── PIPELINE.md
│   └── API.md
│
├── .github/
│   └── workflows/                 # CI/CD pipelines (later)
│
├── docker/
│   ├── Dockerfile.api
│   ├── Dockerfile.worker
│   └── docker-compose.yml
│
├── .env.example
├── .gitignore
├── README.md
└── package.json                   # Root monorepo config
