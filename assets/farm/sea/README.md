# 수족관 바다 모델 — chess(WILD CROWN) 재활용

- 출처: `D:/chess/public/packs/legend/sea/` (chess 커밋 36058bf 「망망대해의 모래섬」 2026-11-02 · 같은 사용자의 로컬 TRELLIS 생성물) — 복사 시점 chess HEAD faffc85.
- 2026-12-04 사용자: "chess 프로젝트 보면 체스판 배경에 산호초, 해양생물들 많아.. 참조하거나 재활용해봐".
- 검사: Khronos glTF-Validator 2.0.0-dev.3.10 — 10개 모두 오류 0 · 경고 0 · 확장 없음. 삼각형: 물고기 4종 3,000 · 거북 5,000 · 만타 2,500 · 산호(_isle 감량판) 1,500~2,500.
- 수족관이 열렸을 때만 불러온다(`src/farm/farm-scene.js` SEA_MODELS). 헤엄은 chess `src/fx/reefLife.js` 의 방식(종마다 인스턴스 메시 하나 · 정점 셰이더로 꼬리 흔들기)을 참조해 새로 썼다.
