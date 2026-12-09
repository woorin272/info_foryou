# 디자인 슬롯

| 슬롯 | 설명 | 전체 스냅샷 |
|---|---|---|
| slot1 | 하늘색 바탕 · 크림/더스티블루 띠 · 남색 포인트 (2026-12-09) | designs/slot1.html |
| slot2 | 연두 수채화 · 클로버·점선 곡선·종이비행기 장식 (2026-12-09) | designs/slot2.html |
| slot3 | slot2 구성 + 차분한 세이지 팔레트 #FCF7EC #D5E4CF #AFC2AE #9BA79C, 네잎클로버 (2026-12-09) | designs/slot3.html |

전환 방법: index.html 맨 위 `<html lang="ko" data-design="slot2">`의 값을 바꾼다.
- `data-design="slot1"` → slot2 전용 CSS(`<style id="design-slot2">`)가 꺼지고 slot1 모습으로 돌아간다.
- `data-design="slot2"` → 연두 디자인.
- `data-design="slot3"` → 세이지 그린 디자인(slot2 장식 공유 + `<style id="design-slot3">`).
내용(공고·지원 목록·기능)은 두 슬롯이 공유하므로 전환해도 최신 내용이 유지된다.
