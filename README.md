# 던져봐 (Donjebwa) — AI 여행/데이트 코스 에이전트

> "던지면" 여러 AI 에이전트가 협업·협상해 오늘의 코스를 짜주고, 결과를 노션 '운명 일지'에 자동으로 기록하는 서비스.

단순한 챗봇이 아니라 **장소를 찾는 AI · 동선을 검증하는 AI · 이야기를 만드는 AI** 가 서로 의견을 주고받고 반려·재요청하며 합의해 코스를 완성합니다. 그 과정을 화면에서 실시간으로 볼 수 있습니다.

---

## 핵심 특징

1. **멀티 에이전트 협업** — 역할이 다른 3개 에이전트가 각각 독립 A2A 서버로 떠서 JSON-RPC로 통신
2. **협상(반려 → 재요청 → 합의)** — 한 번에 끝내지 않고 혼잡한 코스를 반려하고 한산한 코스로 다시 합의
3. **실제 도구 연동** — 완성된 코스를 Notion '운명 일지'에 자동 적재
4. **실시간 중계** — 오케스트레이터가 에이전트 간 통신을 SSE로 프론트에 실시간 스트리밍

---

## 두 가지 시나리오

**시나리오 1 — 완전 자동 (무인 큐레이션)**
스케줄러가 주기적으로 지역을 추첨 → 장소·동선·스토리 에이전트가 협업 → 노션에 자동 적재. 사람이 아무것도 누르지 않아도 결과가 쌓인다.

**시나리오 2 — 사용자 입력 (협상)**
지역·시간·동행·취향을 입력 → 동선 에이전트가 혼잡으로 코스를 반려 → 오케스트레이터가 장소 에이전트에 재요청 → 한산한 코스로 통과 → 동행 톤에 맞춘 스토리 생성.

---

## 아키텍처

```
                    ┌─────────────────────────────┐
   프론트(React)  ──┤  FastAPI (app/)  :8000      │
                    │   /api/throw  /api/stream(SSE)│
                    └───────────────┬──────────────┘
                                    │
                    ┌───────────────▼──────────────┐
                    │  Orchestrator                 │
                    │  - 지역 추첨(draw)            │
                    │  - 협상 루프(negotiation)     │
                    │  - 이벤트 중계(events→SSE)    │
                    └───┬───────────┬───────────┬───┘
              A2A(JSON-RPC)     A2A          A2A
                    │           │             │
              ┌─────▼───┐ ┌─────▼─────┐ ┌─────▼────────┐
              │ 장소     │ │ 동선 검증  │ │ 스토리텔러    │
              │ :8001   │ │ :8002     │ │ :8003        │
              │(캐시/API)│ │(혼잡 반려)│ │(Gemini)      │
              └─────────┘ └───────────┘ └──────────────┘
                                    │
                            ┌───────▼────────┐
                            │ Notion 운명일지 │
                            └────────────────┘
```

---

## 기술 스택

| 영역 | 사용 기술 |
|------|-----------|
| 프론트엔드 | React 19, Vite |
| API | FastAPI, SSE (sse-starlette) |
| 에이전트/통신 | Google ADK, A2A 프로토콜 (JSON-RPC) |
| LLM | Gemini (스토리텔러) |
| DB | SQLAlchemy + SQLite |
| 스케줄러 | APScheduler |
| 연동 | Notion API |

---

## 디렉토리 구조

```
donjebwa/
├── backend/
│   ├── app/            FastAPI (라우터·SSE·배선)
│   ├── orchestrator/   흐름 제어 + 추첨 + 협상 + A2A 클라이언트
│   ├── agents/         A2A 에이전트 3종 (place / route / storyteller)
│   ├── core/           설정·DB·모델·로깅
│   ├── integrations/   외부 연동 (Notion 등)
│   ├── scheduler/      시나리오 1 자동 큐레이션
│   └── data/           추첨 지역 풀 + 장소 캐시
└── frontend/           React + Vite UI
```

---

## 설치 & 실행

### 1. 백엔드

```bash
cd donjebwa/backend
cp .env.example .env          # GEMINI_API_KEY, NOTION 토큰 등 채우기
```

#### 방법 A — Docker (권장)

```bash
docker compose up --build     # 8000~8003 컨테이너 4개 기동
```

#### 방법 B — 로컬 (터미널 4개)

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\Activate.ps1
pip install -e .

# 각 터미널에서 venv 활성화 후:
uvicorn agents.place_agent.agent:a2a_app       --port 8001   # 장소
uvicorn agents.route_agent.agent:a2a_app       --port 8002   # 동선
uvicorn agents.storyteller_agent.agent:a2a_app --port 8003   # 스토리텔러
uvicorn app.main:app --reload                  --port 8000   # 메인
```

### 2. 프론트엔드

```bash
cd donjebwa/frontend
npm install
npm run dev
```

---

## API

**코스 요청**

```http
POST http://localhost:8000/api/throw
Content-Type: application/json

{ "region": "성수", "when": "토요일 14시", "companion": "커플", "mood": "조용한 분위기" }
```

**실시간 진행 관찰 (SSE)**

```
GET http://localhost:8000/api/stream
```

> 성수 + 토요일 14시(피크) 입력 시, 첫 추출은 인기 장소 위주라 동선 에이전트가 "혼잡, 가용<3"으로 반려 → 재요청(`avoid_crowded=true`)으로 한산한 코스가 통과되는 협상 과정을 SSE에서 실시간으로 볼 수 있습니다.

---

## 환경 변수

`donjebwa/backend/.env.example` 참고. `.env` 는 비밀 키를 담으므로 커밋되지 않습니다(`.gitignore` 처리됨).
