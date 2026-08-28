# 아르카나 아키텍처 설계서

> GDD 기반 구현 청사진. 모든 기술 결정의 기준 문서입니다.
>
> **⚠️ 2026-08-28 기준 갱신 메모:** 이 문서는 Phase 0 시점(구현 전)에 작성된 청사진이다.
> 실제 구현은 5~9절의 세부사항(시스템 목록, DB 스키마, 폴더 구조)에서 상당히 벗어났다 —
> 특히 5절 DB 스키마는 실제로 쓰인 적이 없고, `src/db/migrations/001~011`이 유일한 진실이다.
> 9절 폴더 구조와 3절 시스템 목록은 실제 구조에 맞춰 갱신했다 (표시된 부분 참조).
> 1·2·4·6·7·8절(핵심 결정, 프로세스 분리, 오프라인 처리, 게임 루프, IPC 규칙, 의존성 규칙)은
> 실제 구현과 일치한다.

---

## 1. 기술 스택

| 항목 | 기술 | 선택 이유 |
|------|------|----------|
| 플랫폼 | Electron | 투명 바탕화면 오버레이 구현 가능한 유일한 선택 |
| 언어 | JavaScript (ES Modules) | Electron 네이티브, 충분한 성능 |
| 렌더링 | PixiJS (WebGL) | GPU 가속 스프라이트 렌더링, 펫 다수 처리 최적 |
| 데이터베이스 | SQLite (sql.js) | 펫 계보·교배·아이템 등 관계형 데이터 필수. WebAssembly 기반으로 컴파일 불필요 |
| UI (허브) | Vanilla JS + CSS | 무거운 프레임워크 불필요, 직접 제어 |

---

## 2. 핵심 아키텍처 결정

### 결정 1 — 단일 데스크톱 오버레이

```
❌ 이전 방식: 펫마다 개별 창 → 펫 100마리 = 창 100개
✅ 아르카나:  단일 투명 전체화면 창에 모든 펫 + 주인공 렌더링 (PixiJS)
```

### 결정 2 — 게임 로직 / 렌더링 완전 분리

```
Main Process  → 모든 게임 로직, 상태 관리, DB 접근
Renderer      → 화면 표시 + 사용자 입력 전달만
IPC           → 두 프로세스의 유일한 통신 수단
```

이 분리 덕분에 어떤 창이 열려있든 게임 루프는 Main에서 계속 돌아갑니다.

### 결정 3 — 오프라인 진행 처리

```
앱 종료 시: 타임스탬프 DB 저장
앱 실행 시: 경과 시간 계산 → 나이/컨디션 일괄 반영
게임 루프:  60초 tick (컨디션 감소, 알림 체크, 자동저장)
```

---

## 3. 프로세스 구조

```
┌─────────────────────────────────────────────────────┐
│                 Electron Main Process                │
│                                                     │
│  GameWorld ──── 게임 루프 (60초 tick) + 상태 관리   │
│  │                                                  │
│  ├── PetSystem          ← 나이, 레벨, 컨디션       │
│  ├── LevelSystem        ← 경험치, 레벨업, 스탯성장 │
│  ├── EvolutionSystem    ← 진화 트리거 + 조건 판정  │
│  ├── SkillSystem        ← 스킬 해금, 강화          │
│  ├── CombatSystem       ← 전투 공식, 스킬 처리     │
│  ├── BreedingSystem     ← 교배 확률, 계보 기록     │
│  ├── GachaSystem        ← 단일/10연 뽑기           │
│  ├── HuntingSystem      ← 사냥터, 드롭, 몬스터     │
│  ├── ExplorationSystem  ← 보물탐사, 세력 선택 이벤트│
│  ├── QuestSystem        ← 퀘스트 진행, 보상        │
│  ├── PartySystem        ← 파티 구성, 시너지        │
│  ├── ItemSystem         ← 인벤토리, 부적 강화      │
│  ├── EquipmentSystem    ← 장비 착용/강화/세트효과  │ (Phase 7)
│  ├── FactionSystem      ← 세력평판/영혼동화도/챕터 │ (Phase 7, StorySystem 역할 흡수)
│  ├── PvpSystem          ← PvP 시즌/랭킹            │ (Phase 7)
│  ├── SummonerSystem     ← 소환사 생성/레벨/맵상태  │ (Phase 8)
│  └── OnlineSystem       ← 온라인 서버 API 클라이언트│
│                                                     │
│  (EconomySystem·NotificationSystem·ContractorSystem은 미구현 — GDD 25.7 참조)│
│  DatabaseManager  ← SQLite 단일 연결               │
│  WindowManager    ← 창 생성/관리/상태              │
│  IPCRouter        ← 모든 IPC 요청 라우팅           │
└──────────────────┬──────────────────────────────────┘
                   │ IPC (이벤트 버스)
      ┌────────────┼────────────┬──────────────┐
      ▼            ▼            ▼              ▼
 ┌─────────┐ ┌──────────┐ ┌─────────┐  ┌──────────┐
 │오버레이  │ │런처/허브  │ │사냥터   │  │상태팝업  │
 │투명 전체 │ │관리 허브  │ │전투 창  │  │소형 플로팅│
 │화면 창  │ │컬렉션/상점│ │키보드   │  │         │
 │PixiJS   │ │교배/스킬  │ │방향키   │  │         │
 └─────────┘ └──────────┘ └─────────┘  └──────────┘
```

---

## 4. 창(Window) 구조

### 데스크톱 오버레이 창 (항시 실행)
```javascript
{
  transparent: true,
  frame: false,
  alwaysOnTop: true,
  fullscreen: true,
  skipTaskbar: true,
  focusable: false       // 기본: 클릭 투과
}
// 펫/주인공 위에 마우스 올리면 → main에 IPC → setIgnoreMouseEvents(false)
// 마우스 벗어나면 → setIgnoreMouseEvents(true, { forward: true })
```
역할: 주인공 아바타 + 모든 파티·로밍 펫 PixiJS 렌더링

### 런처/허브 창 (필요 시 열림)
- 일반 창, 항상 열려있을 필요 없음
- 역할: 컬렉션, 퀘스트, 상점, 교배, 스킬트리, 파티 구성

### 사냥터 창 (입장 시 열림 → 퇴장 시 닫힘)
- 키보드 방향키 입력 독점
- PixiJS 씬 별도 구성
- 역할: 수동/자동 사냥, 보물탐사

### 상태 팝업 (펫 클릭 시 생성)
- 작은 플로팅 창, 펫마다 독립 생성
- 역할: 컨디션 표시, 빠른 돌봄, 파티 편입 버튼

---

## 5. 데이터 아키텍처 (SQLite)

> ⚠️ 아래 스키마 초안은 실제로 사용되지 않았다. 실제 스키마는 `src/db/migrations/001_init.js`
> ~ `011_summoner_stats.js` 11개 파일이 유일한 진실이며, 주요 차이는:
> - `pets` 테이블에 레벨/EXP/스탯이 직접 컬럼으로 존재 (별도 `pet_stats` 테이블 없음)
> - `contractor` 테이블 대신 `summoner` 테이블 (18장/25.5 참조)
> - 독립 `soul_fusion` 테이블 대신 `world_state`의 `soul_fusion` 키
> - `story_flags` 대신 `world_state`의 `story_chapter` 키 + `faction_rep` 테이블
> - 장비(`equipment_defs`/`equipment_inventory`/`pet_equipped_slots`), PvP(`pvp_season`/`pvp_stats`),
>   소환사(`summoner_stats`/`map_state`/`one_time_events`) 테이블이 추가로 존재 (원 설계에 없음)

### 핵심 테이블 구조 (초안 — 위 갱신 메모 참조)

```sql
-- 펫
pets              (id, uuid, name, species_id, attribute, evolution_stage, level, age, ...)
pet_stats         (pet_id, attack, defense, speed, hp, magic, ...)
pet_conditions    (pet_id, hunger, happiness, cleanliness, energy, last_updated)
pet_skills        (pet_id, skill_id, level, skill_points_used)
pet_affinities    (pet_id, target_id, type[player|pet], value)  -- 친화도/신뢰도 분리
pet_evolution_log (pet_id, from_stage, to_stage, type, timestamp)

-- 교배 / 계보
breeding_records  (id, parent1_id, parent2_id, result_id, timestamp)
genealogy         (pet_id, parent1_id, parent2_id, generation)

-- 아이템
items             (id, pet_id, item_type, quantity)
item_enhancements (item_id, slot, enhancement_level, break_count)

-- 스토리 / 퀘스트
quests            (id, quest_id, status, progress, completed_at)
story_flags       (flag_key, value, updated_at)
soul_fusion       (pet_id, gauge, threshold)

-- 플레이어 / 세계
contractor        (id, name, appearance, level, experience)
world_state       (key, value)  -- coins, last_save, etc.
```

### 저장 규칙
- **메모리 DB**: sql.js는 DB를 메모리에 로드해서 사용 (쿼리는 동기)
- **자동저장**: 60초 tick마다 `db.export()` → 파일로 플러시
- **종료 저장**: app.on('before-quit') 훅에서 강제 플러시
- **시작 로드**: `fs.readFileSync(dbPath)` → `new SQL.Database(buffer)`

---

## 6. 게임 루프

```
앱 시작
  └─ DB에서 last_save 읽기
  └─ 경과 시간 = now - last_save
  └─ 오프라인 진행 일괄 처리
      ├─ 나이 += 경과시간 / 12h
      ├─ 컨디션 -= 경과시간 × 감소율
      ├─ 자동사냥 결과 계산 (에너지 소진까지)
      └─ 자연사 체크

60초 tick (setInterval - Main Process)
  ├─ 컨디션 감소 (-0.025%/tick ≈ -1.5%/h)
  ├─ 나이 체크 (12h 경과 시 +1살, 자연사 확률 적용)
  ├─ 자동사냥 진행 (에너지 있으면)
  ├─ 알림 조건 체크 (배고픔/행복도 임계값)
  ├─ DB 자동저장
  └─ 렌더러에 상태 푸시

1초 tick (PixiJS ticker - Renderer)
  ├─ 펫/주인공 이동 애니메이션
  └─ 사냥터: 전투 애니메이션, 몬스터 AI
```

---

## 7. IPC 통신 규칙

### 명명 규칙
```
[시스템]:[액션]

예)
  pet:get-all           → 전체 펫 조회
  pet:feed              → 먹이 주기
  pet:get-status        → 특정 펫 상태
  evolution:attempt     → 진화 시도
  hunt:enter            → 사냥터 입장
  hunt:manual-action    → 수동 사냥 조작
  breed:request         → 교배 신청
  item:enhance          → 아이템 강화
  story:choice          → 스토리 선택지
  notify:push           → 알림 발송
  overlay:toggle-mouse  → 마우스 투과 토글
```

### 방향성
```
Renderer → Main: ipcRenderer.invoke('pet:feed', { petId, amount })
                 await로 응답 대기 (요청/응답 패턴)

Main → Renderer: webContents.send('pet:state-update', petData)
                 단방향 상태 푸시 (60초 tick, 이벤트 발생)
```

---

## 8. 모듈 의존성 흐름

```
[Renderer] → IPC → [IPCRouter]
                        │
                        ▼
                  [GameWorld]  ← tick loop
                        │
              ┌─────────┴─────────┐
              ▼                   ▼
         [Systems]          [DatabaseManager]
    (PetSystem, etc.)       (SQLite - read/write)
              │
              ▼
         [game/data]    ← 순수 데이터 정의 (Electron 무관)
         [game/utils]   ← 공식, 확률, 시간 유틸
```

**규칙:**
- `game/` 디렉토리는 Electron을 import하지 않음 (순수 JS)
- `db/` 는 `game/` 을 import하지 않음 (단방향)
- Systems는 서로 직접 import 금지 → GameWorld를 통해서만 통신

---

## 9. 폴더 구조 (2026-08-28 실제 구조 기준)

```
arcana/
├── docs/                       ← GDD, ARCHITECTURE, ROADMAP, COMMIT_PLAN 외 설계문서 8종
│
├── server/                     ← Phase 6 온라인 서버 (원 설계에 없던 별도 Node.js 프로젝트)
│   ├── index.js                    Express 진입점 + 30초 DB 플러시
│   ├── config.js                   JWT_SECRET 등 설정
│   ├── db.js                       서버측 sql.js 연결
│   ├── middleware/auth.js          JWT 검증 미들웨어
│   └── routes/                     auth · save · ranking · breeding · battle · friends
│
├── src/
│   ├── main/
│   │   ├── index.js             ← Electron 앱 진입점
│   │   ├── windowManager.js     ← 창 생성/관리 (overlay/launcher/hunting/tray)
│   │   ├── ipcRouter.js         ← IPC 요청 라우팅
│   │   └── gameWorld.js         ← 게임 루프 + 전체 시스템 조율(DI)
│   │
│   ├── game/
│   │   ├── systems/             ← 16개 시스템 (3절 다이어그램 참조)
│   │   ├── data/
│   │   │   ├── attributes.js    ← 10속성 + 상성 차트
│   │   │   ├── characters.js    ← 캐릭터 라인업 (일반+히든+혼합+T2+옴니렉스, 수백 엔트리)
│   │   │   ├── skills.js
│   │   │   ├── items.js
│   │   │   ├── monsters.js      ← 70구역·220몬스터
│   │   │   ├── quests.js
│   │   │   ├── breeding.js      ← 교배 호환성·혼합결과·T2 91종
│   │   │   └── maps/            ← town.js · forest1.js · arena.js (Phase 8 월드맵 타일 데이터)
│   │   │
│   │   ├── services/            ← ApiService.js (서버 HTTP 클라이언트)
│   │   │
│   │   └── utils/
│   │       ├── formula.js       ← 전투/스탯 공식
│   │       └── time.js          ← 시간 변환 유틸
│   │
│   ├── db/
│   │   ├── database.js          ← sql.js 연결 + 초기화 + 마이그레이션 실행기
│   │   ├── migrations/          ← 001_init ~ 011_summoner_stats (11개, 유일한 스키마 진실)
│   │   └── models/               Pet.js · Item.js · World.js
│   │
│   ├── renderer/
│   │   ├── overlay/              데스크톱 오버레이 (펫이 바탕화면 위를 걷는 렌더러, PixiJS v8 ES모듈)
│   │   ├── launcher/
│   │   │   ├── index.html        screen-start/create/world + game-ui(탭 12종) 래퍼
│   │   │   ├── launcher.js        화면 전환 상태머신
│   │   │   └── components/        StartScreen·SummonerCreate·PetCard·StatPanel·SkillTree·
│   │   │                          ItemPanel·BreedingPanel·GachaPanel·PartyPanel·QuestPanel·
│   │   │                          OnlinePanel·EquipmentPanel·FactionPanel·StoryPanel·
│   │   │                          TownScreen(미사용, 정리대상 — ROADMAP Phase 8 참조)
│   │   │
│   │   ├── world/                 Phase 8: WorldEngine.js(타일렌더러·BFS) · WorldScreen.js(화면 셸)
│   │   │
│   │   └── hunting/               사냥터 전용 창: hunting.js · monsterRenderer.js · combatUI.js
│   │
│   └── preload/
│       └── preload.js            ← contextBridge (arcana.* 네임스페이스로 전 시스템 IPC 노출)
│
├── assets/
├── package.json
└── README.md
```

---

## 10. Phase 로드맵

> 최신 상태는 [[ROADMAP]] 참조. Phase 0~6은 최초 설계대로 완료, Phase 7~8은
> 개발 중 실제로 추가된 범위를 사후 반영한 것 ([[COMMIT_PLAN]] 참조).

| Phase | 범위 | 목표 | 상태 |
|-------|------|------|------|
| Phase 0 | 아키텍처 + 폴더 구조 | 설계 문서, 폴더 구조 | ✅ |
| Phase 1 | Core Loop | 펫 생성→시간→컨디션→오버레이 렌더링 | ✅ |
| Phase 2 | 성장 + 진화 | 레벨업, 진화 트리거, 스킬 | ✅ |
| Phase 3 | 사냥터 | 수동/자동 사냥, 전투, 드롭 | ✅ |
| Phase 4 | 수집 + 교배 | 계보, 확률, 혼합속성 | ✅ |
| Phase 5 | 스토리 + 퀘스트 | 5챕터, 선택지, 히든 엔딩 | ✅ |
| Phase 6 | 온라인 | 교환, PvP, 랭킹 서버 | ✅ |
| Phase 7 | 장비·세력·히든엔딩·PvP 시즌 | 장비 강화, 세력/영혼동화도, 70구역, T2혼합종+옴니렉스, PvP 시즌 | ✅ |
| Phase 8 | 소환사 + 월드맵 | 시작→소환사생성→월드맵 흐름, 타일 기반 탐험 | ✅ |
