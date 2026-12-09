# Goo Smart Mirror — 이미지 안내

`assets/mirror/` 의 파일은 빌드 시 `dist/assets/mirror/` 로 복사되어
`https://www.chicplay.net/assets/mirror/<파일명>` 로 서빙됩니다.

- 페이지 소스: `src/smart-mirror/index.html`
- 배포 경로: `/_preview/goo-smart-mirror-e62649f615/` (비공개, noindex)
- 원본: `~/Downloads/smart/web_assets/` · 최적화는 PIL(contain/cover + JPEG)로 처리

## 현재 연결된 이미지 (모두 실제 이미지)
| 파일                  | 화면 / 슬롯              | 처리                        |
|-----------------------|-------------------------|-----------------------------|
| `hero_room.jpg`       | 히어로 데스크톱 풀블리드 | 2000×1070 JPEG (원본 4365×2336) · og/twitter 미리보기도 이 이미지 |
| `hero_room_mobile.jpg`| 히어로 모바일(사람+미러 크롭) | 1200×1036 JPEG (원본 좌측 62% 크롭) |
| `device.jpg`          | (현재 미사용 — 구 히어로 렌더) | 보관용. 다른 곳에서 재사용 가능 |
| `recommend_outfit.jpg`| 02 추천 중앙 착장       | 600×800 cover (얼굴 포함)  |
| `bg_outfit.jpg`       | 01 대기 ‘내 아웃핏’ 배경 | 720×964 cover (얼굴 포함)  |
| `shop_product.jpg`    | 06 쇼핑 상품            | 500×500 흰 배경 contain    |
| `closet1..9.jpg`      | 04 옷장 썸네일 9장      | 228×228 흰 배경 contain    |

`closet7`(라이트 블루 셔츠)·`closet9`(아이보리 와플)·`closet8`(블랙 더블 재킷)은
06 쇼핑의 ‘내 옷 3벌과 코디’ 미니 썸네일로 재사용됩니다.

## 브랜드/저작권 처리 메모
- 옷장 원본 11장 중 **AC/DC 밴드 티셔츠**와 **아디다스 트레포일 니트**는 제3자 로고가
  커서 썸네일 9장에서 제외함(나머지 9장이 화면 라벨과 1:1로 맞음).
- **배경 착장(`bg_outfit.jpg`)에 아디다스 로고가 보이며, 대기 화면의 기본 배경으로 노출됩니다**
  (사용자 지시로 기본 삽입). 거울(검정) 모드로 바꾸려면 화면의 ‘배경’ 토글을 누르면 됩니다.
- 쇼핑 상품명은 실제 브랜드 대신 “예시 브랜드”로 중립화됨.
- 추천/배경 착장에는 실제 인물 얼굴이 포함됨(사용자 승인하에 포함).

## 교체 방법
`src/smart-mirror/index.html` 에서 `data-slot` 또는 `src="/assets/mirror/..."` 로 찾아
같은 파일명으로 덮어쓰거나 `<img src>` 를 바꾸면 됩니다.
