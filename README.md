# 그리드워치 (GridWatch)

에너지 신사업 담당자를 위한 마켓 인텔리전스. 국내외 에너지 전문지와 주요 일간지의
RSS를 모아 기술분야·지역·직무로 분류하고, 중요도 순으로 정렬해 보여줍니다.

**운영 주소: https://svp2604.github.io/gridwatch-site-demo-/**

## 이 저장소가 서비스 전체입니다

서버도 데이터베이스도 없습니다. GitHub Actions가 매시간 기사를 모아 `articles.json`
하나로 커밋하고, GitHub Pages가 그 파일과 정적 HTML을 제공합니다. 외부 호스팅이나
유료 서비스에 의존하지 않으므로 사용량 한도로 멈출 일이 없습니다.

| 경로 | 내용 |
|---|---|
| `index.html` | 서비스 화면 (전체 피드 / 맞춤 피드 / AI 시사점 / 챗봇) |
| `demo.html` | AI 기능 예시 화면. 고정 내용이라 항상 같게 동작 (보고용) |
| `check.html` | 사내망 접속 진단 페이지 |
| `articles.json` | 기사 데이터. Actions가 매시간 갱신 |
| `app/`, `lib/` | 수집·분류·채점 로직과 화면 소스 |
| `scripts/` | 빌드 스크립트 |

## 동작 방식

`.github/workflows/build.yml` 이 매시 7분에 실행됩니다.

1. **`scripts/build-feed.mjs`** — RSS 20곳 수집 → 카테고리·직무 분류 → 100점 채점 →
   복수매체 중복보도 가점 → 상위 기사에 Gemini 요약·시사점 생성 → `articles.json` 저장.
   이전 `articles.json`을 읽어 병합하므로 **git 이력이 곧 기사 보관소**입니다(최대 1,500건).
   이미 시사점이 있는 기사는 건너뛰어 매시간 커버리지가 쌓입니다.
2. **`scripts/build-static.mjs`** — `app/route.js`를 렌더해 `index.html`을 만듭니다.
   이때 `STATIC_MODE` 플래그를 켜서, 화면이 API 대신 `articles.json`을 읽고
   AI 시사점은 미리 생성된 값을 바로 쓰며 챗봇은 브라우저에서 검색하도록 바꿉니다.
3. 변경분을 커밋 → Pages가 재배포.

`GEMINI_API_KEY`는 저장소 Secret이며 **러너 안에서만** 존재합니다. 빌드 결과물에
기록되지 않으므로 브라우저로 전달되지 않습니다.

## 수정하는 법

대부분의 요청은 아래 파일만 고치고 푸시하면 끝입니다. 푸시가 워크플로를 실행하고,
몇 분 뒤 사이트에 반영됩니다.

| 하고 싶은 것 | 고칠 곳 |
|---|---|
| 수집 매체 추가·삭제 | `lib/feeds-defaults.js` 의 `DEFAULT_FEEDS` |
| 카테고리 분류 키워드 | 같은 파일 `DEFAULT_CATEGORY_KEYWORDS` |
| 직무 매칭 키워드 | 같은 파일 `DEFAULT_JOB_KEYWORDS` |
| 중요도 배점 | `lib/feeds.js` 의 `SCORE_WEIGHTS` |
| 화면·레이아웃 | `app/route.js` (한 파일에 HTML·CSS·JS) |
| 예시 화면 내용 | `app/demo/route.js` |
| 시간당 AI 생성량 | 워크플로의 `INSIGHT_COUNT` |

로컬 확인:

```bash
npm ci
node scripts/build-feed.mjs .     # GEMINI_API_KEY 없으면 AI만 건너뜀
node scripts/build-static.mjs ..
```

## 알려진 제약

- **갱신 주기 1시간.** GitHub 예약 실행은 수십 분 늦어질 수 있습니다.
- **챗봇은 기사 검색까지만** 합니다. 문장을 새로 쓰는 Gemini 호출은 서버가 필요해
  빠졌고, 대신 조건에 맞는 기사와 그 요약을 모아 보여줍니다. 대화 맥락도 기억하지
  않습니다. 검색 범위는 화면에 올라온 400건입니다.
- **AI 시사점은 사전 생성분만** 보입니다. 매시간 상위 25건씩 누적되므로 시간이
  지날수록 커버리지가 올라갑니다.
- **관리자 콘솔(`/dev`)은 없습니다.** 키워드 수정은 위 표대로 코드를 고칩니다.
- 사이트는 링크를 아는 사람이면 누구나 볼 수 있습니다. 검색 노출만 `noindex`와
  `robots.txt`로 막아두었습니다.

## 관련 저장소

`SVP2604/Gridwatch` (비공개) — Vercel + Postgres로 돌던 원본입니다. 실시간 챗봇과
관리자 콘솔이 있지만 무료 한도로 중단된 적이 있고 사내망에서 차단되어, 이 저장소로
옮겨 왔습니다. 두 쪽이 같은 `lib/feeds.js`를 쓰므로 분류·순위 결과는 같습니다.

## 문제가 생기면

- **기사가 갱신되지 않음** → Actions 탭에서 최근 실행의 실패 로그를 봅니다.
  저장소가 오래 조용하면 GitHub이 예약 실행을 중지시키는데, 그때는 Actions 탭에
  뜨는 재활성화 버튼을 누르거나 `Run workflow`로 한 번 수동 실행하면 됩니다.
- **AI 시사점이 안 늘어남** → `articles.json` 의 `aiError` 필드에 이유가 적힙니다.
  Gemini 일일 한도면 다음 날 자동 회복됩니다.
- **특정 매체만 0건** → `articles.json` 의 `stats` 배열에 매체별 수신/채택 수와
  오류가 기록됩니다.
