# 열네 개의 섬 (islands-kg)

생성형AI와 데이터사이언스 팀 프로젝트 · 팀 빈틈의 길 (이수인 · 최원동)

전북 14개 시군의 관광지 연관성(한국관광공사)과 버스정류장(국토교통부)을 지식그래프로 이어, 함께 방문되지만 대중교통으로 끊긴 관계를 찾는다.

- 웹: https://wondongchoi.github.io/islands-kg/
- 자체 어휘 kotr: https://wondongchoi.github.io/islands-kg/kotr/def/
- 인스턴스 이름공간 kotrid: https://wondongchoi.github.io/islands-kg/kotr/id/

| 경로 | 내용 |
|---|---|
| `kotr/def/index.html` | kotr 어휘 명세 (용어별 카드) |
| `kotr/def/kotr.ttl` | kotr 온톨로지 (Turtle) |
| `kotr/def/{용어}/` | 용어 주소로 접속하면 명세의 해당 카드로 이동 |
| `viz/link-map.html` | 데이터 연결 지도 (원천 → 컬럼 → 연계 키) |
| `viz/explorer.html` | 데이터셋별 탐색기 |
| `data/*_jb.jsonld` | 전북 인스턴스 JSON-LD (OpenRefine Templating 내보내기 결과) |
| `templates/` | OpenRefine Templating 템플릿 |

어휘: schema.org + koad(주소지식모델 제4부: 행정구역 어휘) + kotr
