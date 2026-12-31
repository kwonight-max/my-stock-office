# My Stock Office

내 한국투자증권 계좌를 픽셀아트 사무실로 보여 주는 웹사이트입니다. 보유 종목 하나하나가 직원이 되어 일하고, 방문자는 구경만 할 수 있습니다.

- 사이트: https://mystockoffice.com
- 이 저장소의 코드: 7-27단계 (2026-12-04)

## 무엇이 들어 있나

| 파일 | 내용 |
|---|---|
| `worker.js` | Cloudflare 워커 코드 전체 (서버 + 화면 HTML이 한 파일에 들어 있음) |

## 어떻게 돌아가나

- **Cloudflare Workers**: `worker.js` 하나로 화면과 API를 모두 처리
- **Cloudflare D1**: 잔고 기록, 체결 기록, 설정 저장 (바인딩 이름 `DB`)
- **Cron 1분**: 한투 API에서 잔고·시세를 읽어 저장
- **한국투자증권 Open API**: 잔고·체결·시세·호가 (주문은 모의투자일 때만)
- **DART Open API**: 공시 수집, 수주 레이더

## 배포

1. Cloudflare 대시보드 → Workers & Pages → 워커 선택 → 코드 편집
2. 기존 코드를 전부 지우고 `worker.js` 내용을 붙여 넣은 뒤 Deploy
3. Triggers에 Cron `* * * * *`(1분)이 있는지 확인

## 필요한 설정 (Cloudflare Settings → Variables and Secrets)

키 값은 코드에 들어 있지 않습니다. 모두 Cloudflare Secret으로만 넣습니다.

| 이름 | 용도 |
|---|---|
| `KIS_APP_KEY`, `KIS_APP_SECRET` | 한투 앱키·시크릿 (주문·잔고 계좌용) |
| `KIS_CANO`, `KIS_PRDT` | 계좌번호 앞 8자리, 상품코드 |
| `KIS_ENV` | `demo`면 모의투자 (주문 기능 켜짐), 없으면 실전 (조회만) |
| `KIS_REAL_APP_KEY`, `KIS_REAL_APP_SECRET` | 시세·호가·휴장일 조회용 실전 키 (선택) |
| `DART_KEY` | DART Open API 인증키 |
| `ADMIN_PASS` | 관리자 로그인 비밀번호 (`/admin`) |
| `TEST_PASS` | 테스트용 `?pass=` 주소 (선택, 공유 금지) |
| `DB` | D1 데이터베이스 바인딩 |

## 주의

- 이 저장소에 키·비밀번호·계좌번호를 올리지 마세요.
- 실전 사이트(`KIS_ENV` 없음)는 조회만 하고, 공개 화면에서는 금액·수량·평단·현재가를 빼고 보여 줍니다.
