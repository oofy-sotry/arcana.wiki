# 다음 작업 계획 (2026-08-28)

> [[ASSET_SPEC]](그래픽 에셋)는 사용자가 별도로 진행 중이라 이 문서에서 제외.
> 나머지 항목을 **중요도(먼저 안 고치면 게임이 깨지거나 사용자를 속이는 정도) ×
> 시급성** 기준으로 P0~P3 4단계로 나눴다. 각 항목은 현재 상태(문제) → 설계 방향 →
> 예상 작업 단위 순으로 정리했다. 작업 단위는 [[COMMIT_RULES]]의 최소 단위 원칙
> (함수 하나·기능 하나·코드 한 줄)을 따른다.

---

## P0 — 지금 플레이하면 바로 깨지는 버그 (최우선)

### P0-1. 장비 시스템이 사실상 작동 안 함 — `equipment_defs` 데이터 없음

**문제:** `EquipmentSystem.openBox()`가 `equipment_defs` 테이블에서 등급·슬롯에 맞는
장비를 찾는데, 이 테이블에 애초에 데이터를 넣는 코드가 저장소 어디에도 없다.
지금 상태로 장비 상자를 열면 `해당 등급·슬롯 장비 정의가 없습니다` 에러만 난다.
[[FACTION_SYSTEM]]·[[GDD]] 어디에도 구체적 장비 목록은 정의돼 있지 않음 — 데이터
설계 자체가 빠져있던 것.

**설계 방향:**
1. 슬롯(weapon/armor/accessory) × 등급(normal/rare/epic/legendary) 조합을 최소
   1개씩은 채워서 장비 상자가 항상 결과를 낼 수 있게 한다 (3슬롯 × 4등급 = 최소 12종).
2. 세트 효과(2개 이상 착용 시 스탯 보너스, `EquipmentSystem.getSetBonuses()`)를
   살리려면 `set_id`가 겹치는 아이템이 최소 2개(예: weapon+armor 한 세트) 필요 —
   epic/legendary 등급부터 세트 개념 도입을 제안 (normal/rare는 단품으로 충분).
3. `stats_json`은 이미 `GRADE_STAT_MULT`(1.0/1.5/2.2/3.5, `EquipmentSystem.js`)가
   있으니 기본 스탯(공격/방어/속도 등)에 이 배율을 곱한 값으로 역산하면 밸런스가
   자동으로 맞는다.
4. 시드 데이터는 새 마이그레이션(`012_equipment_seed.js`)으로 넣는다 — 기존
   `007_hidden_equipment.js`는 스키마만 만들었으니 건드리지 않는다.

**예상 작업 단위:** 슬롯×등급 기본 세트 설계(문서) → 마이그레이션 파일 생성 →
INSERT 12~20행 추가 → `database.js` 등록 → 실제 상자 개봉 동작 확인. 5~6개 커밋.

---

### P0-2. 숲 맵 동쪽 출구가 존재하지 않는 맵(`forest2`)으로 연결됨

**문제:** `src/game/data/maps/forest1.js`의 동쪽 출구 3곳이 `targetMap: 'forest2'`를
가리키는데, `src/game/data/maps/` 폴더에는 `town.js`/`forest1.js`/`arena.js` 3개뿐이고
`forest2.js`는 없다. `WorldScreen._handleExit()`이 `world:get-map`으로 `forest2`를
요청하면 `null`이 오고, `_loadMap`이 실패 시 `town`으로 폴백하긴 하지만("if (!mapData)
mapData = await this._loadMap('town')") 이건 `_initEngine`에만 있는 폴백이고
`_handleExit`에는 그 폴백이 없다 (`if (!mapData) return` — 출구를 눌러도 그냥
아무 반응 없이 멈춤). 사용자 입장에서는 "숲 동쪽 끝에서 이동이 안 되는 버그"로 보인다.

**설계 방향 (택1):**
- (A, 단기) `forest2` 출구를 일단 막는다 — 목적지를 `null`로 두고 NPC 대사처럼
  "더 나아갈 수 없다" 안내만 표시, 또는 출구 타일 자체를 벽으로 바꿔서 애초에
  도달 불가능하게.
- (B, 중기) `forest2.js`를 실제로 만든다 — `forest1.js`와 같은 구조(야생풀밭 tier
  4~6 정도)로 확장, [[ZONES_DESIGN]]의 레벨 구간표를 참고해 다음 단계 사냥터로 연결.

(A)를 먼저 해서 버그부터 없애고, (B)는 콘텐츠 확장(P2권역)에서 다시 다룬다.

**예상 작업 단위:** (A) `_handleExit`에 `mapData` null 가드 추가 + `forest2` 출구를
막힌 벽 타일로 교체. 2개 커밋.

---

## P1 — UI엔 있는데 실제로는 작동하지 않는 기능 (사용자 기만적 버그)

### P1-1. 소환사 스탯 투자(`investStat`)가 아무 효과도 없음

**문제:** 런처 UI 어딘가에서 스탯 포인트를 투자하면 `summoner_stats` 테이블에
저장은 되지만(`battle_bonus`/`growth_bonus`/`hidden_bonus`/`party_bonus`/
`speed_bonus`/`debuff_bonus`/`boss_bonus`/`explore_bonus`), 이 값을 읽어서 실제
계산에 쓰는 코드가 `CombatSystem`/`LevelSystem`/`HuntingSystem`/`ExplorationSystem`/
`PartySystem` 어디에도 없다.

**설계 방향:** 필드 이름이 이미 어느 시스템에 꽂혀야 할지 말해주고 있으니, 그대로
매핑한다.

| 스탯 | 적용 위치 | 제안 효과 |
|------|----------|----------|
| `battle_bonus` | `CombatSystem.calcDamage` | 공격 데미지 +N%/포인트 |
| `growth_bonus` | `LevelSystem.calcStatGrowth` | 레벨업 스탯 증가량 +N%/포인트 |
| `hidden_bonus` | `EvolutionSystem.checkHiddenConditions` | 히든 조건 임계값 완화 |
| `party_bonus` | `PartySystem` 시너지 계산 | 시너지 배율 +N%/포인트 |
| `speed_bonus` | `CombatSystem` 선공권 계산 | 속도 스탯 +N/포인트 |
| `debuff_bonus` | `CombatSystem` 패시브(감소/독 등) | 디버프 효과 +N%/포인트 |
| `boss_bonus` | `HuntingSystem`/`CombatSystem` (isBoss 판정 시) | 보스 상대 데미지 +N%/포인트 |
| `explore_bonus` | `ExplorationSystem` | 드롭률 +N%/포인트 |

`gameWorld.js`에서 각 시스템에 `summonerSystem`을 DI로 주입하고, 각 시스템이
`summonerSystem.getSummonerStats(id)[statKey] || 0`을 계수로 곱하는 식으로 통일하면
한 번에 8개 다 처리 가능 — 다만 최소 단위 원칙상 스탯 하나 배선 = 커밋 하나로 쪼갠다.

**예상 작업 단위:** 스탯 8종 × (읽어오는 배선 1커밋) = 최대 8개 커밋. 효과 배율(N%)은
먼저 1~2개(`battle_bonus`, `growth_bonus`)로 감을 잡고 나머지에 동일 패턴 적용 권장.

---

### P1-2. 세력 평판 티어의 개별 효과가 실제로는 연결 안 됨

**문제:** [[FACTION_SYSTEM]] 설계서가 제안한 "50+ 시 빛/어둠 펫 출생확률 +5%",
"70+ 세력 전용 상점", "90+ 히든 스킬 해금"이 실제로는 `getTierInfo()`가 문자열
(`basic`/`normal`/`advanced`/`divine`)만 반환하고, 이 문자열을 소비해서 실제 효과를
바꾸는 코드가 없다. 지금 유일하게 쓰이는 곳은 `HuntingSystem.canAccessZone()`
구역 게이트뿐이다.

**설계 방향:**
- 출생확률 보정은 `SummonerSystem.rollFreeGacha()`/`GachaSystem`의 히든 풀 추첨
  확률에 `factionSystem.getTierInfo('luxis'/'noctis')`를 반영 — 이미 `FREE_GACHA_HIDDEN
  = ['light_0', 'dark_0']`로 후보가 나뉘어 있으니, 평판이 높은 쪽으로 가중치만
  옮기면 된다.
- 90+ 히든 스킬 해금은 `SkillSystem.unlockForStage`처럼 조건부 해금 함수를 하나
  추가해서 `getTierInfo().tier === 'divine'`일 때 호출.
- 70+ 세력 전용 상점은 **P2의 상점 시스템이 먼저 있어야 함** — 지금은 보류.

**예상 작업 단위:** 출생확률 반영 1~2커밋, 히든 스킬 해금 1커밋. 상점 연동은 P2-3
완료 후 별도.

---

### P1-3. 스토리 4장 "충성도별 동료 이탈" 로직 없음

**문제:** [[GDD]] 3장과 [[FACTION_SYSTEM]]이 명시한 "충성도 30 미만 → 아르카 영향으로
배신(파티 이탈)" 분기가 `FactionSystem.advanceChapter()`에는 없다. `loyalty` 컬럼과
조정 로직(`ExplorationSystem`의 `faction_choice`)은 있지만, 4장 진입 시 그 값을
검사해서 실제로 무언가 하는 코드가 없다.

**설계 방향:** `FactionSystem.advanceChapter(4, effects)` 호출 시점에 파티 펫
전체의 `loyalty`를 조회해서:
- 70+: 그대로 유지
- 30~70: `PartySystem`에 "설득 필요" 플래그를 세우고 StoryPanel에서 미니 이벤트로
  처리 (기존 `resolveChoice` 패턴 재사용 가능)
- 30 미만: `PartySystem.removeFromParty()` 호출 + `evolution_log`류 로그 테이블에
  이탈 기록

**예상 작업 단위:** `resolveChapter4Loyalty()` 함수 추가(1) → `advanceChapter`에서
챕터4 진입 시 호출(1) → 이탈 처리(1) → StoryPanel에 결과 안내 UI(1). 4개 커밋.

---

## P2 — 콘텐츠/시스템 확장 (게임은 돌아가지만 기획에 있던 게 없음)

### P2-1. 도감(Collection) UI

**문제:** [[ROADMAP]] Phase 4 계획에 있었으나 미구현. 617종(향후 927종) 캐릭터를
정리해서 볼 화면이 없다.

**설계 방향:** `GachaPanel`/`PetCard`처럼 런처 탭 하나 추가. 데이터는 이미
`characters.js`에 다 있으니 신규 시스템 불필요 — `PetSystem.getAllPets()`로 보유
목록을 뽑고, `characters.js` 전체 키와 대조해서 "미보유는 실루엣만" 식으로 렌더링.
[[ASSET_SPEC]]의 캐릭터 이미지가 어느 정도 채워진 뒤 작업하는 게 효율적 (지금
만들어도 플레이스홀더만 보임).

### P2-2. 상점(Shop) UI + EconomySystem

**문제:** [[GDD]] 19장 경제 시스템 설계(코인 획득/소각 밸런스)가 소비처 절반만
구현됨 — 가챠·강화·교배 비용은 있지만 "상점에서 직접 구매"할 화면이 없다.

**설계 방향:** 신규 `EconomySystem.js` 없이, 기존 `ItemSystem`/`EquipmentSystem`에
`buyItem(petId, itemId)` 함수 하나씩 추가하는 정도로 충분 (코인 차감 후 기존
`addItem`/`openBox` 재사용). UI는 `ItemPanel`에 "구매" 탭 추가.

### P2-3. 알림 시스템 (OS 알림)

**문제:** [[GDD]] 23장에 배고픔/행복도 임계값 알림, 진화 가능 알림 등이 정의돼
있으나 코드에 `Notification` API 호출이 전혀 없다.

**설계 방향:** Electron `Notification` 모듈은 별도 패키지 설치 없이 바로 쓸 수 있음.
`gameWorld.js`의 60초 tick에서 이미 컨디션을 계산하고 있으니, 그 결과를 보고
임계값을 넘는 순간 IPC로 렌더러에 알리는 대신 **main 프로세스에서 직접
`new Notification(...)`** 호출하는 게 가장 간단.

### P2-4. `forest2.js` 등 사냥터 구역 확장

P0-2에서 임시로 막아둔 출구를 실제 콘텐츠로 채우는 작업. [[ZONES_DESIGN]] 레벨
구간표 기준으로 진행.

---

## P3 — 기술 부채·정리·문서 정합성 (당장 플레이엔 영향 없음)

### P3-1. `TownScreen.js` 죽은 코드 삭제

`WorldScreen`으로 완전히 대체됨, `index.html`/`launcher.js` 어디서도 참조 안 함.
삭제만 하면 되는 가장 쉬운 항목 — 원하면 바로 처리 가능.

### P3-2. 테스트 코드 도입

`package.json`에 `test` 스크립트도 프레임워크도 없음. 다만 이 세션(샌드박스) 환경
자체에 Node.js 런타임이 설치돼 있지 않아서 지금 당장은 테스트 실행 여부를 이
환경에서 검증할 수 없다는 점 참고 — 실제 개발 머신에는 Node가 있는지 먼저 확인
필요. 순수 로직(`formula.js`, `time.js`, `LevelSystem` 등 Electron 비의존 모듈)부터
Node 내장 `node:test`로 스모크 테스트 추가를 제안 (별도 패키지 설치 불필요).

### P3-3. 서버 `ws`(WebSocket) 미사용 패키지 정리 또는 실시간 PvP 결정

지금 PvP는 서버가 스탯을 즉시 비교해서 판정하는 방식(`calcPower`)이라 `ws`가
실제로 쓰이지 않는다. 결정 필요: (A) 정말 실시간 대전을 만들 것인지, (B) 지금
방식을 유지하고 `package.json`에서 `ws` 의존성을 제거할 것인지 — 이건 기능
결정이라 사용자 확인 후 진행.

### P3-4. GDD 개념 정리 — 소환사 vs 계약자, 월드맵 vs 데스크톱 오버레이

[[GDD]] 25.5/25.6에 이미 문제 제기는 해뒀음 — "소환사"가 18장의 "계약자"를
대체하는 개념인지, 월드맵(런처 내부 탐험)과 데스크톱 오버레이(펫이 바탕화면을
걷는 연출)가 왜 둘 다 있는지 결론이 안 나 있다. 코드를 더 고치기 전에 **사용자가
직접 결정**해야 하는 항목 — 결정되면 GDD 문구만 정리하면 끝.

---

## 요약 표

| 우선순위 | 항목 수 | 성격 |
|---------|--------|------|
| P0 | 2 | 크래시/논펑셔널 버그 — 최우선 |
| P1 | 3 | UI엔 있는데 효과 없는 기능 — 사용자 기만적 |
| P2 | 4 | 기획에 있었으나 미구현된 콘텐츠/시스템 |
| P3 | 4 | 기술부채·테스트·문서정합성 — 당장 급하지 않음 |

**추천 순서: P0-1 → P0-2 → P1-1 → P1-2 → P1-3 → (P3-1 아무때나 끼워넣기 좋음) →
P2 순차 진행 → P3 나머지.**
