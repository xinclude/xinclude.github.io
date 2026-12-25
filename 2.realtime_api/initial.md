오늘 만들 프로젝트 : 우리동네 날씨 실시간 파악 & 미세먼지 알림판.

필요한것들 :

## 1. 한 줄 요약

**HTML 파일 하나 + 무료 API 3개(모두 API 키 없음)** 로 만든다.
서버도, 회원가입도, 인증키 신청도 필요 없다. 완성하면 지금 쓰는 GitHub Pages(`xinclude.github.io`)에 그대로 올릴 수 있다.

## 2. 사용할 API

| 용도 | API | 키 | 비고 |
|---|---|---|---|
| 현재 날씨 | Open-Meteo Forecast API | 필요 없음 | 기온, 체감온도, 습도, 강수량, 바람, 날씨코드 |
| 미세먼지 | Open-Meteo Air Quality API | 필요 없음 | PM10, PM2.5 (μg/m³) |
| 동네 이름 표시 | BigDataCloud Reverse Geocoding (client) | 필요 없음 | 위도·경도 → "서울특별시 중구" 같은 이름 |
| 내 위치 | 브라우저 Geolocation (`navigator.geolocation`) | 필요 없음 | 브라우저 기본 기능, API 아님 |

세 API 모두 2026-12-24에 직접 호출해 정상 응답과 `access-control-allow-origin: *`(브라우저에서 바로 호출 가능)를 확인했다.

### 2-1. 날씨 — Open-Meteo Forecast

```
https://api.open-meteo.com/v1/forecast
  ?latitude=37.5665&longitude=126.978
  &current=temperature_2m,apparent_temperature,relative_humidity_2m,precipitation,weather_code,wind_speed_10m
  &timezone=Asia/Seoul
```

응답에서 쓰는 부분:

```json
"current": {
  "time": "2026-12-24T21:30",
  "temperature_2m": 2.2,
  "apparent_temperature": -1.5,
  "relative_humidity_2m": 54,
  "precipitation": 0.0,
  "weather_code": 3,
  "wind_speed_10m": 5.4
}
```

`weather_code`(WMO 코드)를 글자와 아이콘으로 바꾸는 표 (MVP용 요약):

| 코드 | 표시 |
|---|---|
| 0 | ☀️ 맑음 |
| 1, 2 | 🌤️ 구름 조금 |
| 3 | ☁️ 흐림 |
| 45, 48 | 🌫️ 안개 |
| 51~57 | 🌦️ 이슬비 |
| 61~67, 80~82 | 🌧️ 비 |
| 71~77, 85, 86 | 🌨️ 눈 |
| 95~99 | ⛈️ 뇌우 |

### 2-2. 미세먼지 — Open-Meteo Air Quality

```
https://air-quality-api.open-meteo.com/v1/air-quality
  ?latitude=37.5665&longitude=126.978
  &current=pm10,pm2_5
  &timezone=Asia/Seoul
```

응답에서 쓰는 부분:

```json
"current": { "time": "2026-12-24T21:00", "pm10": 105.7, "pm2_5": 100.1 }
```

**알림 기준** (환경부 예보 등급, μg/m³):

| 등급 | PM10 (미세먼지) | PM2.5 (초미세먼지) | 색 | 알림 문구 |
|---|---|---|---|---|
| 좋음 | 0~30 | 0~15 | 파랑 | 외출하기 좋아요 |
| 보통 | 31~80 | 16~35 | 초록 | 평소처럼 활동하세요 |
| 나쁨 | 81~150 | 36~75 | 주황 | 마스크를 챙기세요 😷 |
| 매우나쁨 | 151 이상 | 76 이상 | 빨강 | 외출을 줄이세요 🚨 |

화면에 크게 보여 줄 "종합 등급"은 PM10 등급과 PM2.5 등급 중 **더 나쁜 쪽**으로 한다.

> ⚠️ **알아둘 점**: Open-Meteo 미세먼지는 측정소 실측값이 아니라 유럽 CAMS 대기 모델의 계산값(약 10~40km 격자)이다. 에어코리아 앱 숫자와 다를 수 있다. MVP에서는 이것으로 충분하고, 정확도가 필요해지면 6장의 에어코리아로 바꾼다.

### 2-3. 동네 이름 — BigDataCloud

```
https://api.bigdatacloud.net/data/reverse-geocode-client
  ?latitude=37.5665&longitude=126.978&localityLanguage=ko
```

응답의 `principalSubdivision`(시·도)과 `locality`(동네)를 이어 붙여 보여 준다. 서울시청 좌표로 확인한 실제 값은 다음과 같다.

```json
{ "principalSubdivision": "서울특별시", "city": "서울특별시", "locality": "명동" }
```

→ 표시: **"서울특별시 명동"**. `city`는 시·도와 같은 값이 올 때가 있으니, 시·도와 다를 때만 가운데에 넣는다.

## 3. 화면 구성 (MVP)

```
┌───────────────────────────────┐
│  📍 서울특별시 명동     [새로고침] │
│  마지막 갱신 21:30              │
├───────────────────────────────┤
│  ☁️ 흐림   2.2°C               │
│  체감 -1.5°C · 습도 54% · 바람 5km/h │
├───────────────────────────────┤
│  [  나쁨  ]  ← 등급색 큰 배지     │
│  마스크를 챙기세요 😷             │
│  미세먼지 PM10   106 (나쁨)      │
│  초미세먼지 PM2.5 100 (매우나쁨)  │
└───────────────────────────────┘
```

## 4. 동작 흐름

1. 페이지가 열리면 `navigator.geolocation.getCurrentPosition()`으로 위도·경도를 얻는다.
   - 사용자가 위치 허용을 거부하거나 실패하면 **서울시청(37.5665, 126.978)** 을 기본값으로 쓴다.
2. 위도·경도로 세 API를 `Promise.all`로 동시에 `fetch` 한다.
3. 결과를 화면에 그린다. 미세먼지 등급에 따라 배지 색과 알림 문구를 바꾼다.
4. **10분마다 자동 갱신** (`setInterval`). 미세먼지 데이터는 1시간 단위, 날씨는 15분 단위로 바뀌므로 더 자주 부를 필요는 없다.
5. "새로고침" 버튼을 누르면 즉시 다시 불러온다.

> 위치 기능(Geolocation)은 `https://` 주소나 `localhost`에서만 동작한다. 파일을 더블클릭해 `file://`로 열면 위치가 안 잡혀 서울 기본값으로 보일 수 있다. GitHub Pages는 https라서 문제없다.

## 5. 파일 구조와 배포

```
2.realtime_api/
  initial.md     ← 이 문서
  index.html     ← HTML + CSS + JavaScript 전부 한 파일
```

- 외부 라이브러리 없이 순수 HTML/CSS/JS(`fetch`)로 만든다.
- 배포: 기존 저장소에 `2.realtime_api/index.html`을 커밋하고 push 하면
  `https://xinclude.github.io/2.realtime_api/` 에서 열린다.

### MVP 완료 체크리스트

- [ ] 내 위치(또는 서울 기본값)의 동네 이름이 보인다
- [ ] 현재 기온·체감·습도·바람·날씨 아이콘이 보인다
- [ ] PM10, PM2.5 수치와 각각의 등급이 보인다
- [ ] 종합 등급에 따라 배지 색과 알림 문구가 바뀐다
- [ ] 10분마다 자동 갱신되고, 새로고침 버튼이 동작한다
- [ ] API 호출이 실패하면 "데이터를 불러오지 못했어요" 메시지가 보인다
- [ ] GitHub Pages 주소에서 휴대폰으로도 잘 보인다

## 6. MVP 이후 (선택)

| 하고 싶은 것 | 방법 | 난이도가 올라가는 이유 |
|---|---|---|
| 측정소 실측 미세먼지 | 공공데이터포털 **한국환경공단 에어코리아 대기오염정보** (측정소별 실시간 측정정보 조회) + **측정소정보** (근접측정소 조회) | 인증키 신청 필요, 위경도→TM 좌표 변환, 브라우저에서 직접 호출 시 CORS 문제 가능성 → 키를 숨길 서버(프록시)가 필요 |
| 기상청 공식 날씨 | 공공데이터포털 **기상청 단기예보 조회서비스** (초단기실황) | 인증키 필요, 위경도→기상청 격자(nx, ny) 변환, base_time 계산 |
| 브라우저 알림 | `Notification` API로 "나쁨" 이상일 때 알림 | 권한 요청, 페이지가 열려 있어야 함 |
| 오늘 시간대별 미세먼지 그래프 | Open-Meteo `hourly=pm10,pm2_5` | 차트 그리기 추가 |

## 7. 참고 자료

- Open-Meteo Air Quality API 문서: https://open-meteo.com/en/docs/air-quality-api
- Open-Meteo Forecast API 문서: https://open-meteo.com/en/docs
- 기상청 단기예보 조회서비스 (공공데이터포털): https://www.data.go.kr/data/15084084/openapi.do
