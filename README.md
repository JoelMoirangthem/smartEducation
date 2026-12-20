# SmartEducation

SmartEducation is a school management platform for attendance, coursework, fees, notices and other day-to-day operations. Its chat interface offers a tutor for study questions and an assistant that can work with school records.

## How the assistant works

The assistant has **77 registered tools** across eight [Python modules](backend/agent-py/tools). Each user gets the subset permitted for their role. Use the agent health endpoint to check the registry size in a running instance.

| Example | What happens |
| --- | --- |
| “Show my profile.” | The assistant can retrieve permitted information without an approval prompt. |
| “Show the latest notices.” | The assistant can query the [notice tools](backend/agent-py/tools/communication.py) and summarize the results. |
| “Create a notice about Friday’s science fair.” | For a permitted user, the assistant presents the proposed change for review. The user can approve or reject it. |

The [agent builder](backend/agent-py/core.py) filters tools by role. The [approval policy](backend/agent-py/approval.py) pauses write and destructive operations with a LangGraph interrupt. The [chat interface](frontend/src/components/chat/ChatPage.jsx) renders the [approval card](frontend/src/components/chat/ApprovalCard.jsx) and sends the decision back to the service.

### Provider selection and limits

The [model configuration](backend/agent-py/llm.py) supports AgentRouter, Sarvam and NVIDIA, in that order of preference. The [turn handler](backend/agent-py/service.py) can retry with an alternate provider after certain quota, authentication or stalled-stream errors. It stops switching providers after a non-read tool returns during that run.

**A third attempt is not guaranteed.** If AgentRouter and then Sarvam fail, the selector can return the already-failed AgentRouter. The handler discards it and may end the turn without trying NVIDIA. Check the last tool result before repeating a request that changes data.

## School features

The dashboard covers classes, subjects, attendance, marks, timetables, notices, exams, fees and library operations. Face recognition runs in a separate service. The tutor chat and the school assistant share the FastAPI process and have separate routes.

## Architecture

| Component | Local port | Responsibility |
| --- | ---: | --- |
| [React and Vite](frontend/vite.config.js) | 5173 | Dashboard, chat, approvals and development proxy |
| [Express and Socket.IO](backend/src/server.js) | 5000 | Accounts, academic APIs and real-time events |
| [FastAPI agent service](backend/agent-py/main.py) | 8000 | Tutor chat, role-based tools, streaming and approvals |
| [Flask face service](face-service/app_deepface.py) | 5001 | Face enrollment and recognition for attendance |

The API and agent use MongoDB. In development, Vite sends `/api/v1/agent` and `/api/v1/ai/chat` to FastAPI and other `/api` requests to Express.

## Local setup

Use Node.js 20.19+ on the 20.x line or 22.12 and later, npm, Python 3.12 with `venv`, and a running local MongoDB instance. Start with a disposable database and sample records.

```sh
git clone https://github.com/JoelMoirangthem/smartEducation.git
cd smartEducation
```

### 1. Configure the services

On a fresh checkout, copy [backend/.env.example](backend/.env.example) to `backend/.env`. Keep local configuration files out of version control.

| Setting | Value to supply |
| --- | --- |
| `MONGODB_URI` | A MongoDB connection string with a database name, such as `mongodb://127.0.0.1:27017/smarteducation_demo` |
| `JWT_SECRET` and `AGENT_RELAY_SECRET` | Separate, randomly generated values for authentication and internal events |
| `CORS_ORIGIN` | The frontend origin, normally `http://localhost:5173` |
| `AGENTROUTER_API_KEY`, `SARVAM_API_KEY`, `NVIDIA_API_KEY` | Set at least one for agent requests. Leave unused providers blank. |

See the [agent settings](backend/agent-py/config.py) for model selection, timeouts and approval expiry.

### 2. Install the agent dependencies

The [agent requirements file](backend/agent-py/requirements.txt) covers only part of the imports. Install the additional packages in the same environment. These commands assume Python 3.12. The agent [imports](backend/agent-py/core.py) the Deep Agents profile API, including `HarnessProfile` and `register_harness_profile`.

**Linux or macOS**

```sh
cd backend/agent-py
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt deepagents motor PyJWT slowapi python-dotenv bcrypt openai
.venv/bin/python -m pip check
cd ../..
bash scripts/start-all.sh
```

The [shell launcher](scripts/start-all.sh) checks for a local `mongod` process, starts all four services and writes logs to `logs/`. If you use hosted MongoDB, start the services individually as described in the [technical guide](DOCUMENTATION.md#running-services-individually).

**Windows PowerShell**

The [Windows launcher](scripts/start-all.bat) starts the frontend, Express API and face service. Launch FastAPI separately. Open both terminals in the repository root.

In the first terminal, run the launcher.

```powershell
.\scripts\start-all.bat
```

In the second terminal, prepare and start the agent.

```powershell
cd backend\agent-py
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt deepagents motor PyJWT slowapi python-dotenv bcrypt openai
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -m uvicorn main:app --host 127.0.0.1 --port 8000
```

### 3. Check the installation

Open the local health endpoints for [Express](http://localhost:5000/api/v1/health), [FastAPI](http://127.0.0.1:8000/health) and [Flask](http://localhost:5001/health). In the agent response, check `configured`, `reachable` and `tools` separately. A reachable provider still needs to support the configured model.

1. Open [admin registration](http://localhost:5173/register/admin) to create the first administrator. The [registration controller](backend/src/controllers/auth.controller.js) closes admin self-registration after the first account. `ALLOW_PUBLIC_REGISTRATION` controls other roles.
2. Create a sample academic year and class in the admin dashboard. Open [chat](http://localhost:5173/chat) and select **Agent**.
3. Ask to list notices, then request a test notice. Reject the proposed change and check that no notice was added.

### Local data

The launchers call the [face key generator](face-service/generate_key.py) when `face-service/.env` is missing. Check that `EMBEDDING_ENCRYPTION_KEY` is set before enrolling anyone. Without a key, the face service can store embeddings in plaintext. Keep the key with your private deployment configuration.

## Further reading

- [API, data model, service startup and troubleshooting](DOCUMENTATION.md)
- [Face attendance guide](FACE_ATTENDANCE_GUIDE.md)
- [Design specifications](docs/superpowers/specs/)
