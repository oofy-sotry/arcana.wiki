# 아르카나 (Arcana) 위키

> Electron 기반 데스크톱 육성/수집 RPG — 설계 문서 모음

이 위키는 저장소 `docs/` 폴더의 설계 문서를 옮겨온 것입니다. 원본은 계속
[`docs/`](https://github.com/oofy-sotry/arcana/tree/main/docs)에도 남아 있으며,
앞으로 문서를 갱신할 때는 두 곳 중 한 곳을 기준으로 정하는 것을 권장합니다.

---

## 📋 기획 · 설계

- **[[GDD]]** — 게임 디자인 문서. 세계관, 속성, 진화, 전투, 경제 등 전체 게임 시스템의 기준 문서. 25장에 2026-08-28 기준 구현 현황 갱신 포함.
- **[[ARCHITECTURE]]** — 아키텍처 설계서. 프로세스 구조, DB 스키마, IPC 규칙, 폴더 구조.
- **[[FACTION_SYSTEM]]** — 세력(Luxis/Noctis) 시스템 설계 + 실제 구현과의 차이 메모.
- **[[STORY_DESIGN]]** — 스토리 설계 (Pokemon × Digimon × Yu-Gi-Oh 세계관, 5챕터 + 히든 엔딩).
- **[[ZONES_DESIGN]]** — 사냥터 구역 설계 (70구역 = 7레벨대 × 10속성).

## 🗺️ 진행 관리

- **[[ROADMAP]]** — 전체 Phase 로드맵 (0~8), 완료 기준, Phase 간 의존성.
- **[[COMMIT_PLAN]]** — 커밋 단위 개발 체크리스트. 지금까지의 모든 Phase가 이 문서에 줄 단위로 기록됨.
- **[[COMMIT_RULES]]** — 커밋 메시지/단위 작성 규칙.

---

## 현재 상태 (2026-08-28 기준)

| Phase | 이름 | 상태 |
|-------|------|------|
| 0 | 기반 설계 | ✅ |
| 1 | Core Loop | ✅ |
| 2 | 성장 + 런처 | ✅ |
| 3 | 사냥터 + 전투 | ✅ |
| 4 | 수집 + 교배 + 파티 | ✅ |
| 5 | 스토리 + 퀘스트 | ✅ |
| 6 | 온라인 | ✅ |
| 7 | 장비·세력·히든엔딩·PvP 시즌 | ✅ |
| 8 | 소환사 + 월드맵 | ✅ |

상세 내용과 남은 작업 후보는 **[[ROADMAP]]** Phase 8 절, **[[GDD]]** 25장을 참조하세요.

핵심 소스: [`src/`](https://github.com/oofy-sotry/arcana/tree/main/src) ·
[`server/`](https://github.com/oofy-sotry/arcana/tree/main/server) ·
[메인 README](https://github.com/oofy-sotry/arcana#readme)
