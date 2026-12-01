# BNB(하단 탭) 활성 아이콘 모션

M-TOS 시안 v2.2의 하단 탭 모션 원본 코드입니다. 선택된 탭의 오각형 배지 아이콘이 반복해서 움직입니다.

## 파일 구성

| 탭 | 활성 아이콘 | 비활성 아이콘 | 모션 CSS | 반복 주기 |
|---|---|---|---|---|
| 발견 | discover-on.svg | discover-off.svg | discover.css | 2.84초 |
| 바로주문 | quick-order-on.svg | quick-order-off.svg | quick-order.css | 8.52초 |
| 검색 | search-on.svg | search-off.svg | search.css | 8.52초 |
| 식단관리 | meal-plan-on.svg | meal-plan-off.svg | meal-plan.css | 8.52초 |
| 주문내역 | orders-on.svg | orders-off.svg | orders.css | 2.84초(오각형) · 8.52초(아이콘) |
| 마이 | my-on.svg | my-off.svg | my.css | 8.52초 |

- `bnb-base.css`: 하단 탭 바 기본 스타일(높이 89px, 6칸, 선택 시 라벨 위치 등)입니다.
- `preview.html`: 6개 탭을 눌러 모션을 확인하는 미리보기입니다. 브라우저로 바로 열 수 있습니다.

## 사용 방법

1. 각 탭 버튼 안에 `-on.svg`(활성)와 `-off.svg`(비활성) SVG를 인라인으로 넣습니다. `<img>`로 넣으면 CSS 모션이 적용되지 않습니다.
2. 선택된 탭 버튼에 `aria-current="page"`를 붙입니다. 활성 SVG(`svg.on`)만 보이고 모션이 재생됩니다.
3. 탭을 바꿀 때 모션이 처음부터 다시 시작되도록, 속성을 지운 뒤 다시 붙입니다(미리보기 스크립트 참고).
4. 탭별 CSS의 클래스 이름(예: `.s0`, `.dsr1`, `.search5tx`)은 SVG 안의 클래스와 짝입니다. 이름을 바꿀 때는 SVG와 CSS를 함께 바꿉니다.

## 지켜야 할 점

- 동작 줄이기(`prefers-reduced-motion: reduce`) 설정 시 모든 아이콘 모션을 멈춥니다. 각 CSS 파일 끝에 들어 있습니다.
- 아이콘 색은 시안 값(#2E3A4F, 라임 #CAF18F 계열)이 SVG에 직접 들어 있습니다. 색 변수로 바꿀 경우 가이드 컬러 변수 이름을 따릅니다.
- 비활성 탭 라벨은 #4E5560 SemiBold 12px, 활성 탭 라벨은 #2E3A4F Bold 12px입니다(bnb/12 스타일).
