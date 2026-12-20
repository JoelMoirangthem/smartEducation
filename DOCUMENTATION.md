# SmartEducation technical guide

Use the [local setup guide](README.md#local-setup) for prerequisites, environment settings and launch commands. The following sections describe which service handles each request and how to check the results.

## Architecture

| Component | Responsibility | Entry point |
| --- | --- | --- |
| React and Vite | Browser application, including the tutor and agent chat modes | [Routes](frontend/src/App.jsx) and [chat](frontend/src/components/chat/ChatPage.jsx) |
| Express | Authentication, school APIs, Socket.IO and the startup probe for the agent | [Server](backend/src/server.js) |
| FastAPI | Agent and tutor streaming endpoints, MongoDB tools and approval handling | [Agent routes](backend/agent-py/main.py) and [tutor](backend/agent-py/tutor.py) |
| Flask | Face registration, matching and removal | [DeepFace service](face-service/app_deepface.py) |
| MongoDB | School records, chat sessions and agent audit events | [Agent data access](backend/agent-py/db.py) |

The [Vite proxy](frontend/vite.config.js) routes `/api/v1/agent` and `/api/v1/ai/chat` to port 8000 before the general `/api` rule sends requests to port 5000. Preserve this order when configuring a reverse proxy.

## Backend API

The abbreviated paths below use the `/api/v1` prefix. The agent table gives complete paths.

### 🔐 Authentication (`/auth`)
| Method | Path | Description | Access |
|---|---|---|---|
| POST | `/auth/register` | Create the first administrator or register a permitted non-admin account | Public (rate-limited) |
| POST | `/auth/login` | JWT login (role-aware) | Public (rate-limited) |
| POST | `/auth/admin/create-user` | Admin creates teacher/student accounts | Admin |

### 👥 User Management (`/user`) — all require JWT
| Method | Path | Description |
|---|---|---|
| GET | `/user/profile` | Fetch current user profile |
| PUT | `/user/profile` | Update bio/name |
| POST | `/user/profile/avatar` | Upload avatar (Cloudinary) |
| GET | `/user/students` | Students of all classes the teacher manages |
| GET | `/user/classes` | Classes the teacher is associated with |
| GET | `/user/subjects` | Subjects (teacher: own; student: class subjects; admin: all) |

### 📸 AI Face Attendance (`/face-attendance`) — all require JWT
| Method | Path | Description |
|---|---|---|
| POST | `/face-attendance/register` | Send 5–15 face images → Python service builds a centroid embedding (rate-limited) |
| POST | `/face-attendance/mark` | Frame-by-frame recognition → marks attendance with 5s cooldown (rate-limited) |
| GET | `/face-attendance/check/:userId` | Check registration status |
| GET | `/face-attendance/health` | Python service health + registered count |

### 📝 Academic Services
| Route group | Endpoints | Notes |
|---|---|---|
| `/attendance` | `POST /start`, `POST /end`, `POST /mark`, `GET /stats`, `GET /student-stats`, `GET /session/:id/export` | Teacher-owned sessions; QR device anti-share; CSV export |
| `/marks` | `POST /add`, `GET /`, `PUT /:markId` | Marks with % virtual field; real-time notifications |
| `/notices` | `POST /create`, `POST /add`, `GET /`, `GET /:id`, `PUT /:id`, `DELETE /:id` | Role/class/subject targeted, soft-delete, socket push |
| `/notes` | `POST /upload`, `GET /`, `PUT /:id/view`, `GET /download/:id`, `DELETE /:id` | Local disk storage; teacher-scoped access |
| `/notifications` | `GET /`, `POST /` (admin only), `PUT /read-all`, `PUT /:id/read`, `DELETE /read` | 7-day TTL |

### 🤖 AI Tutor & Coach (`/ai`)
| Method | Path | Description |
|---|---|---|
| POST | `/ai/explain` | Simplified explanations of course material |
| POST | `/ai/quiz` | Auto-generates 5 MCQs from study material |
| POST | `/ai/analyze` | Performance coaching from marks (AI with rule-based fallback) |
| POST | `/ai/chat` | **Streaming** chat with session persistence — served by the Python agent service (`:8000`) |
| GET | `/ai/sessions`, `/ai/sessions/:id` | Chat history (filter by `?mode=tutor\|agent`) |
| DELETE | `/ai/sessions/:id` | Delete a session |

### School operations assistant

| Method | Path | Behavior |
| --- | --- | --- |
| POST | `/api/v1/agent/chat` | Start a turn with a nonempty `message`. Optional fields include `history` and `sessionId`. |
| POST | `/api/v1/agent/approve` | Submit `approvalId` and a `decision` of `approve` or `reject` to resume a paused turn. |
| GET | `/api/v1/agent/health` | Check provider status and tool count with an authenticated request. |
| GET | `/health` | Probe the FastAPI service directly on port 8000 without a session. |

#### Tools and approvals

1. At startup the service imports [eight tool modules](backend/agent-py/tools/__init__.py). They declare 77 distinct tool names. The health endpoint reports the full registry size.
2. The [agent builder](backend/agent-py/core.py) filters tools by the user’s role. A teacher and a student can therefore see different tools.
3. A read tool can run directly. For a write or destructive operation, the [approval policy](backend/agent-py/approval.py) pauses execution. The [approval card](frontend/src/components/chat/ApprovalCard.jsx) shows the proposed arguments and a preview when available.
4. The [turn handler](backend/agent-py/service.py) checks the requesting user before resuming. If several interrupts are pending together, the decision applies to the batch. The service keeps pending approvals in memory. A cleanup task runs once per minute and expires turns older than 15 minutes by default, measured from the start of the turn. Set `AGENT_APPROVAL_TTL_MIN` to change the limit.

The chat and approval endpoints stream newline-delimited messages. Each line starts with `[EVT] ` followed by a JSON object. Common event types include `token`, `tool_start`, `tool_result`, `approval`, `answer`, `error` and `done`. An approval event pauses the turn until a decision arrives.

#### Provider behavior

The [provider selector](backend/agent-py/llm.py#L54-L99) starts with the first configured provider in this order — AgentRouter, Sarvam, NVIDIA. The [turn handler](backend/agent-py/service.py#L293-L325) can switch providers on recognized billing, authentication or stalled-stream errors. It asks for **one** alternative. If that provider has already failed in the same run, the handler returns an error.

| Configured providers | What happens during a run | Providers attempted |
| --- | --- | --- |
| All three | AgentRouter reports a quota error after a read. Sarvam responds. | AgentRouter → Sarvam |
| All three | AgentRouter reports a quota error, then Sarvam stalls. The selector proposes AgentRouter again, so the run ends with an error. | AgentRouter → Sarvam |
| AgentRouter and NVIDIA | AgentRouter reports a quota error. NVIDIA responds. | AgentRouter → NVIDIA |
| Sarvam and NVIDIA | Sarvam stalls. NVIDIA responds. | Sarvam → NVIDIA |
| All three | A write tool returns, then AgentRouter reports a quota error. | AgentRouter only |
| All three | AgentRouter returns an unrelated error such as `invalid field`. | AgentRouter only |

A non-read tool result stops automatic switching for the rest of that invocation. The handler [initializes the provider and retry flags](backend/agent-py/service.py#L204-L211) each time `run_turn` starts, including when an approval resumes a paused turn. Before repeating an interrupted update, check whether the change already took effect.

By default the [turn handler](backend/agent-py/service.py) waits up to 90 seconds for the next graph event. The [configuration](backend/agent-py/config.py) sets `AGENT_MAX_STEPS` to 12. The [rate limit settings](backend/agent-py/ratelimit.py) specify 20 chat requests and 60 approval requests per minute.

### 🛠️ Admin (`/admin`)
Classes, subjects, academic years CRUD; `GET /students`, `GET /users`, `PUT /users/:id/update-academic`, `GET /stats`.

---

## 🗄️ Data Schema (MongoDB Models)

| Model | Key fields | Integrity logic |
|---|---|---|
| `User` | name, email (unique), password (bcrypt), role (admin/teacher/student), classId, managedClassIds[], assignedSubjectIds[], academicYearId, avatar | Index `{role,classId}` |
| `AttendanceRecord` | sessionId, studentId, attendanceType (qr/face), confidence, status, markedAt | **Unique `{sessionId,studentId}`** (anti-proxy) + sparse unique `{sessionId,deviceId}` (anti-sharing) |
| `AttendanceSession` | teacherId, classId, subjectId, isActive, expiresAt (+1h) | TTL index on expiresAt; auto-closes prior active sessions |
| `Mark` | studentId, subjectId, examType, marksObtained, maxMarks, uploadedBy | Virtual `percentage`; indexes by student/subject |
| `Subject` | name, code, classId, teachers[], creditHours | Unique `{classId,code}` |
| `Class` | name, code (unique), section, academicYearId, classTeacher | Index `{academicYearId,name}` |
| `Notice` | title, content, targetType (ALL/CLASS/SUBJECT/ROLE), classId, subjectId, priority | Soft delete via `isActive` |
| `Note` | title, fileUrl, publicId, subjectId, classId, views[], downloads[] | Local disk backed |
| `Notification` | userId, message, type, relatedId, isRead | TTL 7 days |
| `ChatSession` | user, title, mode (tutor/agent), messages[] (capped at 100) | Scoped per user |
| `AgentActionLog` | userId, tool, severity (read/write/destructive), args (sanitized), status, summary, sessionId, approvalId, ip | Audit trail for agent executions; index `{userId, createdAt}` |
| `FaceData` | userId (unique), imagesCount, isRegistered | Metadata only — embeddings live in Python service |
| `AcademicYear` | name (unique), startDate, endDate, isCurrent | Single current year enforced in controller |

---

## 🐍 Python Face Service (port 5001)

Two engines ship in `face-service/`:

1. **Primary: `app_deepface.py`** — `DeepFace` with the **Facenet** model.
   - Registration: ≥5 images (default) with a detectable face each → average embedding ("centroid") → encrypted with Fernet when a key is configured → pickled to `embeddings.pkl`.
   - Recognition: live frame → Facenet embedding → L2 distance vs all registrants → match if `distance < FACE_THRESHOLD` (default `0.68`) **and** confidence ≥ `MIN_CONFIDENCE` (default `35%`).
   - Encryption key from `EMBEDDING_ENCRYPTION_KEY` in `face-service/.env` (generate via `generate_key.py`, which writes `.env` for you).
   - Backward-compatible decrypt: old plaintext embeddings remain readable.
2. **Alternative engine: `app.py`** — `face_recognition` (dlib) engine, 128-D encodings, same API contract, threshold default `0.5`.

### Primary service endpoints
- `GET /health` → `{ status, registered_faces, encryption_enabled, threshold }`
- `POST /register-face` `{ studentId, images: [base64...] }` → 200 `{ message, images_processed, ... }` | 400 if <5 valid faces
- `POST /recognize-face` `{ image: base64 }` → 200 `{ recognized, studentId?, confidence?, distance?, reason? }`
- `DELETE /delete-face/<studentId>`

### Environment variables (`face-service/.env`)
```env
EMBEDDING_ENCRYPTION_KEY=   # generate_key.py
EMBEDDINGS_FILE=embeddings.pkl
FLASK_PORT=5001
FACE_THRESHOLD=0.68         # lower = stricter
MIN_CONFIDENCE=35           # minimum accepted confidence %
FLASK_DEBUG=false
```

---

## 💻 Frontend Implementation

- **API layer**: `src/services/api.js` — central axios instance (`VITE_API_URL` or dev proxy `/api`), auto-attaches JWT, handles 401 globally.
- **Real-time**: `src/services/socket.service.js` — socket.io with `auth: { token }` handshake (server-verified JWT), room joining on `authenticate`.
- **Pages**: role-based routing via `ProtectedRoute`; face registration (`FaceRegister`), face attendance (`FaceAttendance`, 500ms scan + 5s cooldown), QR attendance, marks, notes, notices, AI chat, admin dashboard.
- **Visuals**: DarkVeil-style glassmorphism, 3D scenes (`@react-three/*`), Tailwind v4.

---

## Running services individually

Follow the [environment and dependency setup](README.md#local-setup) first. The shell launcher looks for a local `mongod` process. For a hosted database or a custom development environment, use separate terminals to start the four services. Each example starts in the repository root on Linux or macOS.

**Agent service**

```sh
cd backend/agent-py
.venv/bin/python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

**Face service**

```sh
cd face-service
python3 -m venv venv
venv/bin/python -m pip install -r requirements.txt
if [ ! -f .env ]; then venv/bin/python generate_key.py; fi
venv/bin/python app_deepface.py
```

**Express API**

```sh
cd backend
npm ci
npm start
```

**Frontend**

```sh
cd frontend
npm ci
npm run dev
```

## Debugging and health checks

| Symptom | What to check |
| --- | --- |
| Frontend loads but the API fails | Open `http://localhost:5000/api/v1/health`. Check `MONGODB_URI` and `JWT_SECRET` in `backend/.env`. |
| Chat returns a proxy error | Check `http://127.0.0.1:8000/health`. On Windows, start the agent separately from the batch launcher. |
| Agent starts but requests fail | Compare `configured` with `reachable` and check that the selected model is available. The provider probe does not run a chat request. |
| Approval is missing after a restart | Pending approval state is kept in the service process. Check the affected records before repeating the request. |
| Face service is unavailable | Check `http://localhost:5001/health` and the face service environment. Verify `encryption_enabled` before enrollment. |

The shell launcher writes `frontend.log`, `backend.log`, `agent-service.log` and `face-service.log` under `logs/`. Keep logs private because requests can contain personal data.

### Face service troubleshooting
| Symptom | Fix |
|---|---|
| `503 Python face service unavailable` | Start face service; run `curl http://localhost:5001/health` |
| `Only N valid faces detected` | Better lighting, face centered, different angles; ≥5 valid needed |
| `Face not recognized` | Re-register with better photos; relax `FACE_THRESHOLD` (e.g. 0.8) in face-service/.env |
| Wrong student matched | Stricter threshold (e.g. 0.5) + raise `MIN_CONFIDENCE` |
| First request is slow | Allow time for the initial model load and check the face service log. |

---

## Account and data handling

- The [registration controller](backend/src/controllers/auth.controller.js) allows only the first administrator to self-register. The `ALLOW_PUBLIC_REGISTRATION` flag controls non-admin self-registration.
- Configure separate values for `JWT_SECRET` and `AGENT_RELAY_SECRET` in the local environment. Keep keys outside the repository.
- The [face service](face-service/app_deepface.py) uses Fernet when `EMBEDDING_ENCRYPTION_KEY` is configured. It can store plaintext embeddings if the key is missing. Use synthetic records for local exercises.
