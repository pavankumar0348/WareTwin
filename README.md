<div align="center">

<img src="docs/logo.svg" width="110" alt="WareTwin Logo" />

# WareTwin

### AI Autonomous Warehouse Digital Twin

**A Browser-Native 3D Digital Twin for Autonomous Robot Fleets, Intelligent Warehouse Operations, AI-Driven Decisions and What-if Simulations.**

<br/>

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev)
[![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)](https://threejs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://typescriptlang.org)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://sqlite.org)
[![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)](https://openai.com)

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/pavankumar0348)
[![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)](https://git-scm.com)

<br/>

[![CI](https://img.shields.io/github/actions/workflow/status/pavankumar0348/WareTwin/ci.yml?branch=main&label=CI&logo=github)](https://github.com/pavankumar0348/WareTwin/actions)

<br/>

[Project Repository](https://github.com/pavankumar0348/WareTwin) · [Architecture](#-architecture) · [Quick Start](#-quick-start) · [Traditional Chinese](README.zh-TW.md)

</div>

---

## 📊 Project Architecture and Workflow Diagrams

### 1. System Architecture

<img src="docs/images/01-system-architecture.png" width="100%" alt="WareTwin System Architecture" />

### 2. End-to-End Workflow

<img src="docs/images/02-end-to-end-workflow.png" width="100%" alt="WareTwin End-to-End Workflow" />

### 3. Robot Lifecycle and Decision-Making

<img src="docs/images/03-robot-lifecycle.png" width="100%" alt="Robot Lifecycle and Decision-Making" />

### 4. AI Intelligence and Perception Architecture

<img src="docs/images/04-ai-intelligence.png" width="100%" alt="AI Intelligence and Perception Architecture" />

### 5. Project Execution and Data Flow

<img src="docs/images/05-project-execution.png" width="100%" alt="Project Execution and Data Flow" />

---

<div align="center">

<img src="docs/demo.gif" width="90%" alt="WareTwin demonstration showing autonomous mobile robots, warehouse operations and AI features" />

</div>

---

## ✨ What It Does

WareTwin is a real-time **3D digital twin** of a 100 × 70 m warehouse with **20 autonomous mobile robots**, four zones, conveyors, packing stations, chargers and virtual CCTV.

A deterministic simulation engine drives every robot through a full state machine:

- Pick
- Transport
- Deliver
- Low-battery task hand-off
- Obstacle detection and replanning

A Fleet Manager assigns tasks using **explainable scoring**, while an AI layer observes the same warehouse state to explain, perceive and predict operational behaviour.

It runs on a laptop with an integrated GPU — no dedicated RTX GPU, ROS installation or cloud infrastructure is required for local operation.

| Capability | Description |
|---|---|
| 🏭 **3D Digital Twin** | React Three Fiber scene from a single `warehouse_layout.json`: instanced racks, AMRs with live A* paths, zone overlays, virtual CCTV, map, traffic and heatmap views. Quality tiers for integrated GPUs. |
| 🤖 **Robot Fleet Simulation** | Deterministic 100 ms tick engine: FSM, 8-direction A* on a traffic-weighted grid, cell reservation with deadlock breakers, battery model with charger scheduling and conveyor bottlenecks. |
| 🧠 **Explainable Fleet Manager** | Every assignment shows the selected robot's reasons, including distance, battery, workload, congestion and health, as well as why rejected candidates lost. |
| ⚡ **Scenario Injection** | Robot failure, low battery, conveyor stop, human intrusion, traffic congestion, camera outage and demand burst. Each scenario can be reversed. |
| 🔮 **What-if Simulation** | Clone the live twin, inject a scenario, run for 1–10 minutes and compare 12 metrics against a baseline using the same random seed. Supports up to five seeds and event-stream comparison. |
| 💬 **AI Operations Copilot** | Answers questions about warehouse operations using live state and references to robots, tasks and events. LLM integration is optional. |
| 🏢 **Multi-floor and Freight Lifts** | A mezzanine floor with its own racks, zone, cameras and navigation grid. Two freight lifts support reservations, FIFO queues, safety interlocks, platform movement, cooldown, faults and automatic rerouting. |
| 📡 **On-robot Perception** | Each AMR carries a virtual 270° / 4 m LiDAR that detects robots and people, handles line-of-sight occlusion and reports `CLEAR`, `SLOWING` or `STOPPED`. |
| 👁️ **VLM Perception** | Sends a virtual CCTV frame to a vision model and displays detected events, severity, bounding boxes and confidence. |
| 🔌 **Real-time Synchronisation** | FastAPI and WebSocket communication using an initial `FULL` state followed by per-tick `PATCH` updates. The browser can fall back to its built-in TypeScript engine. |
| 📜 **Audit Log and KPI** | Events are persisted to SQLite with filters and CSV/JSON export. Tracks throughput, utilisation, on-time rate, waiting time, congestion and energy. |

## 🚀 Quick Start

**Prerequisites:**

- Node.js 18+
- Python 3.11
- Conda or Python virtual environment
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/pavankumar0348/WareTwin.git
cd WareTwin
```

### 2. Start the Backend

```bash
cd backend

conda create -n waretwin python=3.11 -y
conda activate waretwin

pip install -r requirements-dev.txt

uvicorn app.main:app --reload --port 8000
```

Alternatively, create a virtual environment:

```bash
python -m venv .venv
```

### 3. Start the Frontend

Open a new terminal from the project root:

```bash
cd frontend

npm install
npm run dev
```

The frontend will normally be available at:

`http://localhost:5173`

The backend API runs at:

`http://localhost:8000`

On Windows, `dev.ps1` can start both services.

The top bar displays:

- **BACKEND** — Connected to the Python simulation engine.
- **LOCAL** — Running the built-in TypeScript fallback engine.

Try injecting scenarios from the ⚡ panel to experience warehouse failures and recovery.

## 🧩 AI Modes

The AI layer can run without an API key.

Set `OPENAI_API_KEY` in `backend/.env` to switch from demo mode to live models.

| Component | Demo Mode | Live AI Mode |
|---|---|---|
| Copilot | Rule-based analysis of live warehouse state | `gpt-4o-mini` with structured JSON output and snapshot-grounded citations |
| VLM | Simulated perception using ground-truth data (`sim` tag) | Vision model analysing the actual CCTV frame |
| What-if Recommendation | Template-based recommendations from simulation results | LLM-generated recommendations |

The public demo runs in demo mode to avoid requiring an external API key.

## 🏗 Architecture

<img src="docs/architecture.svg" width="100%" alt="WareTwin Architecture showing browser, React Three Fiber, WebSocket and FastAPI components" />

The **Twin State** is the shared data contract between the frontend and backend:

- Frontend: `frontend/src/schema/twin_state.ts`
- Backend: `backend/app/schema.py`

Both simulation engines are designed to share matching deterministic state and random-number behaviour.

What-if simulations run on the backend by cloning the simulation engine, including its state, runtime and random-number generator.

## 📁 Repository Structure

```text
WareTwin/
│
├── frontend/
│   ├── src/
│   │   ├── schema/
│   │   ├── simulation/
│   │   ├── components/
│   │   └── services/
│   └── README.md
│
├── backend/
│   └── app/
│       ├── sim/
│       ├── ai/
│       └── schema.py
│
├── docs/
│   ├── images/
│   │   ├── 01-system-architecture.png
│   │   ├── 02-end-to-end-workflow.png
│   │   ├── 03-robot-lifecycle.png
│   │   ├── 04-ai-intelligence.png
│   │   └── 05-project-execution.png
│   ├── architecture.svg
│   └── demo.gif
│
├── dev.ps1
└── README.md
```

## 🧪 Tests

### Backend Tests

```bash
cd backend
python -m pytest -q
```

The original project documentation reports 52 backend tests covering areas such as:

- PRNG parity
- A* pathfinding
- 20-minute simulation stress tests
- Deterministic behaviour
- Freight lifts
- Low-battery transitions
- Human intrusion
- Compound failure handling
- WebSocket and REST
- AI and What-if functionality

### Frontend Tests

```bash
cd frontend
npm test
```

The original project documentation reports 32 frontend tests covering the TypeScript simulation engine.

Run the commands above to verify the current results in your local checkout.

## ☁️ Deployment

The frontend is a static application and can be deployed using Vercel or GitHub Pages.

The backend requires a long-running WebSocket-compatible service. It is not designed for serverless deployment.

### Backend Deployment

Supported deployment options include:

- Render
- Fly.io
- Railway
- Cloud Run

Relevant files:

- `backend/render.yaml`
- `backend/Dockerfile`
- `backend/fly.toml`

Configure `TWIN_CORS_ORIGINS` with the frontend domain.

### Frontend Deployment

The frontend can be deployed using Vercel.

1. Import the GitHub repository.
2. Set the Root Directory to `frontend`.
3. Configure the environment variable:

```env
VITE_WS_URL=wss://your-backend-domain.onrender.com/ws
```

Use `wss://` for secure WebSocket connections on HTTPS websites.

The frontend configuration includes `frontend/vercel.json`.

## 🔒 Running It in Public

The hosted demo is designed as a shared simulation. Every visitor sees the same warehouse and can inject the same operational failures.

The backend includes a guard layer in `backend/app/guard.py`.

| Guard | Documented Behaviour |
|---|---|
| Input Limits | Limits apply to task bursts, injections, What-if requests, Copilot questions and VLM frames. |
| Rate Limits | Per-client-IP limits apply to mutations, Copilot, VLM, What-if requests and WebSocket messages. |
| Origin Check | When `TWIN_CORS_ORIGINS` is configured, WebSocket and POST requests must carry an allowed Origin. |
| Body Size | REST and WebSocket requests have configured body-size limits. |
| Health Monitoring | `/api/health` reports unhealthy status if the simulation task stops or fails to advance within the configured interval. |

Additional notes:

- Read operations such as `/api/state` and `/api/health` are not rate-limited by the documented guard configuration.
- `TWIN_RATE_LIMIT=0` disables the limiter for local development.
- The interface is primarily designed for desktop screens.
- Audit history is stored in SQLite and may reset when an ephemeral hosting instance is replaced.

## 📚 Data and Acknowledgements

- The warehouse layout is synthetic and generated by `docs/layout/gen_layout.py`.
- No third-party map or open dataset is used.
- Fonts include [Inter](https://rsms.me/inter/) and [JetBrains Mono](https://www.jetbrains.com/lp/mono/).
- The project uses [Three.js](https://threejs.org), [React Three Fiber](https://docs.pmnd.rs/react-three-fiber), [Drei](https://github.com/pmndrs/drei), [Zustand](https://github.com/pmndrs/zustand), [FastAPI](https://fastapi.tiangolo.com), [Pydantic](https://docs.pydantic.dev) and the [OpenAI Python SDK](https://github.com/openai/openai-python).
- The original WareTwin repository and its original author, **Wayne Chou**, are acknowledged. This repository's maintenance and future modifications are documented separately.

---

## 👨‍💻 Project Maintainer

<div align="center">

### Pavan M. R.

**Software Development | AI Engineering | Full Stack Development**

Repository maintenance, improvements and future modifications will be documented transparently as they are implemented.

<br/>

### Inspiration

*"Dream, dream, dream. Dreams transform into thoughts and thoughts result in action."*

**— Dr. A. P. J. Abdul Kalam**

<br/>

⭐ **If you find this project interesting, consider giving the repository a star!**

<br/>

**WareTwin — Building Smarter Warehouses Through Intelligent Simulation.**

</div>