# finance-lab-board

보드가 읽는 공개 사본입니다. 계산은 여기서 하지 않습니다. 숫자는 `finance-lab` 저장소에서 `weights.py`로 낸 결과를 그대로 옮긴 것이고, 옮기는 일은 Finance-lab-Manager가 합니다.

## 읽는 주소

| 파일 | 내용 |
| --- | --- |
| `meta/asof.json` | 책별 기준일과 원본 커밋 |
| `weights/quant_latest.csv` | Quant 책별 최신 비중 |
| `weights/coin_latest.csv` | Coin 최신 비중 (아직 없음) |
| `index.html` | 위 파일을 읽어 그리는 보드 |

raw 주소는 `https://raw.githubusercontent.com/zzeroJJ/finance-lab-board/main/<경로>`입니다. 이 응답에는 `Access-Control-Allow-Origin: *`가 붙어서 채팅에 붙인 HTML도 읽습니다.

## 규칙

원자료와 봇 코드는 이 저장소에 들어오지 않습니다. 들어오는 것은 비중 CSV와 기준일뿐입니다. 값이 멈추면 `meta/asof.json`의 `decision_date`가 그대로 남습니다. 보드는 그 날짜를 같이 보여 줘야 합니다.
