# 호미에이아이 지원용 보강 계획 (진행 현황)

> 최종 갱신: 2026-10-21 · 상태: **D2까지 완료·push**, D3 대기

개인 프로젝트 arcana를 호미에이아이(Homi AI) Full-Stack Engineer 공고에 맞게 보강한 뒤 이력서·포트폴리오를 작성해 지원한다.
저장소 작업 규칙은 루트 [`CLAUDE.md`](https://github.com/oofy-sotry/arcana/blob/main/CLAUDE.md),
날짜별 세부 기록은 [`docs/progress.md`](https://github.com/oofy-sotry/arcana/blob/main/docs/progress.md)·
[`docs/ai-log.md`](https://github.com/oofy-sotry/arcana/blob/main/docs/ai-log.md)에 있다.

---

## 1. 일정과 진행 상태

| 단계 | 내용 | 상태 |
|---|---|---|
| 준비 | CLAUDE.md 배치, docs/ 기록 파일, pnpm 설치 | ✅ 완료 |
| D1 | README 정리, 오프라인 실행·Windows 빌드 확인 | ✅ 완료 |
| (추가) | 런처 CSP WebSocket 차단 버그 수정 | ✅ 완료 |
| D2 | pnpm workspaces + Turborepo 모노레포 전환 | ✅ 완료 |
| D3 | AI 펫 에이전트 기본 (자연어 → 게임 기능 tool 호출) | ⏳ 대기 — 준비물 필요(5장) |
| D4 | 모델 라우팅 + 컨텍스트 선택 | ⏳ |
| D5 | 비용·지연 기록, 전후 비교 측정 | ⏳ |
| D6 | GitHub Actions 배포 + FastAPI·Redis 큐·AWS·자동 업데이트 (선택 항목도 전부 진행) | ⏳ |
| D7 | README 완성, 데모 GIF, ai-log 정리 | ⏳ |

**하지 않을 것:** 게임 콘텐츠(스토리·몬스터·맵) 추가, 기존 코드 전체 TypeScript 전환.

---

## 2. 결정 사항 (2026-10-21)

| 항목 | 결정 |
|---|---|
| 골드버전 개편([[GOLD_REDESIGN]]) | **중단이 아니라 후순위.** 이 계획을 끝낸 뒤 6-2 두 번째 마을(`town2`)부터 재개 |
| 커밋 단위 | 전역 최소 단위 규칙(함수 하나·기능 하나·한 줄, 배선도 파일당 1커밋) — [[COMMIT_RULES]] |
| 기록 위치 | `docs/progress.md`·`docs/ai-log.md`만 저장소에 둠(면접 근거). 설계 문서는 계속 위키 |
| 파일 이동·삭제 | 모노레포 전환처럼 크게 옮기는 작업은 단계별로 확인 |
| LLM 공급자 | **무료만 사용.** 작은 모델 = Ollama 로컬, 큰 모델 = GitHub Models. 둘 다 OpenAI 호환 API, 공급자 주소·모델 이름은 설정으로만 바꿈 |
| 비용 측정 | 실제 과금이 없으므로 참고 단가표로 환산 비용 계산. 이력서 숫자는 토큰·지연 감소율 위주 |
| 무료 한도 초과 | 429 응답은 재시도 또는 다른 모델로 넘김 |
| LLM 연결 불가 | 에이전트 기능만 비활성화, 게임은 정상 동작 |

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

---

## 4. 진행 중 실수와 정정 (면접 "AI 활용" 질문 근거)

| 실수 | 정정 |
|---|---|
| 서버 이동 커밋을 테스트 2개 실패 상태로 만듦 — 명령을 `;`로 이어 종료 코드를 무시 | push 전이라 커밋을 되돌리고, game-core를 먼저 분리한 뒤 커밋마다 테스트가 통과하는 순서로 다시 쌓음 |
| `git add` 경로 오류인데 커밋이 실행돼 잠금 파일이 빠진 커밋 생성 | 직후 amend로 포함 |
| D1 보고에서 클라이언트 테스트를 128개로 잘못 보고 | 루트 `node --test`가 서버 테스트까지 같이 센 값 — 실제 클라이언트 63개로 정정 |
| 검증용 빌드 출력 폴더를 바꾸자 설치 파일이 942MB | 출력 폴더를 바꾸면 기존 `dist/`의 옛 설치 파일까지 패키징됨 — 원인 확인 후 검증 결과물 삭제 |

교훈: 커밋 명령은 반드시 `&&`로 잇고 테스트 종료 코드를 확인한 뒤에만 커밋한다.

---

## 5. 다음 할 일 — D3 AI 펫 에이전트

**준비물**
1. **Ollama 설치 + 3B급 모델 다운로드(약 2GB)** — 개발 머신은 4코어·RAM 8GB·GPU 없음이라 작은 모델만 현실적. 설치 허락 필요
2. **GitHub 토큰(PAT)** — github.com → Settings → Developer settings → Personal access tokens, `models` 읽기 권한. 채팅에 붙여넣지 말고 환경변수로 설정

**D3 할 일** (계획서 기준)
- 런처 또는 오버레이 말풍선에 펫 대화 입력창
- 에이전트 루프는 main 프로세스, 새 코드는 TypeScript (`packages/shared` 타입 사용)
- tool은 기존 게임 시스템 함수 재사용: 상태 조회, 먹이·아이템 사용, 사냥터 목록, 사냥 시작, 파티 조회 등 5~6개
- 최대 실행 단계 수 제한, tool 입력 검증, 실패 시 펫 말투로 안내
- 응답 스트리밍 → IPC로 renderer 전달
- 완료 기준: "배고파 보이면 밥 주고 레벨 맞는 사냥터 가줘"가 tool 여러 개를 거쳐 실제로 실행됨

**남은 정리 거리**
- `docs/ai-log.md`의 "직접 확인·수정한 것(D1)" 칸 — README 검토 후 사용자가 채울 것
- 루트 `dist/`의 예전 설치 파일(0.1.0~0.2.3)은 그대로 둠. 새 빌드는 `apps/desktop/dist`

---

## 6. 바뀐 경로·명령 (모노레포 이후)

| 용도 | 명령 / 경로 |
|---|---|
| 전체 설치 | `pnpm install` (루트) |
| 클라이언트 실행 | `pnpm --filter desktop start` |
| 서버 실행 | `cd apps/server && JWT_SECRET=<값> pnpm start` (기존 `server/`에서 이동) |
| 서버 DB | `apps/server/data/arcana-server.db` (루트 `data/`에서 이동, 삭제 없음) |
| 전체 테스트 | `pnpm test` |
| Windows 설치 파일 | `apps/desktop`에서 `WINEPREFIX=~/.wine64 WINEDEBUG=-all pnpm exec electron-builder --win --x64` → `apps/desktop/dist` |

---

## 7. 이력서·면접 메모

- arcana는 개인 프로젝트 → "Electron 기반 데스크톱 애플리케이션 개발(개인 프로젝트)"로 표기. 운영 경험은 실무 경력, Electron·AI 에이전트는 arcana로 나눠 보여주기
- 예상 질문: contextIsolation·preload를 쓴 이유 / 투명 오버레이에서 클릭 통과와 펫 클릭 구분 / API 키 위치 / 라우팅 기준과 잘못 라우팅됐을 때 / 컨텍스트를 줄여도 품질이 유지되는지 확인한 방법 / 모노레포와 폴리레포 선택 기준
- D2에서 나온 이야깃거리: 서버가 클라이언트 파일에 숨은 의존을 하고 있던 걸 모노레포 전환 중 발견 → 공용 패키지로 분리, 공유 채널 목록을 테스트로 실제 코드와 묶어 어긋남 방지
