# guseok_stay — link page

`@guseok_stay` 인스타그램 프로필에 연결하는 공개 링크 모음 페이지입니다.

- 주소: https://yukino-89.github.io/guseok-stay/
- 구성: 단일 `index.html` (외부 이미지·스크립트 없음, Pretendard 폰트만 CDN 사용)

## 숙소·링크 추가하기

`index.html` 아래쪽 `<script>` 안의 `LINKS` 객체만 수정하면 됩니다.

- `LINKS.eSIM` — 일본 eSIM 카드 (숙소 검색과 무관하게 항상 위에 고정)
- `LINKS.stays` — 숙소 카드 배열 (새 숙소는 항목 하나를 추가, `#02` 예시는 주석 참고)
  - 각 항목: `id`, `number`(두 자리 번호), `region`, `name`, `sub`, `buttons`
  - 상단 검색창에서 `#01`·`01`·`1`·숙소명·지역명으로 바로 필터링됩니다
- 인스타그램 링크와 공정위 고지 문구는 `index.html` 하단 `footer`에 고정

제휴 링크에는 `rel="noopener noreferrer sponsored"`가 붙어 있습니다.
모든 제휴 링크는 마이리얼트립 마케팅 파트너 링크이며, 페이지 하단에 대가 관계를 표시합니다.
