# finance-lab-board

보드가 읽는 공개 사본입니다. 계산은 여기서 하지 않습니다. 숫자는 `finance-lab` 저장소에서 낸 결과를 그대로 옮긴 것이고, 옮기는 일은 Finance-lab-Manager가 합니다.

## 읽는 주소

| 파일 | 내용 |
| --- | --- |
| `weights/quant_latest.csv` | Quant 책별 최신 비중 |
| `weights/coin_latest.csv` | Coin 최신 비중 |
| `weights/*_monthly.csv` | 결정일마다 쌓는 이력 |
| `index.html` | 위 파일을 읽어 그리는 보드 |
| `meta/asof.json` | 사람이 읽는 기준일 기록. 보드는 읽지 않는다 |

raw 주소는 `https://raw.githubusercontent.com/zzeroJJ/finance-lab-board/main/<경로>`입니다. 이 응답에는 `Access-Control-Allow-Origin: *`가 붙어서 채팅에 붙인 HTML도 읽습니다.

## 화면

다크 테마. 표에는 책 이름과 매수 가능한 티커만 둡니다. 배율·총노출·순노출 열은 두지 않습니다.

| 장부 열 | 표시 |
| --- | --- |
| SPX / B10 / GOLD / COM / USD / CASH | SPY / TLT / GLD / DBC / UUP / SGOV |
| BTC_spot / BTC_perp / ETH_spot / alt_sleeve / cash | BTC / BTC-PERP / ETH / ALT / DTB3 |

표시 이름은 `index.html`의 `BOOKS` 설정에 있습니다. 기준일은 CSV의 `decision_date`·`asof`·`applies_from`에서 읽습니다.

## 규칙

원자료와 봇 코드는 이 저장소에 들어오지 않습니다. 들어오는 것은 비중 CSV와 기준일뿐입니다. 값이 멈추면 결정일이 그대로 남고, 보드는 며칠 지났는지 같이 보여 줍니다.
