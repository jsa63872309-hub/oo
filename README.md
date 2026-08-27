# 오늘의 날씨

`.env.local`의 `WEATHER_API_KEY`를 이용해 OpenWeather에서 현재 날씨를 가져와 지역·기온·날씨 아이콘만 크게 보여주는 앱입니다.

## 구조

- [app/api/weather/route.ts](app/api/weather/route.ts) — 서버 전용 Route Handler. `WEATHER_API_KEY`를 서버에서만 읽어 OpenWeather API를 호출하고, 브라우저에는 정제된 결과(지역/기온/아이콘)만 반환합니다. API 키는 클라이언트 번들에 절대 포함되지 않습니다.
- [app/page.tsx](app/page.tsx) — 브라우저 위치정보(geolocation)로 좌표를 얻어 `/api/weather`를 호출하고, 결과를 화면에 크게 표시합니다. 위치 접근이 거부되면 기본값(서울)으로 조회합니다.

## 시작하기

1. 의존성 설치

```bash
npm install
```

2. `.env.local`에 실제 OpenWeather API 키 입력

```
WEATHER_API_KEY=발급받은_실제_키
```

(OpenWeather에서 무료로 발급: https://openweathermap.org/api)

3. 개발 서버 실행

```bash
npm run dev
```

4. 브라우저에서 http://localhost:3000 접속 (위치정보 권한을 허용하면 현재 위치 날씨를 보여줍니다)
