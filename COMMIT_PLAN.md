# 아르카나 커밋 계획

> 개발 체크리스트. 하나 완료할 때마다 `[x]`로 표시.  
> 순서대로 진행. 앞 단계가 완료되어야 다음 단계 진행.

---

## Phase 0 — 기반 설계 ✅

| # | 커밋 메시지 | 파일 | 완료 |
|---|------------|------|------|
| 1 | `feat: 프로젝트 리셋 — 아르카나 GDD v1.0` | GDD.md | ✅ |
| 2 | `docs: README 작성 + 저장소 이름 arcana로 변경` | README.md | ✅ |
| 3 | `docs: 아르카나 아키텍처 설계서 작성` | ARCHITECTURE.md | ✅ |
| 4 | `chore: 프로젝트 폴더 구조 설정` | src/ 전체 | ✅ |
| 5 | `docs: 커밋 규칙 문서 작성` | COMMIT_RULES.md | ✅ |
| 6 | `docs: 개발 커밋 계획 작성` | COMMIT_PLAN.md | ✅ |

---

## Phase 1 — Core Loop

> **완료 기준:** 앱 실행 시 펫이 바탕화면 위를 걸어다니고, 시간이 지나면 컨디션이 줄어든다.

---

### 1-A 환경 설정

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 7 | `chore: .gitignore 설정` | .gitignore | node_modules, dist, *.db, .env 제외 | ✅ |
| 8 | `chore: package.json 기본 설정` | package.json | name, version, main 진입점 | ✅ |
| 9 | `chore: package.json Electron 의존성 추가` | package.json | electron, electron-builder | ✅ |
| 10 | `chore: package.json PixiJS 의존성 추가` | package.json | pixi.js | ✅ |
| 11 | `chore: package.json sql.js 의존성 추가` | package.json | ~~better-sqlite3~~ → sql.js (경로 공백 node-gyp 빌드 오류로 교체) | ✅ |
| 12 | `chore: package.json 실행 스크립트 추가` | package.json | start, build 스크립트 | ✅ |
| 12-1 | `chore: package.json electron-builder WASM 번들 설정 추가` | package.json | extraResources에 sql-wasm.wasm 포함 (미설정 시 패키징 후 DB 초기화 실패) | ✅ |

---

### 1-B 데이터베이스

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 13 | `feat(db): database.js 기본 구조 추가` | src/db/database.js | sql.js 초기화, DB 파일 경로 설정 | ✅ |
| 14 | `feat(db): database.js init 함수 추가` | src/db/database.js | `init()` — 파일 로드 or 신규 생성 (async) | ✅ |
| 14-1 | `feat(db): database.js save 함수 추가` | src/db/database.js | `save()` — db.export() → 파일 플러시 | ✅ |
| 14-2 | `feat(db): database.js query / run 헬퍼 추가` | src/db/database.js | `query(sql,params)` — prepare→bind→step→free 래퍼, `run(sql,params)` — INSERT/UPDATE/DELETE 래퍼 | ✅ |
| 15 | `feat(db): 001_init.js world_state 테이블 정의` | src/db/migrations/001_init.js | world_state 스키마 | ✅ |
| 16 | `feat(db): 001_init.js pets 테이블 정의` | src/db/migrations/001_init.js | pets 스키마 (id, uuid, name, attribute TEXT, level, age, evolution_stage...) | ✅ |
| 17 | `feat(db): 001_init.js pet_conditions 테이블 정의` | src/db/migrations/001_init.js | pet_conditions 스키마 (hunger, happiness, energy...) | ✅ |
| 18 | `feat(db): database.js runMigrations 함수 추가` | src/db/database.js | `runMigrations()` — 001_init.js 실행 | ✅ |
| 19 | `feat(db): World.js 기본 구조 추가` | src/db/models/World.js | 파일 생성, 모듈 구조 | ✅ |
| 20 | `feat(db): World.js get 함수 추가` | src/db/models/World.js | `get(key)` — world_state 조회 | ✅ |
| 21 | `feat(db): World.js set 함수 추가` | src/db/models/World.js | `set(key, value)` — world_state 저장 | ✅ |
| 22 | `feat(db): Pet.js 기본 구조 추가` | src/db/models/Pet.js | 파일 생성, 모듈 구조 | ✅ |
| 23 | `feat(db): Pet.js createPet 함수 추가` | src/db/models/Pet.js | INSERT — 펫 생성 | ✅ |
| 24 | `feat(db): Pet.js getPet 함수 추가` | src/db/models/Pet.js | SELECT — 단일 펫 조회 | ✅ |
| 25 | `feat(db): Pet.js getAllPets 함수 추가` | src/db/models/Pet.js | SELECT — 전체 펫 목록 | ✅ |
| 26 | `feat(db): Pet.js updatePet 함수 추가` | src/db/models/Pet.js | UPDATE — 펫 스탯 저장 | ✅ |
| 27 | `feat(db): Pet.js getConditions 함수 추가` | src/db/models/Pet.js | SELECT — 컨디션 조회 | ✅ |
| 28 | `feat(db): Pet.js updateConditions 함수 추가` | src/db/models/Pet.js | UPDATE — 컨디션 저장 | ✅ |
| 28-1 | `feat(db): Item.js 기본 구조 추가` | src/db/models/Item.js | 파일 생성 (tradeable 플래그 포함) | ✅ |

---

### 1-C 게임 유틸

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 29 | `feat(pet): time.js 기본 구조 추가` | src/game/utils/time.js | 파일 생성 | ✅ |
| 30 | `feat(pet): time.js getElapsedSeconds 함수 추가` | src/game/utils/time.js | 두 타임스탬프 사이 경과 초 계산 | ✅ |
| 31 | `feat(pet): time.js secondsToAge 함수 추가` | src/game/utils/time.js | 초 → 나이 변환 (43200초 = 1살) | ✅ |
| 32 | `feat(pet): time.js calcOfflineTicks 함수 추가` | src/game/utils/time.js | 오프라인 경과 시간 → tick 횟수 변환 | ✅ |

---

### 1-D PetSystem

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 33 | `feat(pet): PetSystem.js 기본 구조 추가` | src/game/systems/PetSystem.js | 클래스 생성, 생성자 | ✅ |
| 34 | `feat(pet): PetSystem.js createPet 함수 추가` | src/game/systems/PetSystem.js | 신규 펫 생성 (기본값 설정 + DB INSERT + 즉시 save()) | ✅ |
| 35 | `feat(pet): PetSystem.js getAll 함수 추가` | src/game/systems/PetSystem.js | 전체 펫 + 컨디션 조회 | ✅ |
| 36 | `feat(pet): PetSystem.js tickConditions 함수 추가` | src/game/systems/PetSystem.js | 60초마다 컨디션 감소 계산 | ✅ |
| 37 | `feat(pet): PetSystem.js tickAge 함수 추가` | src/game/systems/PetSystem.js | 나이 증가 체크 (43200초 단위) | ✅ |
| 38 | `feat(pet): PetSystem.js applyOfflineProgress 함수 추가` | src/game/systems/PetSystem.js | 오프라인 경과분 일괄 반영 | ✅ |

---

### 1-E GameWorld (게임 루프)

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 39 | `feat(world): gameWorld.js 기본 구조 추가` | src/main/gameWorld.js | 클래스 생성, 시스템 주입 | ✅ |
| 40 | `feat(world): gameWorld.js init 함수 추가` | src/main/gameWorld.js | **async** — await db.init(), 오프라인 진행 처리 | ✅ |
| 41 | `feat(world): gameWorld.js startTick 함수 추가` | src/main/gameWorld.js | 60초 setInterval 루프 | ✅ |
| 42 | `feat(world): gameWorld.js onTick 함수 추가` | src/main/gameWorld.js | tick 1회 실행 (컨디션 → 나이 → 저장) | ✅ |
| 43 | `feat(world): gameWorld.js shutdown 함수 추가` | src/main/gameWorld.js | 종료 전 강제 저장 | ✅ |

---

### 1-F 창 관리 + IPC

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 44 | `feat(window): windowManager.js 기본 구조 추가` | src/main/windowManager.js | 클래스 생성 | ✅ |
| 45 | `feat(window): windowManager.js createOverlayWindow 함수 추가` | src/main/windowManager.js | 투명 전체화면 창 생성 옵션 | ✅ |
| 46 | `feat(window): windowManager.js toggleMouseEvents 함수 추가` | src/main/windowManager.js | 마우스 클릭 투과 토글 | ✅ |
| 47 | `feat(ipc): ipcRouter.js 기본 구조 추가` | src/main/ipcRouter.js | 라우터 초기화 구조 | ✅ |
| 48 | `feat(ipc): ipcRouter.js pet:get-all 핸들러 추가` | src/main/ipcRouter.js | 전체 펫 목록 반환 | ✅ |
| 49 | `feat(ipc): ipcRouter.js overlay:toggle-mouse 핸들러 추가` | src/main/ipcRouter.js | 오버레이 마우스 투과 토글 | ✅ |
| 50 | `feat(preload): preload.js contextBridge 기본 구조 추가` | src/preload/preload.js | ipcRenderer 노출 기반 구조 | ✅ |
| 51 | `feat(preload): preload.js pet API 노출 추가` | src/preload/preload.js | window.arcana.pet.getAll 등 | ✅ |
| 52 | `feat(window): index.js 기본 구조 추가` | src/main/index.js | app.whenReady 진입점 | ✅ |
| 53 | `feat(window): index.js GameWorld 연결` | src/main/index.js | **await** gameWorld.init() 후 tick 시작 (async 체인) | ✅ |
| 54 | `feat(window): index.js WindowManager 연결` | src/main/index.js | 오버레이 창 생성 | ✅ |
| 55 | `feat(window): index.js IpcRouter 연결` | src/main/index.js | 핸들러 등록 | ✅ |
| 56 | `feat(window): index.js 종료 이벤트 처리` | src/main/index.js | before-quit → shutdown | ✅ |

---

### 1-G 오버레이 렌더러

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 57 | `feat(overlay): index.html 기본 구조 추가` | src/renderer/overlay/index.html | HTML 뼈대, PixiJS 로드 | ✅ |
| 58 | `feat(overlay): overlay.js PixiJS 앱 초기화` | src/renderer/overlay/overlay.js | Application 생성, 전체화면 설정 | ✅ |
| 59 | `feat(overlay): overlay.js 펫 데이터 로드` | src/renderer/overlay/overlay.js | IPC pet:get-all 호출 → 렌더러 초기화 | ✅ |
| 60 | `feat(overlay): petRenderer.js 기본 구조 추가` | src/renderer/overlay/petRenderer.js | 클래스 생성 | ✅ |
| 61 | `feat(overlay): petRenderer.js loadSprite 함수 추가` | src/renderer/overlay/petRenderer.js | PNG 로드 → PixiJS Sprite 생성 | ✅ |
| 62 | `feat(overlay): petRenderer.js addPet 함수 추가` | src/renderer/overlay/petRenderer.js | 스테이지에 펫 스프라이트 추가 | ✅ |
| 63 | `feat(overlay): petRenderer.js moveRandom 함수 추가` | src/renderer/overlay/petRenderer.js | 랜덤 방향 이동 (ticker) | ✅ |
| 64 | `feat(overlay): petRenderer.js 마우스 오버 감지 추가` | src/renderer/overlay/petRenderer.js | pointerover → IPC toggle-mouse | ✅ |

---

## 요약

| 그룹 | 커밋 수 | 내용 |
|------|--------|------|
| Phase 0 (완료) | 6 | 설계 문서, 폴더 구조 |
| 1-A 환경 설정 | 7 | .gitignore, package.json (WASM 설정 포함) |
| 1-B 데이터베이스 | 18 | sql.js, 모델, 마이그레이션, 헬퍼 함수 |
| 1-C 게임 유틸 | 4 | 시간 계산 유틸 |
| 1-D PetSystem | 6 | 핵심 게임 로직 |
| 1-E GameWorld | 5 | 60초 루프 |
| 1-F 창 + IPC | 13 | 창 관리, IPC 라우터 |
| 1-G 오버레이 | 8 | PixiJS 렌더링 |
| **Phase 1 합계** | **60** | |

---

---

## Phase 2 — 성장 + 런처 UI

> **완료 기준:**  
> 경험치 획득 → 레벨업 → 스탯 성장  
> 진화 조건 달성 → 진화 (일반/히든/암흑)  
> 스킬 포인트로 스킬 강화  
> 런처 창에서 펫 목록/스탯/컨디션 확인 + 아이템 기본 사용

---

### 2-A DB 마이그레이션

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 65 | `feat(db): database.js runMigrations PRAGMA user_version 버전 관리 추가` | src/db/database.js | 버전 체크 후 순차 실행 (001→002→...) | ✅ |
| 66 | `feat(db): 002_growth.js pets 스탯 컬럼 추가` | src/db/migrations/002_growth.js | level, exp, skill_points, affinity, hp, mp, attack, defense, speed ALTER TABLE | ✅ |
| 67 | `feat(db): 002_growth.js pet_skills 테이블 정의` | src/db/migrations/002_growth.js | pet_id, skill_id, skill_level, unlocked_at | ✅ |
| 68 | `feat(db): 002_growth.js items 테이블 정의` | src/db/migrations/002_growth.js | item_id, name, type, effect, tradeable | ✅ |
| 69 | `feat(db): 002_growth.js pet_inventory 테이블 정의` | src/db/migrations/002_growth.js | pet_id, item_id, quantity | ✅ |
| 70 | `feat(db): 002_growth.js evolution_log 테이블 정의` | src/db/migrations/002_growth.js | pet_id, from_stage, to_stage, evo_type, evolved_at | ✅ |

---

### 2-B 게임 데이터

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 71 | `feat(data): characters.js 기본 구조 추가` | src/game/data/characters.js | 진화 트리 데이터 구조 (id, name, attribute, stage, nextId, evolveLevel, evolveAffinity) | ✅ |
| 72 | `feat(data): characters.js 불/물/바람 속성 진화 트리 추가` | src/game/data/characters.js | 플리크→인페르노스, 듀이→토렌시스, 브리지→사이클로시스 | ✅ |
| 73 | `feat(data): characters.js 땅/번개/얼음/독/드래곤 속성 진화 트리 추가` | src/game/data/characters.js | 머디→세이스모스, 스파키→뇌신로스, 스노렛→글레이시로스, 톡시→톡세모스, 드래글링→드라고렉스 | ✅ |
| 74 | `feat(data): skills.js 기본 구조 추가` | src/game/data/skills.js | 스킬 데이터 구조 (id, name, attribute, type, power, mpCost, unlockStage, coefficient) | ✅ |
| 75 | `feat(data): skills.js 불/물/바람/땅 스킬 추가` | src/game/data/skills.js | 4속성 × 액티브/패시브/버프 스킬 | ✅ |
| 76 | `feat(data): skills.js 번개/얼음/독/드래곤 스킬 추가` | src/game/data/skills.js | 나머지 4속성 스킬 | ✅ |
| 77 | `feat(data): items.js 기본 구조 추가` | src/game/data/items.js | 아이템 데이터 구조 (id, name, type, effect, maxStack, tradeable) | ✅ |
| 78 | `feat(data): items.js 소비 아이템 추가` | src/game/data/items.js | 생명의 부적, 진화의 돌, 음식, 목욕제, 에너지 물약 | ✅ |

---

### 2-C LevelSystem

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 79 | `feat(level): LevelSystem.js 기본 구조 추가` | src/game/systems/LevelSystem.js | 클래스, DI 생성자 (Pet, save 주입) | ✅ |
| 80 | `feat(level): LevelSystem.js getExpRequired 함수 추가` | src/game/systems/LevelSystem.js | 레벨별 필요 경험치 공식 (Math.floor(level^1.5 × 100)) | ✅ |
| 81 | `feat(level): LevelSystem.js addExperience 함수 추가` | src/game/systems/LevelSystem.js | 경험치 추가, 레벨업 반복 체크, save() 호출 | ✅ |
| 82 | `feat(level): LevelSystem.js levelUp 함수 추가` | src/game/systems/LevelSystem.js | 레벨업 처리, 스킬 포인트 +1, 스탯 성장 적용 | ✅ |
| 83 | `feat(level): LevelSystem.js calcStatGrowth 함수 추가` | src/game/systems/LevelSystem.js | 성장 등급(하/중/상 = 60/30/10%) 기반 스탯 증가량 계산 | ✅ |

---

### 2-D EvolutionSystem

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 84 | `feat(evo): EvolutionSystem.js 기본 구조 추가` | src/game/systems/EvolutionSystem.js | 클래스, DI 생성자 (Pet, save 주입) | ✅ |
| 85 | `feat(evo): EvolutionSystem.js canEvolve 함수 추가` | src/game/systems/EvolutionSystem.js | 기본 진화 조건 판정 (레벨+친화도, characters.js 참조) | ✅ |
| 86 | `feat(evo): EvolutionSystem.js evolve 함수 추가` | src/game/systems/EvolutionSystem.js | 진화 실행: evolution_stage 변경, 히든 보너스 적용, evolution_log INSERT | ✅ |
| 87 | `feat(evo): EvolutionSystem.js checkHiddenConditions 함수 추가` | src/game/systems/EvolutionSystem.js | 히든 진화 조건 A~J 체크 (characters.js hiddenConditions 참조) | ✅ |

---

### 2-E SkillSystem

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 88 | `feat(skill): SkillSystem.js 기본 구조 추가` | src/game/systems/SkillSystem.js | 클래스, DI 생성자 (Pet, save 주입) | ✅ |
| 89 | `feat(skill): SkillSystem.js getPetSkills 함수 추가` | src/game/systems/SkillSystem.js | 펫의 해금 스킬 목록 + 강화 레벨 조회 | ✅ |
| 90 | `feat(skill): SkillSystem.js unlockSkill 함수 추가` | src/game/systems/SkillSystem.js | 진화 단계 체크 후 스킬 해금 (pet_skills INSERT) | ✅ |
| 91 | `feat(skill): SkillSystem.js upgradeSkill 함수 추가` | src/game/systems/SkillSystem.js | skill_points 소모, skill_level +1 (최대 5) | ✅ |

---

### 2-F ItemSystem

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 92 | `feat(item): ItemSystem.js 기본 구조 추가` | src/game/systems/ItemSystem.js | 클래스, DI 생성자 (Pet, save 주입) | ✅ |
| 93 | `feat(item): ItemSystem.js addItem 함수 추가` | src/game/systems/ItemSystem.js | pet_inventory INSERT or UPDATE quantity | ✅ |
| 94 | `feat(item): ItemSystem.js getInventory 함수 추가` | src/game/systems/ItemSystem.js | 인벤토리 전체 조회 (items JOIN pet_inventory) | ✅ |
| 95 | `feat(item): ItemSystem.js useItem 함수 추가` | src/game/systems/ItemSystem.js | 아이템 효과 적용 (음식→배고픔 회복, 진화의 돌→진화 활성화 등), 수량 차감 | ✅ |

---

### 2-G GameWorld 연결 + IPC 확장

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 96 | `feat(world): gameWorld.js LevelSystem 연결` | src/main/gameWorld.js | init에 LevelSystem 주입 | ✅ |
| 97 | `feat(world): gameWorld.js EvolutionSystem 연결` | src/main/gameWorld.js | init에 EvolutionSystem 주입 | ✅ |
| 98 | `feat(world): gameWorld.js SkillSystem 연결` | src/main/gameWorld.js | init에 SkillSystem 주입 | ✅ |
| 99 | `feat(world): gameWorld.js ItemSystem 연결` | src/main/gameWorld.js | init에 ItemSystem 주입 | ✅ |
| 100 | `feat(world): gameWorld.js onTick에 진화 자동 체크 추가` | src/main/gameWorld.js | tick마다 canEvolve 체크 → 조건 충족 시 자동 진화 | ✅ |
| 101 | `feat(ipc): ipcRouter.js pet:create 핸들러 추가` | src/main/ipcRouter.js | 신규 펫 생성 (이름, 속성 지정) | ✅ |
| 102 | `feat(ipc): ipcRouter.js pet:add-exp 핸들러 추가` | src/main/ipcRouter.js | 경험치 지급 (테스트/퀘스트 보상 용도) | ✅ |
| 103 | `feat(ipc): ipcRouter.js evolution:attempt 핸들러 추가` | src/main/ipcRouter.js | 수동 진화 시도 (아이템 사용 포함) | ✅ |
| 104 | `feat(ipc): ipcRouter.js skill:get 핸들러 추가` | src/main/ipcRouter.js | 펫 스킬 목록 반환 | ✅ |
| 105 | `feat(ipc): ipcRouter.js skill:upgrade 핸들러 추가` | src/main/ipcRouter.js | 스킬 강화 실행 | ✅ |
| 106 | `feat(ipc): ipcRouter.js item:get-inventory 핸들러 추가` | src/main/ipcRouter.js | 인벤토리 조회 | ✅ |
| 107 | `feat(ipc): ipcRouter.js item:use 핸들러 추가` | src/main/ipcRouter.js | 아이템 사용 | ✅ |
| 108 | `feat(preload): preload.js 성장 시스템 API 추가` | src/preload/preload.js | pet.create, level.addExp, evolution.attempt, skill.get/upgrade, item.getInventory/use | ✅ |

---

### 2-H WindowManager 런처 + 트레이

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 109 | `feat(launcher): windowManager.js createLauncherWindow 함수 추가` | src/main/windowManager.js | 런처 BrowserWindow (800×600, 일반 창) | ✅ |
| 110 | `feat(launcher): windowManager.js createTray 함수 추가` | src/main/windowManager.js | 시스템 트레이 아이콘 + 컨텍스트 메뉴 (런처 열기, 종료) | ✅ |
| 111 | `feat(launcher): index.js Tray 연결` | src/main/index.js | whenReady에 createTray 추가, 런처 토글 등록 | ✅ |

---

### 2-I 런처 UI

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 112 | `feat(launcher): index.html 기본 구조 추가` | src/renderer/launcher/index.html | HTML 뼈대, 탭 네비게이션 (펫목록/스탯/스킬/아이템) | ✅ |
| 113 | `feat(launcher): launcher.js 기본 구조 추가` | src/renderer/launcher/launcher.js | 초기화, IPC 데이터 로드 | ✅ |
| 114 | `feat(launcher): launcher.js renderPetList 함수 추가` | src/renderer/launcher/launcher.js | 펫 카드 목록 렌더링 + 첫 실행 시 소환 버튼 | ✅ |
| 115 | `feat(launcher): PetCard.js 기본 구조 추가` | src/renderer/launcher/components/PetCard.js | 클래스 생성 | ✅ |
| 116 | `feat(launcher): PetCard.js render 함수 추가` | src/renderer/launcher/components/PetCard.js | 이름/레벨/진화 단계/컨디션 카드 DOM | ✅ |
| 117 | `feat(launcher): StatPanel.js 기본 구조 추가` | src/renderer/launcher/components/StatPanel.js | 클래스 생성 | ✅ |
| 118 | `feat(launcher): SkillTree.js 기본 구조 추가` | src/renderer/launcher/components/SkillTree.js | 클래스 생성 | ✅ |
| 119 | `feat(launcher): SkillTree.js render 함수 추가` | src/renderer/launcher/components/SkillTree.js | 해금 스킬 목록, 강화 버튼 (스킬 포인트 표시) | ✅ |
| 120 | `feat(launcher): ItemPanel.js 기본 구조 추가` | src/renderer/launcher/components/ItemPanel.js | 클래스 생성 | ✅ |
| 121 | `feat(launcher): ItemPanel.js render 함수 추가` | src/renderer/launcher/components/ItemPanel.js | 인벤토리 목록, 사용 버튼 | ✅ |

---

## 요약

| 그룹 | 커밋 수 | 내용 |
|------|--------|------|
| Phase 0 (완료) | 6 | 설계 문서, 폴더 구조 |
| Phase 1 (완료) | 60 | Core Loop 전체 |
| 2-A DB 마이그레이션 | 6 | 002_growth, 버전 관리 |
| 2-B 게임 데이터 | 8 | 캐릭터 트리, 스킬, 아이템 데이터 |
| 2-C LevelSystem | 5 | 경험치, 레벨업, 스탯 성장 |
| 2-D EvolutionSystem | 4 | 진화 조건 판정, 실행 |
| 2-E SkillSystem | 4 | 스킬 해금, 강화 |
| 2-F ItemSystem | 4 | 인벤토리, 아이템 사용 |
| 2-G GameWorld + IPC | 13 | 시스템 연결, IPC 핸들러 확장 |
| 2-H WindowManager + Tray | 3 | 런처 창, 트레이 아이콘 |
| 2-I 런처 UI | 11 | HTML, JS, 컴포넌트 4종 |
| **Phase 2 합계** | **58** | |

---

---

## Phase 3 — 사냥터 + 전투

> **완료 기준:**  
> 사냥터 창 입장/퇴장  
> 자동 모드: 에너지 소진까지 자동 전투 + 드롭 획득  
> 수동 모드: 방향키 이동, 몬스터 충돌 시 전투, ESC 도망  
> 전투 공식 (공격 × 스킬계수 − 방어 × 상성배율) 적용  
> 보물탐사 이벤트 (자동/수동)

---

### 3-A DB 마이그레이션

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 122 | `feat(db): 003_hunting.js 기본 구조 추가` | src/db/migrations/003_hunting.js | 빈 배열 파일 생성 | ✅ |
| 123 | `feat(db): 003_hunting.js pets coins 컬럼 추가` | src/db/migrations/003_hunting.js | ALTER TABLE pets ADD COLUMN coins INTEGER DEFAULT 0 | ✅ |
| 124 | `feat(db): 003_hunting.js hunt_log 테이블 정의` | src/db/migrations/003_hunting.js | pet_id, zone_id, mode, started_at, ended_at, result | ✅ |
| 125 | `feat(db): 003_hunting.js drop_log 테이블 정의` | src/db/migrations/003_hunting.js | pet_id, hunt_log_id, item_id, quantity, coins, dropped_at | ✅ |
| 126 | `feat(db): database.js runMigrations에 003_hunting 추가` | src/db/database.js | MIGRATIONS 배열에 003 포함 | ✅ |

---

### 3-B 게임 데이터

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 127 | `feat(data): attributes.js 기본 구조 추가` | src/game/data/attributes.js | 속성 ID 목록, 상성 차트 (10×10 matrix) | ✅ |
| 128 | `feat(data): monsters.js 기본 구조 추가` | src/game/data/monsters.js | 몬스터 데이터 구조 (id, name, attribute, hp, attack, defense, exp, zone) | ✅ |
| 129 | `feat(data): monsters.js 불/물/바람/땅 속성 몬스터 추가` | src/game/data/monsters.js | 4속성 × 난이도 3단계 = 12종 | ✅ |
| 130 | `feat(data): monsters.js 번개/얼음/독/드래곤 속성 몬스터 추가` | src/game/data/monsters.js | 나머지 4속성 12종 | ✅ |
| 131 | `feat(data): monsters.js 드롭 테이블 추가` | src/game/data/monsters.js | 몬스터별 드롭 아이템 목록 + 확률 | ✅ |
| 132 | `feat(data): monsters.js 사냥터 구역(zone) 정의 추가` | src/game/data/monsters.js | ZONES: 입문/일반/고급 3구역, 권장 레벨, 스폰 몬스터 목록 | ✅ |

---

### 3-C 전투 수식

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 133 | `feat(combat): formula.js 기본 구조 추가` | src/game/utils/formula.js | 파일 생성, 상수 정의 | ✅ |
| 134 | `feat(combat): formula.js calcDamage 함수 추가` | src/game/utils/formula.js | max(1, 공격×계수 − 방어) × 상성 × 크리티컬 | ✅ |
| 135 | `feat(combat): formula.js calcCritical 함수 추가` | src/game/utils/formula.js | 기본 10% + 상성유리 시 +15%, 1.5배 | ✅ |
| 136 | `feat(combat): formula.js getAttributeMultiplier 함수 추가` | src/game/utils/formula.js | attributes.js 상성 차트 참조 → 1.3/1.0/0.77 | ✅ |

---

### 3-D CombatSystem

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 137 | `feat(combat): CombatSystem.js 기본 구조 추가` | src/game/systems/CombatSystem.js | 클래스, DI 생성자 | ✅ |
| 138 | `feat(combat): CombatSystem.js startBattle 함수 추가` | src/game/systems/CombatSystem.js | 전투 상태 초기화 (pet vs monster) | ✅ |
| 139 | `feat(combat): CombatSystem.js executePetTurn 함수 추가` | src/game/systems/CombatSystem.js | 펫 공격 (스킬 선택 + 데미지 계산) | ✅ |
| 140 | `feat(combat): CombatSystem.js executeMonsterTurn 함수 추가` | src/game/systems/CombatSystem.js | 몬스터 공격 (기본 공격) | ✅ |
| 141 | `feat(combat): CombatSystem.js checkBattleEnd 함수 추가` | src/game/systems/CombatSystem.js | HP 0 체크 → 승/패/도망 판정 | ✅ |
| 142 | `feat(combat): CombatSystem.js endBattle 함수 추가` | src/game/systems/CombatSystem.js | 승리: exp/코인/드롭 지급, 패배: 사망 처리 | ✅ |

---

### 3-E HuntingSystem

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 143 | `feat(hunt): HuntingSystem.js 기본 구조 추가` | src/game/systems/HuntingSystem.js | 클래스, DI 생성자 | ✅ |
| 144 | `feat(hunt): HuntingSystem.js getZones 함수 추가` | src/game/systems/HuntingSystem.js | 접근 가능 구역 목록 반환 | ✅ |
| 145 | `feat(hunt): HuntingSystem.js spawnMonster 함수 추가` | src/game/systems/HuntingSystem.js | zone 기반 랜덤 몬스터 선택 | ✅ |
| 146 | `feat(hunt): HuntingSystem.js startAutoHunt 함수 추가` | src/game/systems/HuntingSystem.js | 에너지 -30/전투, 자동 반복 배틀 루프 | ✅ |
| 147 | `feat(hunt): HuntingSystem.js stopAutoHunt 함수 추가` | src/game/systems/HuntingSystem.js | 자동 사냥 중단, hunt_log 저장 | ✅ |
| 148 | `feat(hunt): HuntingSystem.js processManualBattle 함수 추가` | src/game/systems/HuntingSystem.js | 에너지 -15/전투, 드롭률 +20% | ✅ |

---

### 3-F ExplorationSystem

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 149 | `feat(hunt): ExplorationSystem.js 기본 구조 추가` | src/game/systems/ExplorationSystem.js | 클래스, DI 생성자 | ✅ |
| 150 | `feat(hunt): ExplorationSystem.js startAutoExplore 함수 추가` | src/game/systems/ExplorationSystem.js | 에너지 -25, 드롭 1~5% | ✅ |
| 151 | `feat(hunt): ExplorationSystem.js rollEvent 함수 추가` | src/game/systems/ExplorationSystem.js | 랜덤 이벤트 테이블 (아이템/코인/罠/빈칸) | ✅ |
| 152 | `feat(hunt): ExplorationSystem.js manualExplore 함수 추가` | src/game/systems/ExplorationSystem.js | 에너지 -13, 드롭 2~10%, 특수 이벤트 확률 상승 | ✅ |

---

### 3-G GameWorld 연결 + IPC

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 153 | `feat(world): gameWorld.js CombatSystem 연결` | src/main/gameWorld.js | init에 CombatSystem 주입 | ✅ |
| 154 | `feat(world): gameWorld.js HuntingSystem 연결` | src/main/gameWorld.js | init에 HuntingSystem 주입 | ✅ |
| 155 | `feat(world): gameWorld.js ExplorationSystem 연결` | src/main/gameWorld.js | init에 ExplorationSystem 주입 | ✅ |
| 156 | `feat(world): gameWorld.js onTick 에너지 자동 회복 추가` | src/main/gameWorld.js | +10/hour = +약 0.167/tick, pet_conditions energy 갱신 | ✅ |
| 157 | `feat(world): gameWorld.js onTick 오프라인 자동 사냥 처리` | src/main/gameWorld.js | applyOfflineProgress에 에너지 기반 자동 사냥 누적 반영 | ✅ |
| 158 | `feat(ipc): ipcRouter.js hunting:get-zones 핸들러 추가` | src/main/ipcRouter.js | 구역 목록 반환 | ✅ |
| 159 | `feat(ipc): ipcRouter.js hunting:start-auto 핸들러 추가` | src/main/ipcRouter.js | 자동 사냥 시작 | ✅ |
| 160 | `feat(ipc): ipcRouter.js hunting:stop-auto 핸들러 추가` | src/main/ipcRouter.js | 자동 사냥 중단 | ✅ |
| 161 | `feat(ipc): ipcRouter.js hunting:manual-battle 핸들러 추가` | src/main/ipcRouter.js | 수동 전투 1회 실행 | ✅ |
| 162 | `feat(ipc): ipcRouter.js hunting:explore 핸들러 추가` | src/main/ipcRouter.js | 탐사 1회 실행 (자동/수동 구분) | ✅ |
| 163 | `feat(ipc): ipcRouter.js hunting:open 핸들러 추가` | src/main/ipcRouter.js | 사냥터 창 열기 | ✅ |
| 164 | `feat(preload): preload.js 사냥 API 추가` | src/preload/preload.js | hunting.getZones/startAuto/stopAuto/manualBattle/explore/open | ✅ |

---

### 3-H 사냥터 창

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 165 | `feat(window): windowManager.js createHuntingWindow 함수 추가` | src/main/windowManager.js | 사냥터 BrowserWindow (1024×768) | ✅ |
| 166 | `feat(window): index.js HuntingWindow 연결` | src/main/index.js | IPC hunting:open → createHuntingWindow | ✅ |

---

### 3-I 사냥터 렌더러

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 167 | `feat(hunting): index.html 기본 구조 추가` | src/renderer/hunting/index.html | HTML 뼈대, 모드 토글 버튼 | ✅ |
| 168 | `feat(hunting): hunting.js PixiJS 씬 초기화` | src/renderer/hunting/hunting.js | Application 생성, 배경 타일 | ✅ |
| 169 | `feat(hunting): hunting.js 펫 스프라이트 배치` | src/renderer/hunting/hunting.js | 초기 펫 위치 + 스프라이트 로드 | ✅ |
| 170 | `feat(hunting): hunting.js 키보드 이동 추가` | src/renderer/hunting/hunting.js | 방향키/WASD 이동, ESC 도망 | ✅ |
| 171 | `feat(hunting): hunting.js 충돌 감지 추가` | src/renderer/hunting/hunting.js | 펫-몬스터 AABB 충돌 → 전투 트리거 | ✅ |
| 172 | `feat(hunting): monsterRenderer.js 기본 구조 추가` | src/renderer/hunting/monsterRenderer.js | 클래스, 스테이지 참조 | ✅ |
| 173 | `feat(hunting): monsterRenderer.js spawnMonster 함수 추가` | src/renderer/hunting/monsterRenderer.js | 랜덤 위치에 몬스터 스프라이트 생성 | ✅ |
| 174 | `feat(hunting): monsterRenderer.js removeMonster 함수 추가` | src/renderer/hunting/monsterRenderer.js | 전투 후 몬스터 제거 + 리스폰 타이머 | ✅ |
| 175 | `feat(hunting): combatUI.js 기본 구조 추가` | src/renderer/hunting/combatUI.js | 클래스, UI 컨테이너 | ✅ |
| 176 | `feat(hunting): combatUI.js HP바 렌더링` | src/renderer/hunting/combatUI.js | 펫/몬스터 HP 게이지 | ✅ |
| 177 | `feat(hunting): combatUI.js 전투 버튼 추가` | src/renderer/hunting/combatUI.js | 공격/도망 버튼, 자동/수동 모드 토글 | ✅ |

---

## 요약

| 그룹 | 커밋 수 | 내용 |
|------|--------|------|
| Phase 0 (완료) | 6 | 설계 문서, 폴더 구조 |
| Phase 1 (완료) | 60 | Core Loop 전체 |
| Phase 2 (완료) | 58 | 성장+런처 전체 |
| Phase 3 (완료) | 57+ | 사냥터+전투 전체 |
| 3-A DB 마이그레이션 | 5 | 003_hunting, coins/log 테이블 |
| 3-B 게임 데이터 | 6 | attributes 상성, monsters 24종+드롭+구역 |
| 3-C 전투 수식 | 4 | formula.js 데미지/크리티컬/상성 |
| 3-D CombatSystem | 6 | 턴 기반 전투 로직 |
| 3-E HuntingSystem | 6 | 자동/수동 사냥, 드롭 처리 |
| 3-F ExplorationSystem | 4 | 자동/수동 탐사, 랜덤 이벤트 |
| 3-G GameWorld + IPC | 12 | 시스템 연결, 에너지 회복, IPC 핸들러 |
| 3-H 사냥터 창 | 2 | HuntingWindow, 연결 |
| 3-I 사냥터 렌더러 | 11 | PixiJS 씬, 이동, 충돌, 전투UI |
| **Phase 3 합계** | **56** | |

---

---

## Phase 4 — 수집 + 교배

> **완료 기준:** 교배로 혼합속성 펫을 만들고, 가챠로 새 펫을 소환하고, 파티를 구성해 시너지를 확인할 수 있다.

---

### 4-A DB 마이그레이션

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 178 | `feat(db): 004_breeding 마이그레이션 추가 — 계보·교배·가챠·파티` | src/db/migrations/004_breeding.js | breeding_log·gacha_log·party_members 테이블 + max_breeding·used_breeding 컬럼 | ✅ |
| 179 | `feat(db): database.js에 004_breeding 마이그레이션 등록` | src/db/database.js | migrations 배열에 004_breeding 추가 | ✅ |

---

### 4-B 게임 데이터

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 180 | `feat(data): breeding.js — 교배 호환성 차트·혼합속성 결과·확률 정의` | src/game/data/breeding.js | COMPAT_PROBS, HYBRID_RESULTS, 헬퍼 함수 | ✅ |

---

### 4-C 시스템

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 181 | `feat(game): BreedingSystem.js — 교배·혼합속성·계보·몰빵 로직` | src/game/systems/BreedingSystem.js | canBreed/getCompatInfo/breed/getLineage | ✅ |
| 182 | `feat(game): GachaSystem.js — 단일·10연 뽑기, 속성·단계 가중 드롭` | src/game/systems/GachaSystem.js | rollSingle/rollTen, 가중치 드롭 | ✅ |
| 183 | `feat(game): PartySystem.js — 파티 구성·시너지 계산` | src/game/systems/PartySystem.js | getParty/addToParty/removeFromParty/clearParty | ✅ |

---

### 4-D GameWorld + IPC

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 184 | `feat(world): gameWorld.js BreedingSystem·GachaSystem·PartySystem 연결` | src/main/gameWorld.js | constructor 필드 + init 인스턴스 주입 | ✅ |
| 185 | `feat(ipc): ipcRouter.js breeding·gacha·party 핸들러 추가` | src/main/ipcRouter.js | breeding:compat-info/breed/get-lineage, gacha:roll-single/roll-ten, party:get/add/remove/clear | ✅ |
| 186 | `feat(preload): preload.js breeding·gacha·party API 추가` | src/preload/preload.js | arcana.breeding / arcana.gacha / arcana.party | ✅ |

---

### 4-E 런처 UI (교배·가챠·파티 탭)

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 187 | `feat(launcher): index.html 교배·가챠·파티 탭 추가` | src/renderer/launcher/index.html | 탭 버튼 3개 + 패널 div + 스크립트 태그 | ✅ |
| 188 | `feat(launcher): BreedingPanel.js — 펫 선택·호환도 표시·교배 실행·결과 렌더링` | src/renderer/launcher/components/BreedingPanel.js | 드롭다운 2개, compatInfo 호출, breed() + 결과 카드 | ✅ |
| 189 | (BreedingPanel.js에 통합) | — | — | ✅ |
| 190 | `feat(launcher): GachaPanel.js — 단일·10연 뽑기 버튼·결과 카드 렌더링` | src/renderer/launcher/components/GachaPanel.js | rollSingle/rollTen 호출, 단계별 테두리 색 카드 | ✅ |
| 191 | `feat(launcher): PartyPanel.js — 파티 슬롯 구성·시너지 표시` + `launcher.js 교배·가챠·파티 탭 연결` | components/PartyPanel.js + launcher.js | 슬롯 fill/empty 분기, 시너지 bonuses, setupPhase4Tabs | ✅ |

---

---

## Phase 5 — 스토리 + 퀘스트

> **완료 기준:** 메인 스토리 5챕터 + 일일·특수 퀘스트가 런처에서 조회되고, 보상 수령 시 코인/EXP/파벌 평판이 반영된다.

---

### 5-A DB 마이그레이션

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 192 | `feat(db): 005_fixes.js — gacha_log owner_pet_id + party_members slot UNIQUE 수정` | src/db/migrations/005_fixes.js | gacha_log ALTER TABLE, party_members 재생성 | ✅ |
| 193 | `feat(db): 006_quest.js — quest_progress·faction_rep·daily_activity·quest_reward_log 테이블 정의` | src/db/migrations/006_quest.js | 4개 테이블 생성, faction 초기값 삽입 | ✅ |

---

### 5-B 게임 데이터

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 194 | `feat(data): quests.js — 메인 5장·일일 5종·특수 2종 퀘스트 정의` | src/game/data/quests.js | QUESTS 배열, 조건·보상·언락 구조 | ✅ |

---

### 5-C QuestSystem

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 195 | `feat(system): QuestSystem.js — 상태 계산·활동 기록·보상 수령 로직` | src/game/systems/QuestSystem.js | getAllStatuses/getProgress/recordActivity/claimReward/getFactionRep | ✅ |

---

### 5-D GameWorld + IPC + Preload

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 196 | `feat(world): gameWorld.js — QuestSystem 인스턴스화 및 HuntingSystem에 questSystem 주입` | src/main/gameWorld.js | questSystem 필드 + init 인스턴스화 | ✅ |
| 197 | `feat(system): HuntingSystem.js — questSystem 주입 및 사냥 활동 기록` | src/game/systems/HuntingSystem.js | constructor questSystem, recordActivity('hunt') | ✅ |
| 198 | `feat(ipc): ipcRouter.js — questSystem 주입 및 quest:* IPC 핸들러 등록` | src/main/ipcRouter.js | quest:get-all/claim/faction-rep | ✅ |
| 199 | `feat(ipc): ipcRouter.js — 탐사·교배·가챠·경험치·진화 활동 퀘스트 기록 훅 추가` | src/main/ipcRouter.js | recordActivity 훅 5종 | ✅ |
| 200 | `feat(preload): preload.js — arcana.quest 네임스페이스 추가 (getAll·claim·factionRep)` | src/preload/preload.js | arcana.quest | ✅ |
| 201 | `feat(main): index.js — IpcRouter에 questSystem 전달` | src/main/index.js | questSystem 전달 | ✅ |

---

### 5-E 런처 UI (퀘스트 탭)

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 202 | `feat(ui): QuestPanel.js — 퀘스트 패널 컴포넌트 (파벌 평판·필터·진행바·보상 수령)` | src/renderer/launcher/components/QuestPanel.js | 파벌바, 타입 필터, 진행도 카드, claim | ✅ |
| 203 | `feat(ui): index.html — quest 탭 버튼·패널·QuestPanel.js 스크립트 추가` | src/renderer/launcher/index.html | 탭 버튼 + 패널 div + script 태그 | ✅ |
| 204 | `feat(ui): launcher.js — renderQuestTab() 추가 및 quest 탭 케이스 등록` | src/renderer/launcher/launcher.js | renderQuestTab, setupTabs quest case | ✅ |

---

## Phase 6 — 온라인

> **완료 기준:** 회원가입/로그인 후 펫 동기화, 랭킹 조회, 다른 유저와 교배 신청, PvP 자동 배틀, 친구 추가·펫 방문이 가능하다.

---

### 6-A 서버 기반 설정

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 205 | `feat(server): 서버 기반 설정 — package.json·DB 초기화·마이그레이션 2종` | server/ | sql.js DB, users + online 스키마 | ✅ |

---

### 6-B 서버 인증

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 206 | `feat(server): 인증 시스템 — config·JWT 미들웨어·register·login 라우터` | server/config.js · middleware/auth.js · routes/auth.js | bcryptjs 해싱, JWT 발급 | ✅ |

---

### 6-C 서버 기능 라우터

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 207 | `feat(server): 기능 라우터 4종 — save·ranking·breeding·battle·friends` | server/routes/ | 5개 라우터 파일 | ✅ |
| 208 | `feat(server): server/index.js — Express 서버 진입점, 라우터 등록 및 DB 자동 저장` | server/index.js | 진입점 + 30초 DB 플러시 | ✅ |

---

### 6-D 클라이언트 연결

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 209 | `feat(client): ApiService.js + OnlineSystem.js — HTTP 클라이언트 및 온라인 기능 시스템` | src/game/services/ · systems/ | Node.js http 모듈 래퍼, 온라인 기능 전체 | ✅ |
| 210 | `feat(world): gameWorld.js — OnlineSystem 인스턴스화` | src/main/gameWorld.js | onlineSystem 필드 + init | ✅ |
| 211 | `feat(ipc): ipcRouter·index·preload — OnlineSystem 주입 및 online:* IPC 핸들러 등록` | ipcRouter.js · index.js · preload.js | 16개 IPC 핸들러 + arcana.online | ✅ |

---

### 6-E 런처 UI (온라인 탭)

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 212 | `feat(ui): OnlinePanel.js + index.html + launcher.js — 온라인 탭 UI` | components/OnlinePanel.js + index.html + launcher.js | 인증·랭킹·교배·배틀·친구 5섹션 | ✅ |

---

## 요약

| 그룹 | 커밋 수 | 내용 |
|------|--------|------|
| Phase 0~5 (완료) | 206 | Core Loop ~ 스토리/퀘스트 |
| 6-A~6-E | 8 | 서버, 인증, 라우터, 클라이언트, 온라인 탭 UI |
| **Phase 6 합계** | **8** | |

> **문서 갱신 이력:** 아래 Phase 7~8은 2026-08-28 기준 `git log`를 근거로 사후 정리됨.
> 개발 당시 실시간으로 체크되지 않고 커밋만 쌓인 구간이라, 앞선 Phase들보다 한 행에
> 여러 세부 변경을 묶어 정리했다 (원 커밋 메시지는 `git log --oneline`으로 확인 가능).

---

---

## Phase 7 — 장비·세력·히든엔딩·PvP 시즌 (문서 미기록분 사후 정리)

> **완료 기준:**
> 케어/전투/탐사 활동이 친밀도에 반영되고, 히든 진화 조건이 세분화된다.
> 장비를 착용·강화하고 세트 효과를 받을 수 있다.
> Luxis/Noctis 세력 평판·영혼동화도가 스토리 선택과 연동되어 히든 엔딩(카오스) 조건을 추적한다.
> 70구역(7단계×10속성) 몬스터/보스/히든스테이지가 존재한다.
> T2 혼합종 91종 + 옴니렉스 히든 엔딩 트랙이 동작한다.
> PvP 시즌제 랭킹이 온라인 탭에 표시된다.

---

### 7-A 친밀도·사망·히든진화 보완 (Phase 1~2 시스템 확장)

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 213 | `fix(pet): tick마다 친밀도 +0.1 자연 증가 추가 (6/hour)` | src/game/systems/PetSystem.js | 시간 경과 친밀도 자연 증가 | ✅ |
| 214 | `fix(hunting): 전투 승리 친밀도 증가` | src/game/systems/HuntingSystem.js | 수동 +1.0 / 자동 +0.3 | ✅ |
| 215 | `fix(explore): 탐사 성공 시 친밀도 +0.5 추가` | src/game/systems/ExplorationSystem.js | 아이템/코인 이벤트 성공 시 | ✅ |
| 216 | `fix(item): 케어 아이템 사용 시 친밀도 증가 추가` | src/game/systems/ItemSystem.js | happy+0.5·hunger+0.3·clean+0.2 | ✅ |
| 217 | `feat(skill): unlockForStage 헬퍼 추가` | src/game/systems/SkillSystem.js | 진화 단계별 스킬 일괄 해금 | ✅ |
| 218 | `fix(ipc): 수동 진화 후 스킬 자동 해금` | src/main/ipcRouter.js | evolution:attempt 후 unlockForStage 호출 | ✅ |
| 219 | `fix(quest): 보상 EXP를 LevelSystem 경유 처리` | src/game/systems/QuestSystem.js | 레벨업 정상 반영 | ✅ |
| 220 | `fix(world): onTick 자동진화 후 스킬해금·QuestSystem DI 수정` | src/main/gameWorld.js | LevelSystem 주입 순서 정정 | ✅ |
| 221 | `feat(item): life_charm·revive_stone·dark_evo_crystal 효과 구현` | src/game/systems/ItemSystem.js | 생명의부적·부활석·암흑진화석 | ✅ |
| 222 | `feat(combat): 사망 시 생명의 부적/부활석 자동 소비` | src/game/systems/CombatSystem.js | HP1 생존 / HP50% 부활 | ✅ |
| 223 | `feat(data): stage 2·3에 히든 진화 조건 추가` | src/game/data/characters.js | 친밀도90 / 사냥50+1시간 (전 속성) | ✅ |
| 224 | `feat(evolution): checkHiddenConditions 3종 구현` | src/game/systems/EvolutionSystem.js | 진화 후 캐릭터 이름 자동 적용 | ✅ |
| 225 | `feat(world): onTick 히든 진화 조건 분기 추가` | src/main/gameWorld.js | tick마다 히든조건 판정 | ✅ |
| 226 | `feat(ipc): 수동 진화 히든 분기 + dark_evolve 스킬 자동 해금` | src/main/ipcRouter.js | confirm_hidden 파라미터 처리 | ✅ |
| 227 | `fix(breeding): breed() 반환값에 ok 키 추가` | src/game/systems/BreedingSystem.js | 퀘스트 교배 카운트 집계 수정 | ✅ |
| 228 | `fix(combat): speed 기반 선공권 + 파티시너지 데미지 배율 적용` | src/game/systems/CombatSystem.js | 속도 비교 선공, 시너지 반영 | ✅ |
| 229 | `feat(hunting): partySystem 주입 및 파티 시너지 배율 적용` | src/game/systems/HuntingSystem.js | 사냥 시 시너지 계산 | ✅ |
| 230 | `fix(world): HuntingSystem 생성 시 partySystem 의존성 주입` | src/main/gameWorld.js | DI 누락 수정 | ✅ |
| 231 | `fix(gacha): 고단계 소환 펫에 레벨 누적 성장 스탯 적용` | src/game/systems/GachaSystem.js | 성장등급 반영 | ✅ |
| 232 | `fix(level): 연속 레벨업 시 매 루프마다 펫 최신값 재조회` | src/game/systems/LevelSystem.js | DB 재조회로 스탯 누락 방지 | ✅ |
| 233 | `fix(online): 온라인 교배 자식 펫에 attribute2·parent1_id 저장` | src/game/systems/OnlineSystem.js | 혼합속성/계보 필드 누락 수정 | ✅ |

---

### 7-B 장비 시스템 + 세력 시스템 + 70구역 재설계

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 234 | `feat(db): 007_hidden_equipment — is_hidden·loyalty·장비 테이블` | src/db/migrations/007_hidden_equipment.js | equipment_defs/inventory/slots/enhance_log | ✅ |
| 235 | `feat(db): database.js에 007 마이그레이션 등록` | src/db/database.js | MIGRATIONS 배열 등록 | ✅ |
| 236 | `feat(data): characters.js 전면 확장 — 히든·빛/어둠·혼합·옴니렉스 154개` | src/game/data/characters.js | 캐릭터 엔트리 대량 추가 | ✅ |
| 237 | `feat(data): monsters.js 전면 재작성 — 70구역·220몬스터·상성·히든 에레멘탈` | src/game/data/monsters.js | ZONES_DESIGN 기반 재설계 | ✅ |
| 238 | `feat(data): skills.js 확장 — light/dark·히든트랙·옴니렉스 스킬` | src/game/data/skills.js | passive/buff effect 구조 정의 | ✅ |
| 239 | `feat(data): items.js 확장 — 전투 소모품·장비 재료·상자·세력·스토리 아이템` | src/game/data/items.js | 신규 아이템 카테고리 | ✅ |
| 240 | `docs: 세력·스토리·구역 설계 문서 추가` | FACTION_SYSTEM.md · STORY_DESIGN.md · ZONES_DESIGN.md | + package-lock.json | ✅ |
| 241 | `feat(system): EvolutionSystem — 히든 트랙 분기·유지·has_item 조건·혼합속성` | src/game/systems/EvolutionSystem.js | 조건 유형 확장 | ✅ |
| 242 | `feat(system): CombatSystem — 장비 스탯 합산·패시브(회피·감소·반격·독)` | src/game/systems/CombatSystem.js | equipmentSystem DI | ✅ |
| 243 | `feat(system): SkillSystem — MP 비용·히든단계 해금·혼합속성·진화 자동해금` | src/game/systems/SkillSystem.js | 스킬 해금 로직 확장 | ✅ |
| 244 | `feat(system): EquipmentSystem.js 신규 — 착용·강화·상자열기·세트효과` | src/game/systems/EquipmentSystem.js | equip/unequip/enhance/openBox/getSetBonuses | ✅ |
| 245 | `feat(system): FactionSystem.js 신규 — Luxis/Noctis 평판·영혼동화도·히든엔딩 조건` | src/game/systems/FactionSystem.js | changeRep/gainSoulFusion/checkHiddenEndingConditions | ✅ |
| 246 | `feat(system): HuntingSystem 확장 — 70구역·보스 조우·히든스테이지(0.001%)·세력 접근조건` | src/game/systems/HuntingSystem.js | canAccessZone 연동 | ✅ |
| 247 | `feat(system): ExplorationSystem 확장 — 6종 세력 선택 이벤트·resolveChoice` | src/game/systems/ExplorationSystem.js | 세력 선택 이벤트 테이블 | ✅ |
| 248 | `feat(main): gameWorld — EquipmentSystem·FactionSystem 초기화, tick 연동` | src/main/gameWorld.js | 히든진화·영혼동화도 tick 반영 | ✅ |
| 249 | `feat(main): ipcRouter·index — equipment·faction·탐사선택 IPC 핸들러 등록` | src/main/ipcRouter.js · index.js | 신규 IPC 채널 | ✅ |
| 250 | `feat(ui): EquipmentPanel.js — 장비 슬롯·인벤토리·강화 UI` | src/renderer/launcher/components/EquipmentPanel.js | 장비 탭 UI | ✅ |
| 251 | `feat(ui): FactionPanel.js — 세력 평판·영혼동화도·히든엔딩 조건 UI` | src/renderer/launcher/components/FactionPanel.js | 세력 탭 UI | ✅ |
| 252 | `feat(preload): equipment·faction·explore IPC 노출 추가` | src/preload/preload.js | arcana.equipment / faction / explore | ✅ |
| 253 | `feat(launcher): index.html에 장비·세력 탭 및 패널 스크립트 추가` | src/renderer/launcher/index.html | 탭 버튼 + 스크립트 태그 | ✅ |
| 254 | `feat(launcher): renderEquipmentTab·renderFactionTab 라우팅 추가` | src/renderer/launcher/launcher.js | setupTabs 케이스 등록 | ✅ |
| 255 | `feat(hunting): 히든 스테이지 진입 연출 오버레이 HTML·CSS 추가` | src/renderer/hunting/index.html | 연출 오버레이 마크업 | ✅ |
| 256 | `feat(hunting): showHiddenStageOverlay — 히든 스테이지 결과 연출 로직` | src/renderer/hunting/hunting.js | 연출 트리거 로직 | ✅ |

---

### 7-C 스토리 5챕터 + 세력 선택지

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 257 | `feat(ui): StoryPanel.js — 5챕터 대화 트리·세력 선택지·히든엔딩 분기` | src/renderer/launcher/components/StoryPanel.js | 챕터별 대화·선택지 렌더링 | ✅ |
| 258 | `feat(system): FactionSystem.advanceChapter — 선택지 effects 적용` | src/game/systems/FactionSystem.js | 평판·영혼동화도·혼합구원 반영 | ✅ |
| 259 | `feat(ipc): faction:advance-chapter에 effects 파라미터 추가` | src/main/ipcRouter.js | effects 전달 | ✅ |
| 260 | `feat(preload): advanceChapter에 effects 파라미터 전달` | src/preload/preload.js | arcana.faction.advanceChapter | ✅ |
| 261 | `feat(launcher): index.html에 스토리 탭·StoryPanel 스크립트 추가` | src/renderer/launcher/index.html | 탭 버튼 + 스크립트 태그 | ✅ |
| 262 | `feat(launcher): renderStoryTab 라우팅 추가` | src/renderer/launcher/launcher.js | setupTabs 케이스 등록 | ✅ |

---

### 7-D 상성 정리 + 구역 몬스터 스폰 + 진화 UI

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 263 | `feat(data): attributes.js — light/dark/omni 상성 추가, ATTRS_ALL export` | src/game/data/attributes.js | 10속성 상성 완결 | ✅ |
| 264 | `refactor(data): monsters.js — 상성 계산을 attributes.js로 통합` | src/game/data/monsters.js | ATTRIBUTE_MATCHUP·getMatchupMult 제거 | ✅ |
| 265 | `fix(data): chaosrex_4.nextId = null — 옴니렉스 자동진화 차단` | src/game/data/characters.js | 스토리 이벤트 전용으로 제한 | ✅ |
| 266 | `fix(game): BreedingSystem — breeding_log에 result_species 저장` | src/game/systems/BreedingSystem.js | 결과 종 기록 | ✅ |
| 267 | `feat(db): 008_breeding_species — result_species 컬럼 마이그레이션` | src/db/migrations/008_breeding_species.js · database.js | ALTER TABLE + 등록 | ✅ |
| 268 | `feat(game): CombatSystem — 세트 보너스 전투 스탯 반영` | src/game/systems/CombatSystem.js | equipmentSystem DI | ✅ |
| 269 | `fix(main): gameWorld — equipmentSystem 초기화 순서 수정, 히든진화 자동실행 차단` | src/main/gameWorld.js | 초기화 순서 버그 수정 | ✅ |
| 270 | `feat(game): HuntingSystem — getZoneMonsters() 추가` | src/game/systems/HuntingSystem.js | 티어별 리스폰 딜레이 포함 | ✅ |
| 271 | `feat(renderer): monsterRenderer — clearAll(), respawnMs 기반 리스폰` | src/renderer/hunting/monsterRenderer.js | 구역 전환 시 정리 | ✅ |
| 272 | `feat(renderer): hunting.js — 구역 초기화·변경 시 몬스터 재스폰` | src/renderer/hunting/hunting.js | clearAll 후 재스폰 | ✅ |
| 273 | `feat(preload): hunting.zoneMonsters IPC, evolution.attempt forceType 파라미터` | src/preload/preload.js | IPC 확장 | ✅ |
| 274 | `feat(ui): StatPanel — 진화 시도 버튼 추가` | src/renderer/launcher/components/StatPanel.js | onEvolve 콜백 | ✅ |
| 275 | `feat(ui): launcher — 히든진화 confirm 다이얼로그` | src/renderer/launcher/launcher.js | 히든/일반/취소 선택 | ✅ |
| 276 | `fix(game): ItemSystem — evo_stone 직접사용 차단` | src/game/systems/ItemSystem.js | material_not_consumable 반환 | ✅ |
| 277 | `fix(game): EvolutionSystem — battle_wins WHERE pet_id 추가, 히든진화 evo_stone 소비` | src/game/systems/EvolutionSystem.js | 조건 쿼리·소비 버그 수정 | ✅ |
| 278 | `fix(main): ipcRouter — gacha result.ok→result.pets, confirm_hidden 반환, zone-monsters IPC` | src/main/ipcRouter.js | 응답 형식 정정 | ✅ |
| 279 | (7-D 마무리, 위 항목들과 연속 커밋) | — | — | ✅ |

---

### 7-E T2 혼합종 91종 + 옴니렉스 히든 엔딩

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 280 | `feat(data): attributes.js — omni 속성 전체 배율 2.0으로 상향` | src/game/data/attributes.js | 옴니렉스 밸런스 | ✅ |
| 281 | `feat(data): characters.js — Omnirex(일반·히든) 5단계 전 라인 정의` | src/game/data/characters.js | 옴니렉스 진화 트리 | ✅ |
| 282 | `feat(data): breeding.js — HYBRID_TIER2_RESULTS 91종 완전 정의` | src/game/data/breeding.js | T2 혼합종 결과표 | ✅ |
| 283 | `feat(data): characters.js — T2 혼합종 91종 5단계 자동 생성` | src/game/data/characters.js | 91종 × 5단계 엔트리 | ✅ |
| 284 | `feat(system): BreedingSystem.js — T2·Omnirex 교배 및 스토리 게이트 추가` | src/game/systems/BreedingSystem.js | 교배 조건 확장 | ✅ |
| 285 | `feat(system): EvolutionSystem.js — T2 species 조회 수정 + transformToOmnirex 추가` | src/game/systems/EvolutionSystem.js | 옴니렉스 변환 함수 | ✅ |
| 286 | `feat(ipc): 히든 엔딩 시 chaosrex_4 → omnirex_0 변환 트리거` | src/main/ipcRouter.js | confirm_hidden 확장 | ✅ |
| 287 | `feat(ui): StoryPanel.js — 히든 엔딩 옴니렉스 각성 알림 블록 추가` | src/renderer/launcher/components/StoryPanel.js | 알림 UI | ✅ |
| 288 | `feat(ui): BreedingPanel.js — T2/Omnirex 궁합 표시 및 결과 카드 업데이트` | src/renderer/launcher/components/BreedingPanel.js | 궁합 정보 표시 | ✅ |
| 289 | `feat(ui): PetCard — 사망 펫 시각화 (회색화·사망뱃지·부활안내)` | src/renderer/launcher/components/PetCard.js | 사망 상태 UI | ✅ |
| 290 | `feat(ui): launcher — 사망 펫 선택 차단 (onSelectPet early return)` | src/renderer/launcher/launcher.js | 선택 가드 | ✅ |
| 291 | `feat(faction): canAccessZone — story_ch6 해금 조건 추가` | src/game/systems/FactionSystem.js | post-story 구역 게이트 | ✅ |
| 292 | `feat(data): monsters — tier 8-10 포스트 스토리 구역 추가 (story_ch6 해금)` | src/game/data/monsters.js | 최상위 구역 추가 | ✅ |

---

### 7-F PvP 시즌제

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 293 | `feat(db): 009_pvp — pvp_season·pvp_stats 테이블 생성` | src/db/migrations/009_pvp.js | 시즌·통계 테이블 | ✅ |
| 294 | `feat(db): database.js에 009_pvp 마이그레이션 등록` | src/db/database.js | MIGRATIONS 등록 | ✅ |
| 295 | `feat(game): PvpSystem.js — 시즌 생성·결과 기록·랭킹 조회·시즌 종료` | src/game/systems/PvpSystem.js | getCurrentSeason/recordResult/getRanking/endSeason | ✅ |
| 296 | `feat(main): gameWorld — PvpSystem 초기화 등록` | src/main/gameWorld.js | pvpSystem 필드 | ✅ |
| 297 | `feat(main): ipcRouter — pvp:* IPC 채널 등록 및 배틀 결과 시즌 자동 기록` | src/main/ipcRouter.js | pvp 핸들러 | ✅ |
| 298 | `feat(preload): pvp IPC 채널 노출 (currentSeason·ranking·endSeason)` | src/preload/preload.js | arcana.pvp | ✅ |
| 299 | `feat(ui): OnlinePanel — PvP 시즌 섹션 추가 (시즌 랭킹 표시)` | src/renderer/launcher/components/OnlinePanel.js | 시즌 랭킹 UI | ✅ |
| 300 | `fix(ui): StoryPanel — choices 없는 챕터(프롤로그)에 '계속하기' 버튼 추가` | src/renderer/launcher/components/StoryPanel.js | 프롤로그 진행 버그 수정 | ✅ |

---

### 7-G 온라인 서버 안정화 패치

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 301 | `fix(OnlinePanel): 무승부 표시, Promise .catch 추가, 선택자 id화, myPet 스냅샷 스탯 포함` | src/renderer/launcher/components/OnlinePanel.js | UI 오류 처리 보강 | ✅ |
| 302 | `fix(server/ranking): 유효하지 않은 category 파라미터 400 반환` | server/routes/ranking.js | 입력 검증 | ✅ |
| 303 | `fix(server/auth): JWT 만료와 위조 에러를 구분해서 응답` | server/middleware/auth.js | 에러 응답 세분화 | ✅ |
| 304 | `fix(server): CORS를 localhost 전용으로 제한` | server/index.js | CORS 보안 강화 | ✅ |
| 305 | `fix(server/auth): 이메일 형식 검증 추가 및 중복 save() 호출 제거` | server/routes/auth.js | 입력 검증·중복 제거 | ✅ |
| 306 | `fix(server/config): JWT_SECRET 미설정 시 경고 로그 출력` | server/config.js | 설정 누락 경고 | ✅ |
| 307 | `fix(server/breeding): 교배 신청 트랜잭션 처리 및 price 음수 검증 추가` | server/routes/breeding.js | 트랜잭션·검증 보강 | ✅ |
| 308 | `fix(server/db): PRAGMA user_version 구조분해 안전하게 수정` | server/db.js | 안전한 구조분해 | ✅ |
| 309 | `fix(server/save): 빈 pets 배열 전송 시 서버 데이터 전체 삭제 방지` | server/routes/save.js | 빈 배열 가드 | ✅ |
| 310 | `fix(server/battle): calcPower 연산자 우선순위 수정 및 무승부 결과 처리 추가` | server/routes/battle.js | 연산자 우선순위·무승부 처리 | ✅ |
| 311 | `fix(online): 교배 성공 시 자식 펫을 로컬 DB에 저장` | src/game/systems/OnlineSystem.js | 로컬 동기화 누락 수정 | ✅ |

---

## 요약

| 그룹 | 커밋 수 | 내용 |
|------|--------|------|
| 7-A 친밀도·사망·히든진화 보완 | 21 | Phase 1~2 시스템 확장 |
| 7-B 장비·세력·70구역 재설계 | 23 | EquipmentSystem·FactionSystem 신규 |
| 7-C 스토리 5챕터 | 6 | StoryPanel, 세력 선택지 |
| 7-D 상성 정리·구역 스폰·진화 UI | 17 | 리팩터·버그수정 다수 |
| 7-E T2 혼합종·옴니렉스 히든엔딩 | 13 | 91종 혼합종, 옴니렉스 변환 |
| 7-F PvP 시즌제 | 8 | PvpSystem 신규 |
| 7-G 서버 안정화 패치 | 11 | 보안·검증·트랜잭션 버그수정 |
| **Phase 7 합계** | **99** | |

---

---

## Phase 8 — 소환사 시스템 + 월드맵 (문서 미기록분 사후 정리)

> **완료 기준:**
> 게임 시작 흐름이 시작화면 → 소환사 생성(이름·외형) → 월드맵으로 진행된다.
> 소환사가 레벨/EXP/성향/스탯 투자를 가진 별도 엔티티로 존재한다.
> 마을 허브(`TownScreen`, 고정 메뉴 그리드) 대신 타일 기반 `WorldScreen`(BFS 경로탐색, NPC 대화,
> 맵 출구 이동, 야생배틀 트리거)으로 탐험한다.
> town/forest1/arena 3개 맵이 존재하며 야생 배틀존과 PvP 아레나를 포함한다.
>
> **주의:** `TownScreen.js`(src/renderer/launcher/components/TownScreen.js)는 8-C에서
> `WorldScreen`으로 완전히 대체되었고, 현재 `index.html`/`launcher.js`에서 더 이상
> 참조되지 않는 죽은 코드다. 정리 대상.

---

### 8-A 소환사 시스템 도입 (마을 허브 방식)

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 312 | `feat(db): 010_summoner — summoner·one_time_events 테이블` | src/db/migrations/010_summoner.js | 소환사·1회성 이벤트 테이블 | ✅ |
| 313 | `feat(game): SummonerSystem — 소환사 생성·무료 소환 (T1 3% 히든)` | src/game/systems/SummonerSystem.js | createSummoner/rollFreeGacha | ✅ |
| 314 | `feat(main): gameWorld — SummonerSystem 초기화 등록` | src/main/gameWorld.js | summonerSystem 필드 | ✅ |
| 315 | `feat(main): ipcRouter — summoner:* IPC 채널 등록 (get·create·free-gacha)` | src/main/ipcRouter.js | summoner 핸들러 | ✅ |
| 316 | `feat(preload): summoner IPC 채널 노출 (get·create·freeGacha)` | src/preload/preload.js | arcana.summoner | ✅ |
| 317 | `feat(ui): TownScreen.js — 마을 허브 (NPC 미르린·무료소환·메뉴그리드)` | src/renderer/launcher/components/TownScreen.js | *(8-C에서 대체됨)* | ✅ |
| 318 | `feat(ui): index.html — screen 마운트 포인트·game-ui 래퍼·마을 버튼 추가` | src/renderer/launcher/index.html | screen-start/create/world 구조 | ✅ |
| 319 | `feat(ui): launcher.js — 게임 시작 플로우 재설계 (시작→소환사생성→마을→게임UI)` | src/renderer/launcher/launcher.js | showStartScreen/showSummonerCreate | ✅ |
| 320 | `fix(summon): 무료 소환 히든 풀을 빛(루시나)·어둠(노크티아) 2종으로 수정` | src/game/systems/SummonerSystem.js | FREE_GACHA_HIDDEN | ✅ |
| 321 | `feat(ui): StartScreen.js — 게임 시작 화면 (ARCANA 타이틀·시작하기 버튼)` | src/renderer/launcher/components/StartScreen.js | 최초 진입 화면 | ✅ |
| 322 | `feat(ui): SummonerCreate.js — 소환사 생성 화면 (이름 입력·DB 저장)` | src/renderer/launcher/components/SummonerCreate.js | 이름 입력 폼 | ✅ |

---

### 8-B 소환사 확장 (레벨·외형·스탯투자)

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 323 | `feat(db): 011_summoner_stats — 소환사 레벨/외형/스탯/맵상태 테이블` | src/db/migrations/011_summoner_stats.js | summoner_stats·map_state 테이블 | ✅ |
| 324 | `feat(db): database.js에 011_summoner_stats 마이그레이션 등록` | src/db/database.js | MIGRATIONS 등록 | ✅ |
| 325 | `feat(game): SummonerSystem — 레벨/EXP/성향/스탯투자/맵상태 추가` | src/game/systems/SummonerSystem.js | addExp/investStat/setPersonality/getMapState | ✅ |
| 326 | `feat(main): ipcRouter — 소환사 외형/성향/스탯/맵상태 IPC 채널 추가` | src/main/ipcRouter.js | summoner 핸들러 확장 | ✅ |
| 327 | `feat(preload): summoner IPC 채널 확장 (외형·성향·스탯·맵상태)` | src/preload/preload.js | arcana.summoner 확장 | ✅ |
| 328 | `feat(ui): SummonerCreate — 외형 4종 Canvas 미리보기 선택 추가` | src/renderer/launcher/components/SummonerCreate.js | Canvas 외형 미리보기 | ✅ |

---

### 8-C 월드맵 (WorldEngine/WorldScreen — TownScreen 대체)

| # | 커밋 메시지 | 파일 | 변경 내용 | 완료 |
|---|------------|------|----------|------|
| 329 | `feat(data): maps/town.js — 마을 타일맵 20×15 (NPC·출구 정의)` | src/game/data/maps/town.js | 마을 타일맵 데이터 | ✅ |
| 330 | `feat(world): WorldEngine.js — 타일 렌더러·이동·카메라·BFS 경로탐색` | src/renderer/world/WorldEngine.js | 타일 기반 이동 엔진 | ✅ |
| 331 | `feat(world): WorldScreen.js — 월드맵 화면 컴포넌트 (HUD·NPC대화·출구이동)` | src/renderer/world/WorldScreen.js | 월드맵 화면 셸 | ✅ |
| 332 | `feat(main): ipcRouter — world:get-map IPC 채널 추가` | src/main/ipcRouter.js | 맵 데이터 반환 | ✅ |
| 333 | `feat(preload): world.getMap 채널 노출` | src/preload/preload.js | arcana.world.getMap | ✅ |
| 334 | `feat(ui): index.html — screen-world 추가·WorldEngine/WorldScreen 스크립트 로드` | src/renderer/launcher/index.html | 스크립트 태그 추가 | ✅ |
| 335 | `feat(ui): launcher.js — TownScreen 대신 WorldScreen으로 흐름 전환` | src/renderer/launcher/launcher.js | showWorldScreen 도입 | ✅ |
| 336 | `fix(world): WorldEngine — 맵 경계 출구 감지 로직 수정` | src/renderer/world/WorldEngine.js | 경계 판정 버그 수정 | ✅ |
| 337 | `feat(data): maps/forest1.js — 야생 숲 1구역 (야생풀밭·배틀설정·출구)` | src/game/data/maps/forest1.js | 야생 배틀존 맵 | ✅ |
| 338 | `feat(data): maps/arena.js — 소환사 아레나 (PvP 배틀존)` | src/game/data/maps/arena.js | PvP 아레나 맵 | ✅ |
| 339 | `feat(world): WorldEngine — 야생풀밭 tile10·배틀 트리거·시각 장식` | src/renderer/world/WorldEngine.js | 야생 배틀 인카운터 로직 | ✅ |
| 340 | `feat(world): WorldScreen — 메뉴 오버레이·야생배틀 처리·null맵 폴백` | src/renderer/world/WorldScreen.js | 메뉴 그리드(12탭)·인카운터 처리 | ✅ |
| 341 | `feat(ui): launcher — WorldScreen onOpenTab 콜백 연결` | src/renderer/launcher/launcher.js | 메뉴 → game-ui 탭 연결 | ✅ |
| 342 | `fix(overlay): PixiJS v8 ES 모듈로 전환 — 전역 PIXI 참조 오류 수정` | src/renderer/overlay/overlay.js | 데스크톱 오버레이 별도 모듈 (펫이 바탕화면 위를 걷는 기능, 월드맵과 공존) | ✅ |
| 343 | `fix(world): WorldScreen — innerHTML+= 버그 수정·_el 선행 할당` | src/renderer/world/WorldScreen.js | canvas 노드 파괴 버그 수정 | ✅ |

---

## 요약

| 그룹 | 커밋 수 | 내용 |
|------|--------|------|
| 8-A 소환사 도입 (마을 허브) | 11 | SummonerSystem, StartScreen, TownScreen(이후 대체) |
| 8-B 소환사 확장 | 6 | 레벨/외형/스탯투자/맵상태 |
| 8-C 월드맵 (TownScreen 대체) | 15 | WorldEngine·WorldScreen, town/forest1/arena 맵 |
| **Phase 8 합계** | **32** | |

---

## 전체 커밋 현황 (2026-08-28 기준)

| Phase | 커밋 수 | 상태 |
|-------|--------|------|
| 0 기반 설계 | 6 | ✅ |
| 1 Core Loop | 60 | ✅ |
| 2 성장+런처 | 58 | ✅ |
| 3 사냥터+전투 | 56 | ✅ |
| 4 교배+파티 | 14 | ✅ |
| 5 스토리+퀘스트 | 13 | ✅ |
| 6 온라인 | 8 | ✅ |
| 7 장비·세력·히든엔딩·PvP (사후 정리) | 99 | ✅ |
| 8 소환사+월드맵 (사후 정리) | 32 | ✅ |
| **합계** | **346*** | |

\* `git log --oneline | wc -l` 기준 실제 총 커밋 수는 425개. 위 346개는 COMMIT_PLAN.md에
번호가 매겨진 커밋만 집계한 것이며, 나머지 ~79개는 병합/사소한 오타수정 등 계획에 없던
잡다한 커밋이거나 위 표에서 여러 개를 한 행으로 묶어 정리한 결과다. 정확한 전체 이력은
`git log --oneline`을 기준으로 삼는다.
