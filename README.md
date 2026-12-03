# 월급 밖 현금흐름 연구소 · 무료 태양광 계산기

https://snimjk-hash.github.io/

태양광 사업을 검토할 때 조건을 직접 넣어 수익성과 전기요금 절감액을 확인할 수 있는 무료 계산기 모음입니다.
GitHub Pages로 서비스되는 정적 사이트이며, 서버·백엔드가 필요 없습니다.

## 구성

| 경로 | 내용 |
| --- | --- |
| `index.html` | 메인 허브 (계산기 목록, 사이트 소개, 이용 유의사항, 개인정보처리방침) |
| `solar-roi/index.html` | 태양광 수익성·회수기간 계산기 (발전소 100kW~1MW) |
| `home-solar/index.html` | 3kW 주택 태양광 전기세 절감 계산기 (한전 주택용 누진제·상계거래) |
| `loan-calc/index.html` | 통합 대출 상환 계산기 (4방식 비교·보유기간 시나리오·DSR·대출 성향 진단) |
| `heoreumi.jpg` | 브랜드 캐릭터 이미지 |

## 기준 단가

- 육지 SMP 153.58원/kWh, REC 70,643원 (2026-12-03 KPX 기준)
- 정적 페이지이므로 자동 갱신되지 않습니다. 최신 시세는 [KPX](https://www.kpx.or.kr/smpInland.es?device=pc&mid=a10404080100)에서 확인하세요.

## 배포

`main` 브랜치 루트가 그대로 GitHub Pages(user site)로 게시됩니다. 별도 빌드 과정은 없습니다.
