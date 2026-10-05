# 사냥 흐름 개편 — 완료 (2026-10-05, v0.2.3)

> 사용자 플레이 피드백: "한 번 잡고 나가고, 이동하고, 싸우는 게 아니라 한 화면에서 계속 되는 것 같다."
> 조사 결과 사냥 화면의 몬스터와 실제 전투가 서로 연결돼 있지 않았다. 아래 3가지를 모두 하기로 결정했다.
> 백엔드·배선(2026-10-03)과 렌더러(2026-10-05)까지 모두 끝났고 **`win-client-v0.2.3`으로 배포했다.**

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

## ✅ 렌더러 (2026-10-05, 7커밋)

| 커밋 | 파일 | 내용 |
|---|---|---|
| `9338557` | `src/renderer/hunting/combatUI.js` | `playBattle(result, { onTurn })` — 턴 로그를 `min(350ms, 4000ms / 턴 수)` 간격으로 재생, 턴마다 HP 바 감소. 펫 반격(`counter`)도 몬스터 HP에 반영. 로그에 없는 지속 피해 때문에 어긋난 마지막 HP는 결과(won/lost)에 맞춤 |
| `23e30af` | `src/renderer/hunting/monsterRenderer.js` | 충돌 콜백에 `sprite` 전달, `spawnMonster(data, {x, y})`, `removeMonster(sprite, { respawn: false })`, `flash(sprite)`, `floatText(x, y, text, color)` |
| `8c56eef` | `src/renderer/hunting/hunting.js` | 사냥터: 부딪힌 몬스터 또는 Space로 반경 80px 안 가장 가까운 몬스터와 전투, 턴 연출(번쩍임·데미지 숫자·MISS·치명타 `!`), 전투 중 잠금, 이기면 제거·리스폰, 지면 펫 중앙 복귀 |
| `d4120a0` | `src/renderer/hunting/index.html` | 조우 배너 `#encounter-banner`, 구역 라벨 `#zone-label` |
| `a678170` | `src/renderer/hunting/index.html` | 잠긴(disabled) 버튼·선택창 흐리게 표시 |
| `3d9daa1` | `src/renderer/hunting/hunting.js` | 조우 모드(`?zone=&monster=`): 배너, 구역·자동·탐사 숨김, 1마리 펫 앞 스폰(리스폰 없음), 전투 후 1.5초 뒤 자동 복귀, 도망 즉시 복귀, 에러 시 공격 버튼 숨김, 히든 스테이지는 "계속하기"를 누르면 복귀 |
| `1c07e33` | `package.json` | version 0.2.3 |

**설계에서 바뀐 점**
- `mode`에 `'battle'`을 넣지 않고 별도 `inBattle` 플래그로 잠갔다. `mode`는 탐사 IPC에 그대로 넘어가는 값이기 때문이다.
- `knockBack` 추가: 몬스터가 살아 있는 채로 전투가 끝나면(승부 안 남, 에너지 부족 에러 등) 펫을 48px 떼어놓는다. 겹친 채로 끝나면 곧바로 다시 충돌 전투가 나서 에너지가 연달아 빠지기 때문이다.

**검증 (실제 Electron, 격리 세이브)**
- 사냥터: 근처 몬스터 없음 안내 → 공격 → 전투 중 잠금 → 승리 → 그 스프라이트 제거 → 3마리로 리스폰. 충돌로도 전투 진입
- 조우: `hunting.open({ encounterTiers: [1,2,3] })` → 배너·숨김·1마리·턴 연출 → 런처로 자동 복귀. 도망 → 즉시 복귀
- `arcana.log`의 `[error]` 0건, 콘솔 에러 0건, `npm test` 90개 통과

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

- **야생 조우 밸런스**: 숲1 조우 tier가 `[1, 2, 3]`이라 시작 펫이 tier 3 몬스터(예: 기류 타이탄, HP 226)를 만나 한 턴 1 데미지를 주고 50을 받아 일방적으로 질 수 있다. `rollWildEncounter`가 펫 레벨이나 추천 구역을 반영하게 할지 결정이 필요하다.
- 아이템 **"죽음 방지"**와 **"자동 부활"**: 펫이 더 이상 죽지 않아서 효과가 없어졌다. 다른 효과로 바꿀지 뺄지 결정이 필요하다.
- 마을 건물 **문**: 장식뿐이고 내부 맵이 없다. 건물 용도(상점, 회복소, 길드 등)를 정해야 한다.
- 구버전 Release(`win-client-v0.1.0`, `win-client-friends-v0.1.0`) 정리 여부
