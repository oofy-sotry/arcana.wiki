# 호미에이아이 지원용 보강 계획 (진행 현황)

> 최종 갱신: 2026-10-23 · 상태: **D5 완료, D6 진행 중(6-1~6-3 완료·push)**, 다음 v0.3.0 태그 릴리스

개인 프로젝트 arcana를 호미에이아이(Homi AI) Full-Stack Engineer 공고에 맞게 보강한 뒤 이력서·포트폴리오를 작성해 지원한다.
저장소 작업 규칙은 루트 [`CLAUDE.md`](https://github.com/oofy-sotry/arcana/blob/main/CLAUDE.md),
날짜별 세부 기록은 [`docs/progress.md`](https://github.com/oofy-sotry/arcana/blob/main/docs/progress.md)·
[`docs/ai-log.md`](https://github.com/oofy-sotry/arcana/blob/main/docs/ai-log.md)에 있다.

---

> **2026-10-24: 계획한 개발 완료(D1~D7 README).** 남은 것은 Windows 실기기 설치·자동 업데이트 확인뿐(사용자가 직접 확인) — 코드·배포 동작에는 영향 없음. 데모 GIF는 넣지 않기로 결정. 다음은 이력서·포트폴리오.

## 1. 일정과 진행 상태

| 단계 | 내용 | 상태 |
|---|---|---|
| 준비 | CLAUDE.md 배치, docs/ 기록 파일, pnpm 설치 | ✅ 완료 |
| D1 | README 정리, 오프라인 실행·Windows 빌드 확인 | ✅ 완료 |
| (추가) | 런처 CSP WebSocket 차단 버그 수정 | ✅ 완료 |
| D2 | pnpm workspaces + Turborepo 모노레포 전환 | ✅ 완료 |
| D3 | AI 펫 에이전트 기본 (자연어 → 게임 기능 tool 호출) | ✅ 완료 (2026-10-23) |
| D4 | 모델 라우팅 + 컨텍스트 선택 | ✅ 완료 (2026-10-23) |
| D5 | 비용·지연 기록, 전후 비교 측정 | ✅ 완료 (2026-10-23) |
| D6 | GitHub Actions 배포 + FastAPI·Redis 큐·자동 업데이트, AWS 대신 ghcr.io + docker compose | 🔄 6-1~6-5 완료 (Windows 실기기 확인 남음) |
| D7 | README 완성, 데모 GIF, ai-log 정리 | ✅ README 완료(10-24), 데모 GIF는 넣지 않기로 결정 |

**하지 않을 것:** 게임 콘텐츠(스토리·몬스터·맵) 추가, 기존 코드 전체 TypeScript 전환.

---

## 2. 결정 사항 (2026-10-21)

| 항목 | 결정 |
|---|---|
| 골드버전 개편([[GOLD_REDESIGN]]) | **중단이 아니라 후순위.** 이 계획을 끝낸 뒤 6-2 두 번째 마을(`town2`)부터 재개 |
| 커밋 단위 | 전역 최소 단위 규칙(함수 하나·기능 하나·한 줄, 배선도 파일당 1커밋) — [[COMMIT_RULES]] |
| 기록 위치 | `docs/progress.md`·`docs/ai-log.md`만 저장소에 둠(면접 근거). 설계 문서는 계속 위키 |
| 파일 이동·삭제 | 모노레포 전환처럼 크게 옮기는 작업은 단계별로 확인 |
| LLM 공급자 | **무료만 사용.** 작은 모델 = Ollama 로컬(`qwen2.5:3b`), 큰 모델 = **Google Gemini API**(`gemini-flash-lite-latest`). 처음엔 GitHub Models였으나 2026-07-30 서비스 종료로 10-23 교체. 둘 다 OpenAI 호환 API, 공급자 주소·모델 이름은 설정으로만 바꿈 |
| 모델 역할 (10-23) | 작은 모델(CPU 3B)은 tool 없는 짧은 대화에만, tool이 필요한 요청은 큰 모델 — 실측 근거는 3장 D3 |
| 응답 표시 (10-23) | 런처 도우미 탭에서 토큰 스트리밍 |
| 작은 모델 지연 (10-23) | VM에 AVX/AVX2가 노출되지 않아 느림 — VM 설정은 그대로 두고 한계로 기록, 잡담 모델 시간 초과 20초 뒤 큰 모델로 |
| 비용 측정 | 실제 과금이 없으므로 참고 단가표로 환산 비용 계산. 이력서 숫자는 토큰·지연 감소율 위주 |
| 무료 한도 초과 | 429 응답은 재시도 또는 다른 모델로 넘김 |
| LLM 연결 불가 | 에이전트 기능만 비활성화, 게임은 정상 동작 |
| 서버 배포 (10-23) | **AWS 안 씀** — 2025-07 이후 새 계정은 크레딧 $100~200·6개월 무료 플랜이라 무료 원칙과 안 맞음. 서버·FastAPI·Redis 이미지를 ghcr.io(무료)에 올리고 VM에서 docker compose |
| 첫 자동 릴리스 (10-23) | 자동 업데이트를 넣은 뒤 `win-client-v0.3.0`, 이어서 `0.3.1`로 업데이트 실제 확인 |

---

## 3. 완료한 작업

### D1 — README 정리, 빌드 확인
- README 소개의 다른 작품 이름 삭제 → "몬스터 육성·수집 장르의 오리지널 세계관"
- 현재 상태 표를 10-21 기준(v0.2.3)으로 갱신 — 골드 개편 진행, 캐릭터 스프라이트 130장
- **기술 구조 섹션 신설**: 프로세스 구조 그림, 보안 설정(contextIsolation·preload·CSP), IPC 설계, 오버레이 클릭 통과, 서버 구성, 실행·테스트·빌드
- 오프라인 실행 확인: 서버 없이 시작 화면 → 소환사 생성 → 월드맵까지 에러 없음 (헤드리스 Electron 하네스) — 오프라인 모드 별도 구현 불필요
- Windows 설치 파일 크로스빌드 성공 (wine)

### 버그 수정 — 실시간 PvP·파티 사냥이 연결되지 않던 문제
- 원인: 런처 `index.html`의 CSP가 `default-src 'self'`뿐이라, `RealtimeSocket`이 여는 WebSocket(`ws://서버:4000`)이 `connect-src` 위반으로 차단됨
- 수정: `connect-src 'self' ws: wss:` 추가 (`159f1e0`), 회귀 테스트 `test/csp.test.js` (`c871981`)
- 확인: 실제 Electron 창에서 임시 WebSocket 서버에 연결 `OPEN`
- 실행해야만 잡히는 버그 6번째 사례 ([[NEXT_STEPS]]의 실기기 검증 교훈과 같은 종류)

### D2 — 모노레포 전환

```
arcana/
├── apps/desktop          Electron 클라이언트 (패키지 이름 desktop)
├── apps/server           Express + ws 온라인 서버 (패키지 이름 server)
├── packages/game-core    JS — 속성 상성 · 데미지 공식 · 몬스터 데이터 (클라이언트·서버 공용)
├── packages/shared       TypeScript — IPC 채널 이름 93개 · Pet 등 공용 타입
├── pnpm-workspace.yaml
└── turbo.json
```

- **npm → pnpm 12**: `pnpm import`로 기존 잠금 파일의 버전을 그대로 옮김. 서버 직접 의존성(express 4.22.2, ws 8.21.0)도 기존 버전으로 고정
- **game-core 분리**: 서버가 `../../src/game/utils/formula`, `../../src/game/data/monsters`를 상대 경로로 직접 불러오고 있었음 → 폴더를 옮기면 깨지고 서버만 따로 배포할 수도 없음. 공용 로직 3개 파일을 `@arcana/game-core`로 옮김
- **shared(TS)**: 채널 목록은 `apps/desktop/test/ipcChannels.test.js`가 `ipcRouter.js`·`preload.js`의 실제 채널과 비교 → 코드와 목록이 어긋나면 테스트 실패
- **Turborepo**: `pnpm test` = `turbo run test` (shared `tsc` 빌드 먼저 → 패키지별 테스트)
- **패키징 호환 유지**: 패키지 이름이 `desktop`으로 바뀌어도 설치 파일 안 이름은 기존 `arcana`로 유지(`build.extraMetadata`) → 기존 설치·세이브와 충돌 없음. `test/`·`.turbo`는 설치 파일에서 제외
- push: `421398c..a67187b` (56커밋)

**테스트 (전부 통과, 종료 코드 0)**

| 패키지 | 테스트 수 |
|---|---|
| desktop | 64 |
| server | 65 |
| game-core | 5 |
| shared | 2 |

### D3 — AI 펫 에이전트

```
renderer (런처 도우미 탭, AgentPanel)
   │  window.arcana.agent.chat({ message, onToken, onToolCall })   ← preload가 requestId로 이벤트를 걸러 콜백 호출
   ▼  invoke agent:chat  /  이벤트 agent:token · agent:tool (main → renderer)
main  ipcRouter → agentService (@arcana/agent, TS)
   │  설정(agent.default.json + userData/agent.json) · 키(GEMINI_API_KEY 또는 agent-secrets.json)
   │  runAgent: 단계 상한 6, tool 인자 실행 전 검증
   ▼  petTools 6개 → agentGameApi.js → 기존 게임 시스템(PetSystem·ItemSystem·HuntingSystem·PartySystem)
OpenAI 호환 Chat Completions (SSE 스트리밍) → Gemini / Ollama
```

- **`packages/agent`(TypeScript)**: 설정 분리, OpenAI 호환 스트리밍 클라이언트, tool 인자 검증(JSON·필수·타입·enum·알 수 없는 필드), 에이전트 루프, 펫 tool 6개(펫 상태·가방·아이템 사용·사냥터·자동 사냥·파티), 서비스(연결 확인·꺼짐 상태·입력 500자 검증·429 구분)
- **게임 상태는 tool이 직접 바꾸지 않음**: `agentGameApi.js`가 기존 시스템 함수만 호출(아이템 사용은 기존 `item:use` 핸들러와 같은 순서)
- **비활성 처리**: 키 없음·공급자 연결 불가·설정 파일 깨짐 → 에이전트만 꺼지고 게임 정상 (실기기 3경우 확인)
- **보안**: 키는 main에서만 읽음, renderer에 `ipcRenderer` 미노출, 모델 출력은 `textContent`로만 표시, 실행 후 로그·저장 파일 182개에서 키 없음 확인
- **IPC 목록**: shared에 main→renderer 이벤트 목록(`IPC_EVENT_CHANNELS`) 추가, 테스트가 `sender.send`·`ipcRenderer.on` 실제 코드와 비교

**완료 기준 실측** — 배고픔 15·사료 3개인 펫에게 "배고파 보이면 밥 주고 레벨 맞는 사냥터 가줘"

| 항목 | 결과 |
|---|---|
| tool 호출 | 펫 상태 확인 → 가방 확인 → 아이템 사용 → 사냥터 찾기 → 자동 사냥 (5번, 6단계) |
| 실제 게임 상태 | 배고픔 15→55, 사료 3→2, 에너지 100→40 (2전 1승 1패) |
| 토큰 · 첫 토큰 | 4822 / 124 · 0.7초 (Gemini) |

**작은 모델 실측** (같은 "먹을 거 있으면 줘" 시나리오, VM CPU 4코어·GPU 없음)

| 모델 | 걸린 시간 | 결과 |
|---|---|---|
| Gemini `gemini-flash-lite-latest` | 수 초 | tool 3번으로 사과 사용까지 완료 |
| Ollama `qwen2.5:3b` | **21분 21초** (첫 토큰 7분 23초) | tool 1번 후 "먹이를 주면 좋아요"라고 설명만 하고 끝 |

→ 작은 모델은 tool 없는 짧은 대화 전용으로 결정 (D4 라우팅 근거)

**실제 호출로만 드러난 버그** (가짜 응답 테스트로는 못 잡음 — 둘 다 회귀 테스트 추가)
- Gemini 스트리밍은 tool 호출 조각에 `index`가 없음 → tool 호출이 통째로 사라짐
- Gemini는 tool 호출에 붙여 준 `thought_signature`를 다음 요청에 되돌려 보내지 않으면 400

**테스트 (전부 통과, 종료 코드 0)**: desktop 76, server 65, game-core 5, shared 2, agent 56

### D4 — 모델 라우팅 + 컨텍스트 선택

| 부분 | 방식 |
|---|---|
| 라우팅 (`router.ts`) | 설정(`routing.tools`)의 tool별 키워드·의존 tool 규칙. tool이 필요 없으면 잡담 모델(Ollama), 필요하면 큰 모델(Gemini)에 **고른 tool만** |
| 컨텍스트 선택 (`context.ts`) | 잡담 = 펫 이름·레벨 / tool = 펫 상태 수치 / 아이템 tool이면 가방 요약. 펫 tool의 `run()`을 재사용해 tool 결과와 같은 기준 |
| 대화 요약 (`memory.ts`) | 최근 4턴 원문, 오래된 턴은 규칙 기반 한 줄 요약 (LLM 요약은 작은 모델은 느리고 큰 모델은 한도를 써서 제외) |
| 잘못 라우팅 | 잡담 모델이 `NEED_TOOLS`로 답하거나 시간 초과(20초)·오류면 tool 전체를 주고 큰 모델로. 큰 모델 429는 한 번 재시도 |
| 로그 | 요청마다 `[agent] ok route=tools model=… tools=… context=133자(pets+inventory) history=1턴 tokens=3380/111 steps=4 …` (메시지 원문 없음) |

**고정 요청 세트 20개** (`packages/agent/test/fixtures/requests.json`, `pnpm --filter @arcana/agent route-report`)
- 라우팅 일치 20/20 (잡담 8 → Ollama, tool 12 → Gemini)
- 프롬프트에 넣는 상태+tool 설명: 전부 넣을 때 2094자 → 평균 637자 (**-70%**, 글자 수 기준)

**실모델 — 완료 기준 문장**

| | D3 (전부 넣음) | D4 (라우팅+컨텍스트) |
|---|---|---|
| 단계 / tool 호출 | 6 (상한과 같음) / 5 | **4 / 3** |
| 입력 토큰 | 4822 | **3380 (-30%)** |

상태를 미리 넣어 펫·가방 조회 단계가 빠짐 → D3에서 걱정한 단계 상한 문제 해소

**발견한 것**
- "오늘 기분 어때?"가 키워드 "기분" 때문에 큰 모델로 감 — 큰 쪽으로의 오분류라 답은 정상
- 작은 모델이 소문자 `need_tools`로 답함 → 화면에 그대로 나올 뻔, 대소문자 무시로 수정. "고마워!"에도 NEED_TOOLS → 프롬프트 보강
- 작은 모델 지연: 캐시가 맞으면 첫 토큰 0.5초, 캐시 없는 138토큰 입력은 35초. VirtualBox VM `/proc/cpuinfo`에 sse4_2까지만 보이고 AVX/AVX2 없음(호스트 i7-1165G7은 지원) — CPU 추론이 느린 원인으로 추정

**테스트 (전부 통과)**: desktop 77, server 65, game-core 5, shared 2, agent 88

### D5 — 비용·지연 기록 + 3조건 비교 측정

| 부분 | 방식 |
|---|---|
| 환산 비용 (`pricing.ts`) | 설정 `pricing`의 참고 단가표 — large=Gemini Flash-Lite 유료 단가(입력 $0.25·출력 $1.5 / 100만 토큰), small(로컬)=0. 단가 없으면 null |
| 요청 기록 | `requestRecord.ts`가 결과를 한 줄로(메시지 원문 제외) → desktop DB `018_agent_requests`: 모델·입력/출력 토큰·첫 토큰·전체 시간·환산 비용·tool 수·성공 |
| 통계 | IPC `agent:stats` → 런처 도우미 탭 📊: 전체·실패·누적 환산 비용, 모델별 호출 수·평균 지연·토큰·비용 |
| 비교 측정 | `strategy` 옵션(full·routing·routing+context, 기본은 기존 동작) + `pnpm --filter @arcana/agent benchmark` — 요청마다 게임 상태 새로 만들고 기록 없이 실행, 호출 간격 대기 시간은 지연에서 뺌 |

**3조건 비교** (요청 20개 × 3조건, 원본 [`packages/agent/bench/2026-10-23-same-model.json`](https://github.com/oofy-sotry/arcana/blob/main/packages/agent/bench/2026-10-23-same-model.json))
— 잡담·tool 모두 **같은 모델(Gemini)** 로 재서 라우팅·컨텍스트 선택만의 효과를 분리

| 조건 | 성공 | 평균 입력 토큰 | 환산 비용 합 | 전체 시간 중앙값 | 단계 상한 도달 | 기대 행동 실행 |
|---|---|---|---|---|---|---|
| ① 큰 모델 + 상태 전부 | 20/20 | 1188 | $0.00721 | 2.00초 | 0 | 5/5 |
| ② 라우팅만 | 20/20 | 726 (-39%) | $0.00496 (-31%) | 1.45초 | 0 | 5/5 |
| ③ 라우팅 + 컨텍스트 선택 | 20/20 | 628 (**-47%**) | $0.00458 (**-37%**) | 1.80초 | 0 | 5/5 |

- 품질 유지: 평균 tool 호출 0.65로 세 조건 같음, 실행형 요청 5개 모두 기대 행동(사료·물약 사용, 자동 사냥) 실행, 429 재시도 0
- 지연은 중앙값: 평균으로는 ③이 3.10초로 높은데, 한 건(19.3초, 첫 토큰 0.77초·재시도 없음)이 공급자 쪽 지연으로 튄 영향
- 잡담을 Ollama로 재지 않은 이유: 이 VM에서 첫 토큰 수십 초(D4) → 지연 비교가 모델 차이로 흐려짐. 참고 계산: 잡담 8건을 비용 0으로 치면 ② -44%, ③ -47%
- 실제 호출로 또 하나 드러난 Gemini 호환 버그: 병렬 tool 호출이 청크마다 `index` 없이 따로 와서 한 호출로 합쳐짐 → `id`로 구분 (회귀 테스트 추가)

**테스트 (전부 통과)**: desktop 83, server 65, game-core 5, shared 2, agent 106

### D6 — 배포 자동화 (진행 중)

| 단계 | 내용 | 상태 |
|---|---|---|
| 6-1 CI | `ci.yml`: push·PR마다 `pnpm test` (GitHub에서도 테스트 수 로컬과 같음) | ✅ |
| 6-2 릴리스 | `release.yml`: 태그 `win-client-v<버전>` → 버전 일치 확인 → 테스트 → Windows 러너 빌드 → Releases 업로드 (수동 실행은 아티팩트만) | ✅ v0.3.0 릴리스(10-24, exe 117MB·blockmap·latest.yml) |
| 6-3 자동 업데이트 | `electron-updater` + `src/main/updater.js`(테스트 6개), publish=GitHub, `latest.yml` 업로드, 앱 0.3.0 | ✅ (실기기 확인 전) |
| 6-4 게이트웨이·큐 | `apps/gateway`(FastAPI): OpenAI 호환 LLM 게이트웨이 + Redis 큐 대화 요약 워커, desktop은 설정으로 켬(기본 꺼짐) | ✅ (10-24) |
| 6-5 이미지·compose | 서버·게이트웨이 이미지 → `images.yml`(빌드 → compose 스모크 → ghcr.io push), `compose.yaml`로 server·gateway·worker·redis | ✅ (10-24) |

**CI로만 드러난 문제**
- 설치 파일에 agent TS 원본이 들어가던 것: electron-builder는 `node_modules` 밖 워크스페이스 패키지를 저장소 루트 기준(`packages/agent/...`)으로 매칭 → 소스를 읽고 패턴 수정
- Windows 러너에서 `pnpm.CMD`를 거치며 cmd가 turbo 필터 `desktop^...`의 `^`를 지워 desktop까지 빌드(빌드 두 번) → 그 단계만 bash
- 설치 파일 이름의 공백이 GitHub 업로드 때 점으로 바뀌어 `latest.yml`과 어긋남 → `Arcana-Setup-<버전>.exe`로 고정

**테스트 (전부 통과)**: desktop 89, server 65, game-core 5, shared 2, agent 106

#### 6-4 FastAPI 게이트웨이 + Redis 큐 요약 워커 (10-24)

**구조 결정(사용자)**: 게임 상태와 tool은 desktop 로컬 DB에 있어서, 서버가 에이전트 루프를 돌리면 tool을 부를 때마다 desktop과 왕복해야 함 → 에이전트 루프는 main에 그대로 두고 FastAPI는 **LLM 게이트웨이**로. 큐 작업은 D4에서 응답 지연·무료 한도 때문에 뺐던 **LLM 대화 요약**.

```
desktop main (에이전트 루프·tool) ──OpenAI 호환──▶ gateway(FastAPI) ──▶ Gemini / Ollama
        │  밀려난 대화 턴                              │ 공급자 키는 서버 환경변수에만
        └──POST /v1/jobs/summary──▶ Redis 대기 목록 ──BLMOVE──▶ 워커 ──▶ Gemini
           GET /v1/jobs/:id ◀── 결과(TTL 1시간, 입력 대화는 삭제)
```

- 게이트웨이: `/v1/chat/completions`(SSE 그대로 전달), `/v1/models`, 게이트웨이 토큰 인증(desktop은 Gemini 키 대신 이 토큰만), 요청마다 JSON 로그 한 줄(모델·토큰·첫 토큰·전체 시간·상태, 원문 없음), 429 등 공급자 상태 그대로 → desktop의 기존 재시도·폴백이 그대로 동작
- 큐: 워커가 `BLMOVE`로 대기 → 처리 중 목록으로 옮겨 가져가 처리 도중 죽어도 job이 남음. Redis가 없으면 job API만 503, 채팅 프록시는 그대로
- desktop: `summary.enabled`(기본 꺼짐)일 때만. 응답은 job을 기다리지 않고, 결과가 오기 전·실패·60초 초과면 규칙 요약 유지. 한 번에 job 하나
- 실측(에이전트 → 게이트웨이 → Gemini, 큐 → 워커): 4턴 대화에서 밀려난 1턴을 워커가 3.0초에 요약 → 4번째 요청에 `history=3턴(요약0+LLM)`, 이름·사료 준 일을 기억. **게이트웨이가 더하는 첫 토큰 지연 약 20~30ms**(클라이언트 3498ms / 게이트웨이 3472ms). 로그에 키·토큰 없음
- 실행으로만 드러난 문제: redis-py 8 소켓 읽기 기본 시간 초과(5초)가 워커 `BLMOVE` 대기(5초)와 같아 빈 큐에서 워커가 죽음(fakeredis 테스트로는 안 잡힘) / 요약이 대화에 없는 "사냥 준비 중"을 지어냄 → 추측 금지 지시 / CI에서 스크립트 이름 `setup`이 pnpm 자체 명령 `pnpm setup`과 겹침 → `venv`로
- 못 한 것: 게이트웨이 경유 Ollama 실호출(목록에는 나옴, VM이 느려 생략)

**테스트 (전부 통과, CI 같음)**: desktop 89, server 65, game-core 5, shared 2, agent 130, gateway 72

#### 6-5 Docker 이미지 → ghcr.io + docker compose (10-24)

- 이미지: `arcana-server`(Node 24 slim, `pnpm install --filter server...`로 서버+game-core 운영 의존성만, 361MB), `arcana-gateway`(Python 3.12 slim, 게이트웨이·워커 공용, 212MB). 둘 다 root가 아닌 사용자, 헬스체크
- `compose.yaml`: server `:4000`, gateway 기본 `127.0.0.1:8000`(공급자 키를 들고 있어서 외부 노출은 `GATEWAY_BIND`로 직접), worker, redis(포트 안 엶·디스크 저장 안 함 — job 결과는 TTL 1시간뿐). 비밀값은 `.env`, 없으면 시작 거부
- `deploy/smoke.sh`(먼저 작성): 서버 health → 게이트웨이 큐 → 토큰 없으면 401 → 요약 job을 워커가 끝내는지. Gemini 키 없는 CI에서도 돌도록 `failed`로 끝나도 통과
- `images.yml`: compose로 빌드·기동 → 스모크 → main이면 **검사한 그 이미지**를 `latest`·`sha-<7자리>`로 push. 공개 저장소라 로그인 없이 pull 됨(빈 Docker 설정으로 확인)
- VM 확인: ghcr.io의 `sha-2c353ad`를 pull해 네 서비스 healthy·스모크 통과(요약 done), 데스크톱 에이전트 → 컨테이너 게이트웨이로 LLM 요약까지
- 발견: `.dockerignore`의 `*.log`는 루트만 뜻해 `server.log`가 이미지에 들어감 / 워커 healthcheck `disable`이 CI 러너 compose의 `up --wait`에서만 실패
- 한계: 컨테이너에서 호스트 Ollama에 안 닿음(Ollama가 127.0.0.1에만 열림, `OLLAMA_HOST=0.0.0.0` 필요)

#### 검토 수정 + 운영 전환 (10-24)

검토로 찾아 고친 것 (전부 테스트 먼저):

| # | 문제 | 수정 |
|---|---|---|
| 1 | 공급자 응답 헤더를 거의 다 넘겨 Google `set-cookie`가 클라이언트로 가고 `date`·`server` 중복 (실제 응답으로 확인) | `content-type`·`retry-after`만 |
| 2 | 요약 job API에 본문 크기 상한 없음 | 대화 API와 같은 256KB |
| 3 | 워커가 처리 도중 죽으면 그 job을 다시 처리할 방법 없음 | 워커 시작 때 `requeue_processing` — `docker kill` 실험으로 `requeued: 1` → done 확인 |
| 4 | 요약 모델 키가 없어도 키 없이 호출 | 호출 없이 실패 |
| 5 | 데스크톱·게이트웨이 턴 상한이 우연히 같아서만 동작 | 게이트웨이가 최근 턴만 사용 |
| 6 | 요약이 계속 실패하면 대화마다 job 재전송 | 실패 뒤 60초 쉼(`failureBackoffMs`) |
| 7 | 이미지 CI 동시 실행 시 `latest`가 오래된 이미지로 덮일 수 있음 | `concurrency` |

운영 전환(사용자 결정): 기존 서버 DB는 **계정 0개**(테이블만)라 지킬 데이터가 없었고, 예전 서버는 코드 기본 JWT_SECRET(공개)으로 떠 있었음 → 새 랜덤 값으로 `.env`(권한 600) 생성, ghcr.io `latest`(`sha-23fda3b`)로 상시 운영. 네 서비스 healthy·스모크 통과, `10.0.2.15:4000` 응답(VirtualBox 포워딩 그대로), 게이트웨이는 바깥 주소에서 응답 없음. Windows 클라이언트의 게이트웨이 사용·게이트웨이 경유 Ollama는 나중으로.

**테스트 (전부 통과, CI 같음)**: desktop 89, server 65, game-core 5, shared 2, agent 132, gateway 80

---

## 4. 진행 중 실수와 정정 (면접 "AI 활용" 질문 근거)

| 실수 | 정정 |
|---|---|
| 서버 이동 커밋을 테스트 2개 실패 상태로 만듦 — 명령을 `;`로 이어 종료 코드를 무시 | push 전이라 커밋을 되돌리고, game-core를 먼저 분리한 뒤 커밋마다 테스트가 통과하는 순서로 다시 쌓음 |
| `git add` 경로 오류인데 커밋이 실행돼 잠금 파일이 빠진 커밋 생성 | 직후 amend로 포함 |
| D1 보고에서 클라이언트 테스트를 128개로 잘못 보고 | 루트 `node --test`가 서버 테스트까지 같이 센 값 — 실제 클라이언트 63개로 정정 |
| 검증용 빌드 출력 폴더를 바꾸자 설치 파일이 942MB | 출력 폴더를 바꾸면 기존 `dist/`의 옛 설치 파일까지 패키징됨 — 원인 확인 후 검증 결과물 삭제 |

| (D3) 이미 종료된 GitHub Models를 큰 모델로 안내해 토큰 발급까지 하게 함 | 종료된 주소는 모든 요청에 `200 OK` 본문 `OK`만 돌려줘 성공처럼 보였음. 토큰 없는 요청과 응답 헤더를 비교해 이상을 찾고 종료 공지 확인 → 사용자의 기존 Gemini 키로 교체, 쓰지 않는 토큰은 삭제 |
| (D5) 측정 시간을 줄이려고 사용자 설정 덮어쓰기(잡담 모델을 Gemini로)를 만들고 기록하지 않음 | 결과의 모델 이름을 보고 발견해 알림 → 같은 모델 비교로 명시해 기록, 측정 뒤 삭제 |
| (D5) 평균 지연만 내는 스크립트라 한 건의 공급자 지연(19초)이 결과를 뒤집어 보이게 함 | 원본 결과에서 중앙값을 따로 계산해 기록 |
| (D6) 릴리스 로그의 "packaging" 두 줄을 로그 형식 탓으로 넘김 | 실제로는 빌드가 두 번 돌던 것 — publish 설정 뒤 실패로 드러나 원인(cmd의 `^` 처리) 수정 |
| (D6) wine 실행 실패를 wine-Electron 비호환으로 단정 | VM에 X 서버가 없음을 확인하고 정정, 실행 확인은 Windows 호스트에서 |
| (D3) 도우미 탭 첫 화면에서 마크다운 `**`가 그대로 보이고, 꺼진 버튼이 눌리는 것처럼 보임 | 테스트는 통과했지만 스크린샷으로 발견 → 시스템 프롬프트에 평문 지시, 꺼진 버튼 흐리게 |
| (6-4) 워커 대기 시간을 redis-py 8 기본 소켓 시간 초과와 같은 5초로 둠 | 실제 Redis로 띄우자 빈 큐에서 워커가 죽어 발견 → 회귀 테스트 후 소켓 시간 초과를 대기+5초로, 루프는 RedisError 전체에 버팀 |
| (6-4) 스트림을 `aiter_raw`로 넘기면서 `content-encoding`을 빼 압축 응답이 깨질 수 있었음 | 테스트 실패 원인을 보다가 발견 → `aiter_bytes` |
| (6-4) 스크립트 이름을 `setup`으로 지어 CI에서 pnpm 자체 명령이 실행됨(로컬은 `pnpm run setup`이라 안 드러남) | CI 실패 로그로 발견 → `venv`로 바꾸고 `run`을 붙여 호출 |
| (6-5) `.dockerignore`를 `.gitignore`처럼 써서 하위 폴더 `server.log`가 이미지에 들어감 | 이미지 안을 직접 열어 보고 발견 → `**/` 패턴 |
| (6-5) 워커 healthcheck를 `disable`로 둠 — 로컬 compose는 통과 | CI 러너 compose가 `up --wait`에서 실패 → Redis ping 헬스체크 |
| (검토) 응답 헤더를 "막을 것만 빼는" 방식으로 넘겨 Google 쿠키까지 전달 | 실제 응답을 찍어 보고 발견 → 넘길 것만 고르는 방식 |
| (검토) 처리 중 목록만 두고 다시 처리하는 코드 없이 "죽어도 job이 남는다"고 문서화 | `requeue_processing` 추가, 강제 종료 실험으로 확인 |

교훈: 커밋 명령은 반드시 `&&`로 잇고 테스트 종료 코드를 확인한 뒤에만 커밋한다.
외부 API는 "응답이 왔다"가 아니라 "기대한 형식인지"까지 확인한다. 화면은 스크린샷으로 직접 본다.

---

## 5. 다음 할 일 — D6 이어서

- ~~`win-client-v0.3.0` 태그 push → Releases 확인~~ (10-24 완료) → **Windows에서 설치·실행 (D6 완료 기준)** → `0.3.1`로 자동 업데이트 확인
- 나중에: Windows 클라이언트가 게이트웨이 쓰기(`GATEWAY_BIND=0.0.0.0`, VirtualBox 포워딩 8000, 클라이언트 `agent.json`) / 게이트웨이 경유 Ollama(`OLLAMA_HOST=0.0.0.0`, sudo)
- D7 완료: 데모 GIF는 넣지 않기로 결정(사용자). README는 완료(한눈에 보기·구조 그림·에이전트 설계·D5 측정 표·게이트웨이·배포·CI/CD·트러블슈팅 11건·한계)
- (선택) VM에 AVX2를 노출하면 작은 모델 재측정 (잡담 Ollama 포함 비교)

**사용자가 직접 할 일** (저장소 `docs/progress.md`에도 같은 목록)
1. Windows 호스트에서 v0.3.0 설치·실행 확인 → 결과 알려주기 (잘 되면 0.3.1 릴리스로 자동 업데이트 확인)
2. GitHub에서 D3 준비 때 발급한 PAT(GitHub Models용) 폐기 — 했는지 아직 확인 안 됨
3. `docs/ai-log.md` "직접 확인·수정한 것(D1)" 칸 채우기 — README 검토 후
4. (선택) 루트 `dist/`의 예전 설치 파일(0.1.0~0.2.3), Releases의 옛 `win-client-v0.1.0`·`win-client-friends-v0.1.0` 정리 여부. 새 빌드는 `apps/desktop/dist`
5. (나중에) Windows 클라이언트에서 게이트웨이 쓰기 → VirtualBox 포트 포워딩 8000 추가, 게이트웨이 경유 Ollama → `OLLAMA_HOST=0.0.0.0`(sudo)

---

## 6. 바뀐 경로·명령 (모노레포 이후)

| 용도 | 명령 / 경로 |
|---|---|
| 전체 설치 | `pnpm install` (루트) |
| 클라이언트 실행 | `pnpm --filter desktop start` |
| 서버 실행 | `cd apps/server && JWT_SECRET=<값> pnpm start` (기존 `server/`에서 이동) |
| 서버 DB | `apps/server/data/arcana-server.db` (루트 `data/`에서 이동, 삭제 없음) |
| 전체 테스트 | `pnpm test` |
| AI 에이전트 키 | 환경변수 `GEMINI_API_KEY` 또는 `~/.config/arcana/agent-secrets.json`의 `geminiKey` (권한 600). 모델·공급자 바꾸기는 `~/.config/arcana/agent.json` |
| 게이트웨이 | 처음 한 번 `pnpm --filter gateway run venv`, 실행 `pnpm --filter gateway start` / `pnpm --filter gateway worker` (환경변수 `ARCANA_GATEWAY_TOKEN`·`GEMINI_API_KEY`·`REDIS_URL`; 이 VM의 6379는 다른 프로젝트 Redis라 개발용은 6380 컨테이너 `arcana-redis-dev`). desktop에서 쓰려면 `agent.json`에 `summary.enabled`, 큰 모델 공급자 `gateway`, 비밀 파일 `gatewayToken` |
| 배포 (compose) | `cp .env.example .env`(값 채우기) → `docker compose pull && docker compose up -d` → `ARCANA_GATEWAY_TOKEN=<토큰> deploy/smoke.sh`. 이미지 `ghcr.io/oofy-sotry/arcana-{server,gateway}:latest`·`sha-<7자리>` |
| Windows 설치 파일 | `apps/desktop`에서 `WINEPREFIX=~/.wine64 WINEDEBUG=-all pnpm exec electron-builder --win --x64` → `apps/desktop/dist` |

---

## 7. 이력서·면접 메모

- arcana는 개인 프로젝트 → "Electron 기반 데스크톱 애플리케이션 개발(개인 프로젝트)"로 표기. 운영 경험은 실무 경력, Electron·AI 에이전트는 arcana로 나눠 보여주기
- 예상 질문: contextIsolation·preload를 쓴 이유 / 투명 오버레이에서 클릭 통과와 펫 클릭 구분 / API 키 위치 / 라우팅 기준과 잘못 라우팅됐을 때 / 컨텍스트를 줄여도 품질이 유지되는지 확인한 방법 / 모노레포와 폴리레포 선택 기준
- 6-5 이야깃거리: 스모크 검사를 먼저 쓰고 CI에서 검사한 이미지를 그대로 push, 키 없는 CI에서도 큐·워커 경로를 검사하도록 failed도 통과로 둔 설계, 키를 든 게이트웨이를 기본 127.0.0.1로 둔 이유
- 6-4 이야깃거리: 게임 상태가 클라이언트에 있어 "에이전트 서버 분리" 대신 게이트웨이로 둔 이유(tool 왕복), 응답 경로에서 뺐던 LLM 요약을 큐로 옮겨 지연 0으로 되살린 것, BLMOVE로 처리 중 목록을 둔 이유, 게이트웨이 오버헤드를 클라이언트·서버 첫 토큰 차이로 잰 방법
- D5 이야깃거리: 같은 모델로 조건을 고정해 라우팅·컨텍스트 효과만 분리한 측정 설계, 품질을 "기대 행동 실행"으로 함께 확인, 평균이 아닌 중앙값을 쓴 이유
- D4 이야깃거리: 상태를 미리 넣는 컨텍스트 선택이 토큰만이 아니라 단계 수(6→4)도 줄인 것, 작은 모델 지연의 원인을 캐시 유무 비교와 CPU 기능 확인으로 좁힌 과정, 오분류를 큰 모델 쪽으로 두는 설계
- D3 이야깃거리: 종료된 API가 `200 OK`를 돌려줘 성공처럼 보였던 일, 가짜 응답 테스트로는 안 잡히던 Gemini 호환 버그 2건, 작은 모델 21분 실측으로 라우팅 기준을 정한 과정
- D2에서 나온 이야깃거리: 서버가 클라이언트 파일에 숨은 의존을 하고 있던 걸 모노레포 전환 중 발견 → 공용 패키지로 분리, 공유 채널 목록을 테스트로 실제 코드와 묶어 어긋남 방지
