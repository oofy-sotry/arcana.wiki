# 사냥 흐름 개편 — 진행 현황 (2026-10-03)

> 사용자 플레이 피드백: "한 번 잡고 나가고, 이동하고, 싸우는 게 아니라 한 화면에서 계속 되는 것 같다."
> 조사 결과 사냥 화면의 몬스터와 실제 전투가 서로 연결돼 있지 않았다. 아래 3가지를 모두 하기로 결정했다.
> 백엔드와 배선은 끝났고, **렌더러(사냥 화면) 작업이 남아 있다.**

---

## 배경 — 개편 전 동작 (v0.2.2 기준)

| 상황 | 실제 동작 |
|---|---|
| 사냥 화면에서 몬스터와 부딪힘 | 로그에 `👾 ○○ 출현!`만 찍힘. 전투 없음 |
| 공격(Space) | 부딪힌 몬스터가 아니라 **구역의 무작위 몬스터**와 즉시 계산 전투 (보스 30%) |
| 이김 | 화면의 몬스터가 사라지지 않음 (`MonsterRenderer.removeMonster`가 어디서도 호출 안 됨) |
| 숲 풀밭 야생 조우 | 그 숲 몬스터가 아니라 일반 사냥 화면(추천 구역)이 열림 |
| 끝나는 시점 | 에너지가 떨어질 때까지 한 화면에 계속 머무름 |

## 목표 (3가지 모두 진행)

1. **야생 조우:** 숲 풀밭에서 만나면 그 맵 tier의 몬스터 **1마리**와 전투하고, 이기거나 지거나 도망치면 **자동으로 원래 자리로 복귀**한다.
2. **사냥터:** 화면에서 **부딪힌 바로 그 몬스터**와 싸운다. 이기면 그 몬스터가 사라졌다가 리스폰된다.
3. **턴 연출:** 결과가 한 번에 나오지 않게, 전투 턴 로그를 재생하면서 HP 바가 한 턴씩 줄고 데미지 숫자가 뜨게 한다.

---

## ✅ 완료 (8커밋, 테스트 90개 통과)

| 커밋 | 파일 | 내용 |
|---|---|---|
| `0fd4386` | `src/game/systems/CombatSystem.js` | 전투 결과에 `petMaxHp`, `monsterMaxHp` 포함 (턴 연출용) |
| `8291c84` | `src/game/systems/HuntingSystem.js` | `processManualBattle(pet, zoneId, monsterId)` — `monsterId`를 주면 그 몬스터와 전투. 다른 구역 몬스터면 `'이 구역의 몬스터가 아닙니다'`. 히든 스테이지 판정은 그대로 |
| `19e9606` | `src/game/systems/HuntingSystem.js` | `rollWildEncounter(tiers)` — tier가 맞고 접근 가능한 구역 중 하나를 고르고, 그 구역 몬스터 1마리(보스 10%) → `{ zoneId, monsterId }` 또는 `null` |
| `857631c` | `test/huntingSystem.test.js` | 지정 몬스터 전투, 보스 지정, 타 구역 거부, 야생 조우 tier, 빈 결과 테스트 5개 (DB는 require 캐시 스텁) |
| `07eb76b` | `src/main/windowManager.js` | `showHuntingIn(win, query)` — `loadFile(..., { query })`로 조우 정보 전달 |
| `66d6cf1` | `src/main/ipcRouter.js` | `hunting:manual-battle`에 `monsterId` 전달. `hunting:open`이 `{ encounterTiers }`를 받으면 `rollWildEncounter` 후 `?zone=…&monster=…`로 사냥 페이지를 엶 |
| `1392dfd` | `src/preload/preload.js` | `hunting.manualBattle({ petId, zoneId, monsterId })`, `hunting.open({ encounterTiers })` |
| `267efa9` | `src/renderer/world/WorldScreen.js` | 풀밭 조우 시 `hunting.open({ encounterTiers: config.tiers })` |

**현재 동작은 하위 호환이다.** `hunting.js`가 아직 query를 읽지 않아서 화면 동작은 v0.2.2와 같다. 따라서 이 상태로 빌드해도 깨지지 않는다.

---

## ⏳ 남은 작업 (렌더러) — 파일당 1커밋 원칙

### 1. `src/renderer/hunting/combatUI.js` — 턴 재생 연출
- `async playBattle(result, { onTurn })` 추가
  - `result.petMaxHp` / `result.monsterMaxHp`로 HP 바를 초기화한다.
  - `result.log`의 각 항목을 `{ actor: 'pet'|'monster', damage, isCrit, dodged }` 순서대로 재생한다.
  - 펫 턴은 적 HP를, 몬스터 턴은 내 HP를 깎는다. `onTurn(entry)`를 콜백해서 스프라이트 연출과 연결한다.
- 턴 간격: `min(350ms, 4000ms / 턴 수)`. 턴이 많아도(최대 200) 4초 안에 끝나게 한다.
- `showResult` 기존 동작은 유지한다(자동 사냥 등에서 사용).

### 2. `src/renderer/hunting/monsterRenderer.js` — 몬스터 연출과 지정 스폰
- `checkCollision`이 콜백에 `data`와 함께 **`sprite`**도 넘기게 한다. 그래야 그 몬스터를 제거할 수 있다.
- `spawnMonster(data, { x, y })`: 위치를 지정할 수 있게 한다(조우 모드에서 펫 앞에 배치).
- `flash(sprite)`: 피격 시 잠깐 빨갛게 틴트한다.
- `floatText(x, y, text, color)`: 데미지 숫자가 떠오르다가 사라지게 한다.
- 이긴 몬스터는 기존 `removeMonster(sprite)`로 제거한다(티어별 딜레이 후 리스폰).

### 3. `src/renderer/hunting/hunting.js` — 전투 흐름 (핵심)
- 상태 추가: `mode`에 `'battle'`을 추가한다. 전투 중에는 펫 이동, 충돌, 버튼을 잠근다.
- **사냥터 모드 (query 없음)**
  - 몬스터와 충돌하면 그 몬스터와 자동으로 전투에 들어간다.
  - 흐름: `manualBattle({ petId, zoneId, monsterId })` → `combatUI.playBattle` → 이기면 `removeMonster`, 지면 펫을 화면 중앙으로 되돌린다.
  - Space나 공격 버튼: 반경 약 80px 안의 가장 가까운 몬스터와 전투한다. 없으면 `"몬스터에게 가까이 가세요"`를 안내한다.
- **조우 모드 (`URLSearchParams`에 `zone` + `monster`)**
  - 구역 선택, 자동 사냥 버튼, 탐사를 숨긴다. 상단에 `"야생의 ○○이(가) 나타났다!"`를 표시한다.
  - 그 몬스터 1마리만 펫 앞에 스폰한다. 리스폰은 하지 않는다.
  - 공격하면 전투 → 결과 표시 → **약 1.5초 뒤 `hunting.close()`로 자동 복귀**한다. 도망(Esc)은 즉시 복귀한다.
  - 몬스터 정보: `hunting.zoneMonsters({ zoneId })`에서 id로 찾는다(이름, 속성, 보스 여부).
  - 에너지 부족 등 에러가 나면 메시지를 보여주고 복귀 버튼만 남긴다.
- 히든 스테이지 응답(`result.hiddenStage`)은 기존 오버레이 흐름을 유지한다.

### 4. `src/renderer/hunting/index.html` — 필요하면
- 조우 배너용 요소(`#encounter-banner`)를 추가한다. 숨길 요소에는 id가 이미 있다(`zone-select`, `btn-mode-auto`, `btn-mode-manual`, `btn-explore`).

### 5. 검증 → 배포
- **E2E 하네스로 실제 앱 검증** (방법은 아래 "검증 방법" 참고)
  - 사냥터: 몬스터에 붙어 전투 → 이기면 그 스프라이트가 사라지는지, 리스폰되는지
  - 조우: `hunting.open({ encounterTiers: [1,2,3] })` → 몬스터 1마리 → 공격 → 자동 복귀(URL이 `launcher/index.html`로 돌아오는지)
  - 도망하면 즉시 복귀하는지
  - 클라이언트 로그(`userData/logs/arcana.log`)에 `[error]`가 0건인지
- 오프스크린 캡처로 연출 스크린샷을 확인한다.
- `npm test` 통과 → `package.json` 0.2.3 커밋 → `npx electron-builder --win --x64` → push → `gh release create win-client-v0.2.3`

---

## 검증 방법 (재사용)

- **실행:** `WAYLAND_DISPLAY=wayland-0 XDG_RUNTIME_DIR=/run/user/1000 npx electron --no-sandbox --ozone-platform=wayland <하네스.js>`
- **하네스 구성:** `app.setPath('userData', 임시폴더)` → `require('src/main/index.js')` → `BrowserWindow`로 `launcher/index.html`을 연다. 그다음 `executeJavaScript`로 버튼을 클릭하거나 IPC를 호출한다.
- **화면 캡처:** VM 화면이 잠겨 있으면 `capturePage`가 멈춘다. 창을 `webPreferences.offscreen: true, show: false`로 만들어야 캡처된다.
- **Windows 빌드:** `WINEPREFIX=/home/oofy/.wine64 WINEDEBUG=-all npx electron-builder --win --x64`

---

## 이번 세션에 함께 처리된 것 (참고)

- **v0.2.0:** 서버 주소를 앱 안에서 설정하는 통합 빌드
- **v0.2.1:** 자동사냥 패배 시 영구 사망 제거, 최대 HP 스탯이 1로 덮어써지던 버그 수정, 기존 펫 복구 마이그레이션 014, 추천 사냥터(★/불리), 사냥 화면을 같은 창에서 전환, 서버 요청 로그와 `/client-log`, 클라이언트 로그 파일(`%APPDATA%\Arcana\logs\arcana.log`)
- **v0.2.2:** 이미지 없는 몬스터, 펫, NPC를 `PixelSprite` 도트로 표시

## 미결정 / 보류

- 아이템 **"죽음 방지"**와 **"자동 부활"**: 펫이 더 이상 죽지 않아서 효과가 없어졌다. 다른 효과로 바꿀지 뺄지 결정이 필요하다.
- 마을 건물 **문**: 장식뿐이고 내부 맵이 없다. 건물 용도(상점, 회복소, 길드 등)를 정해야 한다.
- 구버전 Release(`win-client-v0.1.0`, `win-client-friends-v0.1.0`) 정리 여부
