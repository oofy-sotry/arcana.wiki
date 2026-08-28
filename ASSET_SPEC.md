# 그래픽 에셋 스펙 (2026-08-28)

> 목적: 지금 게임에 실제 그림이 하나도 없는 상태([[ROADMAP]] Phase 8 "남은 작업 후보" #1)를
> 해결하기 위해, 코드가 실제로 요구하는 이미지 목록·규격·네이밍을 정리한다.
> 완성된 파일은 이 문서의 네이밍 규칙대로 전달하면 코드 연결(배선) 작업만 남는다.

**⚠️ 기존 아트 스타일 문서 확인 결과:** 저장소 전체 히스토리(현재 `main`, 리셋 이전 커밋,
`legacy/tamagotchi` 브랜치)와 모든 설계 문서를 뒤져봤지만, 스프라이트 해상도·화풍·포맷을
정의한 별도 문서는 존재하지 않았다. 유일하게 남아있는 단서는 [[GDD]] 1장의
"디지몬 + 포켓몬 + 유희왕 혼합" 세계관 문구와, 6장의 진화 단계 명칭
(유년기→성장기→완전체→궁극체→전설체 — 디지몬 진화 단계 용어를 그대로 사용)뿐이다.
아래 "아트 스타일 가이드"는 이 단서들을 근거로 **새로 제안**하는 것이며, 확정된 기존
가이드를 복원한 것이 아니다 — 방향이 다르면 언제든 조정 가능.

---

## 아트 스타일 가이드 (제안)

| 항목 | 방향 |
|------|------|
| 전반 톤 | 포켓몬(귀엽고 명료한 실루엣) + 디지몬(단계가 올라갈수록 갑옷/기계/근육 등 디테일 증가) + 유희왕(강한 개체·전설체는 카드 몬스터급 위압감) |
| 진화 단계별 변화 | 유년기: 둥글고 단순한 실루엣, 아기 몬스터 느낌 → 전설체: 뿔·날개·장식 추가, 복잡하고 위협적인 실루엣 |
| 속성 표현 | 색상 팔레트로 속성을 즉시 알아볼 수 있게 (아래 "속성별 팔레트" 표 참조) |
| 히든 트랙 | 같은 속성 일반 트랙보다 더 어둡고 날카로운 변형 (같은 실루엣 계열 유지 권장 — 나중에 팔레트 스왑으로도 대응 가능하도록) |
| 혼합 속성 | 두 속성 모티프가 함께 보이는 디자인 (예: 증기(불+물)는 화염+수증기 모티프 동시 표현) |
| 배경 | 없음 — 투명 PNG |
| 시점 | 정면 또는 3/4 시점 정지 포즈 1컷 (현재 코드에 걷기 애니메이션 프레임 로직 없음 — 정지 이미지로 충분) |

### 속성별 팔레트 (코드에 이미 정의된 색상 — `WorldEngine.js`/`monsterRenderer.js` 참조)

| 속성 | 색상 코드 | 속성 | 색상 코드 |
|------|----------|------|----------|
| 불🔥 fire | `#e74c3c` | 번개⚡ thunder | `#f1c40f` |
| 물💧 water | `#3498db` | 얼음❄️ ice | `#aed6f1` |
| 바람🌪️ wind | `#2ecc71` | 독☠️ poison | `#8e44ad` |
| 땅🌍 earth | `#d35400` | 드래곤🐉 dragon | `#ff6b35` |
| 빛✨ light | (미정 — 흰/금색 계열 제안) | 어둠🌑 dark | (미정 — 보라/검정 계열 제안) |

---

## 1. 에레멘탈(캐릭터) 스프라이트 — 총 617종

`src/game/data/characters.js`의 각 진화 단계 = 별도 이미지 1장. 파일명은 **캐릭터 ID 그대로**
(코드와 직접 매칭되어 배선이 쉬움).

### Tier 1 — 필수 (82종)

| 그룹 | ID 패턴 | 수량 | 예시 |
|------|---------|------|------|
| 일반트랙 8속성 × 5단계 | `{attr}_0`~`{attr}_4` | 40 | `fire_0.png`(플리크) ~ `fire_4.png`(인페르노스) |
| 히든트랙 8속성 × 4단계 | `{attr}_1H`~`{attr}_4H` | 32 | `fire_1H.png`(이그나론) ~ `fire_4H.png`(에루프티오스) |
| 빛/어둠 × 5단계 | `light_0`~`light_4`, `dark_0`~`dark_4` | 10 | `light_0.png`(루시나), `dark_0.png`(노크티아) |

attr = `fire, water, wind, earth, thunder, ice, poison, dragon`

### Tier 2 — 혼합속성 14종 × 5단계 (70종)

| ID 패턴 | 종 (조합) |
|---------|-----------|
| `steamar_0`~`_4` | 증기 (불+물) |
| `magmaron_0`~`_4` | 마그마 (불+얼음) |
| `helflaron_0`~`_4` | 지옥화 (어둠+불) |
| `stormtidex_0`~`_4` | 폭풍해 (번개+물) |
| `acidrax_0`~`_4` | 산성 (독+물) |
| `sandorrex_0`~`_4` | 사막폭풍 (땅+바람) |
| `venomstrix_0`~`_4` | 독풍 (독+바람) |
| `metalrox_0`~`_4` | 금속 (땅+번개) |
| `frostoltex_0`~`_4` | 극한폭풍 (얼음+번개) |
| `glacidrax_0`~`_4` | 빙결룡 (드래곤+얼음) |
| `sacrotox_0`~`_4` | 신성독 (빛+독) |
| `venomrex_0`~`_4` | 독룡 (드래곤+독) |
| `shadowrex_0`~`_4` | 암흑룡 (어둠+드래곤) |
| `chaosrex_0`~`_4` | 카오스 (어둠+빛, 최강 혼합) |

### Tier 3 — 옴니렉스 (10종)

`omnirex_0`~`_4` (일반), `omnirex_0_hidden`~`_4_hidden` (히든, 균열 테마)

### Tier 4 — T2 2차 혼합종 (455종, 보류 권장)

코드에서 `HYBRID_TIER2_RESULTS`(91종) 기반으로 **런타임에 자동 생성**됨 (`characters.js` 하단
`_buildT2()` 참조). ID 패턴은 `{species}_{0~4}` (예: 91종 각각 3~4속성 조합). 91×5=455장은
손그림으로 비현실적인 규모 — Tier 1~3(162종) 완료 후, 이 구간은 베이스 스프라이트 +
색상/파츠 합성 같은 절차적 방식으로 대체하는 걸 권장한다.

---

## 2. 몬스터 스프라이트 — 총 310종

`src/game/data/monsters.js` 기준. ID 패턴 = `{attr}_{tier}_a` / `_b` / `_boss`, 히든은 `{attr}_hidden`.

| 우선순위 | 범위 | ID 패턴 | 수량 |
|------|------|---------|------|
| 1순위 | tier 1~3 (초반 접근 구역) | `{attr}_1_a`~`{attr}_3_boss` | 90 |
| 2순위 | tier 4~7 | `{attr}_4_a`~`{attr}_7_boss` | 120 |
| 3순위 | tier 8~10 (story_ch6 해금 후) | `{attr}_8_a`~`{attr}_10_boss` | 90 |
| 4순위 | 히든 에레멘탈 10속성 | `{attr}_hidden` | 10 |

attr = 10속성 전체 (`light`/`dark` 포함, 티어 스탯 1.2배 적용된 희귀 몬스터).
각 티어마다 `_a`(일반1) / `_b`(일반2, 5% 강함) / `_boss`(3배 스탯) 3장 세트.

---

## 3. 아이템 아이콘 — 27종

`src/game/data/items.js` 기준. 파일명 = 아이템 ID.

| 분류 | ID | 수량 |
|------|-----|------|
| 진화/생명 | `life_charm`, `revive_stone`, `evo_stone`, `dark_evo_crystal` | 4 |
| 케어 소모품 | `pet_food`, `pet_soap`, `happy_toy`, `energy_potion` | 4 |
| 전투 소모품 | `hp_potion_s`, `hp_potion_l`, `mp_potion`, `attack_serum`, `defense_serum`, `speed_serum` | 6 |
| 강화 재료 | `enhance_stone`, `enhance_crystal`, `enhance_jewel` | 3 |
| 장비 상자 | `equip_box_normal`, `equip_box_rare`, `equip_box_epic`, `equip_box_legendary` | 4 |
| 세력/스토리 | `luxis_pendant`, `noctis_pendant`, `neutral_crystal`, `sealed_crystal`, `omnirex_fragment`, `soul_amplifier` | 6 |

---

## 4. 장비 아이콘 — ⚠️ 보류 (데이터 없음)

`EquipmentSystem`이 참조하는 `equipment_defs` 테이블에 실제 장비 정의가 하나도 없다
(마이그레이션에 테이블만 생성, 시드 데이터 삽입 코드 없음 — 지금 상태로 장비 상자를 열면
에러가 난다). 몇 종의 무기/방어구/장신구가 필요한지는 이 데이터부터 채워야 확정된다.
→ 이미지 작업 2순위로 미루고, 다음 작업 항목("배선 안 된 기능")에서 데이터부터 정의할 것.

---

## 5. 소환사(플레이어) 외형 — 4종

`src/renderer/launcher/components/SummonerCreate.js` 기준. 지금은 동일 도형에 색상만
다른 플레이스홀더 (`male_a`=검은머리/빨강로브, `male_b`=흰머리/파랑로브,
`female_a`=갈색머리/초록로브, `female_b`=보라머리/보라로브).

| ID | 파일명 |
|----|--------|
| male_a | `summoner_male_a.png` |
| male_b | `summoner_male_b.png` |
| female_a | `summoner_female_a.png` |
| female_b | `summoner_female_b.png` |

---

## 6. 맵 타일 — 7종

`src/game/data/maps/*.js` 기준, 48×48px, seamless(이어붙였을 때 이음새 안 보이게).

| 타일 | 파일명 | 설명 |
|------|--------|------|
| 잔디 | `tile_grass.png` | 기본 바닥 |
| 나무 | `tile_tree.png` | 장애물 |
| 물 | `tile_water.png` | 장애물 |
| 길 | `tile_path.png` | 이동로 |
| 건물벽 | `tile_wall.png` | 마을/아레나 건물 외벽 |
| 건물입구 | `tile_door.png` | 건물 문 |
| 야생풀밭 | `tile_wild.png` | 전투 발생 지역 (숲 맵 전용) |

NPC(미르린, 아레나 마스터)는 현재 이모지(🧙)라 필수 아님 — 원하면 공용 NPC 프레임 1~2종 추가 가능.

---

## 7. UI

트레이 아이콘 1개(`tray_icon.png`)만 실제로 쓰인다. 나머지 UI는 전부 이모지 — 지금은 불필요.

---

## 파일 규격 요약

| 항목 | 규격 |
|------|------|
| 캐릭터/몬스터/소환사 | 정사각형 PNG, 투명배경, 256×256px 권장, 정지 포즈 1컷 |
| 맵 타일 | 48×48px PNG, seamless |
| 아이템 아이콘 | 정사각형 PNG, 투명배경, 64×64px 권장 |
| 파일명 | 위 표의 ID/파일명 그대로 (코드와 매칭되어 배선 작업이 단순해짐) |

## 전달 방법 (제안 폴더 구조)

```
assets/sprites/characters/{characterId}.png   (예: fire_0.png)
assets/sprites/monsters/{monsterId}.png       (예: fire_1_a.png)
assets/items/{itemId}.png                     (예: life_charm.png)
assets/sprites/summoner/{appearanceId}.png    (예: summoner_male_a.png)
assets/ui/tiles/{tileName}.png                (예: tile_grass.png)
```

## 우선순위 요약 (현실적 1차 목표)

Tier 1 캐릭터(82) + 몬스터 1순위(90) + 맵타일(7) + 소환사(4) = **183장**으로
기본 8속성 육성·진화·초반 사냥 루프가 실제 그림으로 돌아간다.

| 순번 | 범위 | 수량 | 누적 |
|------|------|------|------|
| 1차 | 캐릭터 Tier1 + 몬스터 tier1-3 + 맵타일 + 소환사 | 183 | 183 |
| 2차 | 캐릭터 Tier2(혼합14종) + 몬스터 tier4-7 + 아이템 27종 | 217 | 400 |
| 3차 | 캐릭터 Tier3(옴니렉스) + 몬스터 tier8-10+히든 | 110 | 510 |
| 4차 (보류) | 캐릭터 Tier4(T2 91종) — 절차적 생성 검토 | 455 | 965 |
