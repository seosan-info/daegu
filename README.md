# daegu — 대구 통합생활정보 허브

https://seosan-info.github.io/daegu/

대구 8개 구·군 생활정보로 들어가는 통합 허브입니다. 2026-12-14에 기존 대구광역시 단일 사이트에서 허브로 전환했습니다.

## 구·군 (8곳)
| 구·군 | 저장소 | 상태 |
|---|---|---|
| 중구 | seosan-info/daegu-junggu | 운영 중 |
| 동구 | seosan-info/daegu-donggu | 운영 중 |
| 서구 | seosan-info/daegu-seogu | 운영 중 (2026-12-20) |
| 남구 | seosan-info/daegu-namgu | 운영 중 (2026-12-20) |
| 북구 | seosan-info/daegu-bukgu | 운영 중 (2026-12-20) |
| 수성구 | seosan-info/daegu-suseong | 운영 중 (2026-12-20) |
| 달서구 | seosan-info/daegu-dalseo | 운영 중 (2026-12-21) |
| 달성군 | seosan-info/daegu-dalseong | 운영 중 (2026-12-21) |

## 구성
- `index.html` — 허브(지역 카드 8곳, 상단 `🔥 오늘의 실시간 쿠팡 핫딜` 띠배너, 하단 8개 권역 이동)
- `guide/` — 기존 대구 생활정보 가이드(동별 136곳 포함). 허브 전환 전 주소를 그대로 유지해 검색 유입을 잃지 않게 했습니다.
- `guide/{hospital,mart,sports}/` — 목록이 2MB를 넘던 병의원·약국(5,656)·마트·편의점(2,934)·운동·체육(2,738)은 2026-12-14에 구·군별 하위 목록(`guide/hospital/suseong-gu/` 식 9곳)으로 나눴습니다. 상위 주소는 구·군 링크와 미리보기를 두는 요약 페이지로 200을 유지합니다(최대 1.01MB).
- 가이드 재생성은 `tools/gen_guide.py`가 허브 전환 전 `index.html`의 `const DATA`를 읽습니다. 재생성 시에는 `git show c8697c6:index.html > index.html`(임시 사본)로 자료를 되살린 뒤 `python3 tools/gen_guide.py --repo <사본>`으로 돌리고, 상단 표기(`← 대구 통합생활정보 열기`)만 다시 맞춥니다.
- `sitemap.xml` — 허브 + 가이드 146개 URL
- 상단 허브 진입 시 `?me=1`·`?notrack=1` 파라미터는 지역 사이트로 그대로 승계됩니다.

## 데이터
- 병의원·약국: 건강보험심사평가원 「전국 병의원 및 약국 현황」
- 버스: 국토교통부 TAGO
- 축제·공연: 대구문화예술진흥원 「이달의 대구 문화행사」
