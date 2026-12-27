# Horizon 기술 아키텍처 및 API 연동 명세 (`bitifij/Horizon`)

## 1. 아키텍처 및 데이터·API 파이프라인

본 문서는 `Thysrael/Horizon` 코어 엔진의 처리 파이프라인, 각 외부 API의 호출 지점과 책임, 그리고 업스트림 대비 커스터마이징 변경 사항을 코드 기준으로 정리한 기술 명세서입니다.

```mermaid
flowchart TD
    subgraph Ingestion["1. 데이터 수집 (공개 API / RSS, 인증 불필요)"]
        S1["RSS / Atom 15종<br/>RSSScraper"]
        S2["Google News RSS Search<br/>GoogleNewsScraper (ko/KR)"]
        S3["Hacker News Firebase API<br/>HackerNewsScraper"]
        S4["GitHub Releases API<br/>GitHubScraper"]
    end

    subgraph AI["2~4. AI 분석 및 보강 (Gemini API · GOOGLE_API_KEY)"]
        A1["1) 프로필 라우팅<br/>ContentClassifier"]
        A2["2) 1차 스코어링 (0~10점)<br/>ContentAnalyzer"]
        A3["3) 중복 병합 및 5/7/5 쿼터 선별<br/>DigestSelector"]
        A4["4) 2차 툴 플래닝 및 한국어 요약<br/>ContentEnricher"]
        T1["내부 툴: history_search<br/>로컬 Markdown BM25 검색"]
        T2["외부 툴: web_search<br/>ddgs 웹 검색"]
        A4 <--> T1
        A4 <--> T2
    end

    subgraph Delivery["5. 발행 및 알림"]
        D1["로컬/Pages Markdown 저장<br/>StorageManager · save_pages_post"]
        D2["Slack Incoming Webhook<br/>HORIZON_WEBHOOK_URL"]
        D3["GitHub Pages 배포<br/>GITHUB_TOKEN → gh-pages"]
    end

    S1 & S2 & S3 & S4 --> A1 --> A2 --> A3 --> A4
    A4 --> D1 --> D3
    A4 --> D2
```

---

## 2. 외부 API 연동 상세 명세

### 2-1. Google Gemini API (`GOOGLE_API_KEY`)
* **구현 위치:** `src/ai/client.py` (`GeminiClient`, `ChainedAIClient`)
* **SDK 및 설정:** `google-genai` 비동기 클라이언트(`client.aio.models.generate_content`), `response_mime_type="application/json"` 강제.
* **장애조치(Failover) 및 속도 제어:** `AIModelList` 구성을 통해 1순위 모델에서 `503 UNAVAILABLE` 등 가용성 오류 발생 시 하위 모델로 자동 전환 (`gemini-3.5-flash-lite` → `gemini-3.5-flash` → `gemini-3.1-flash-lite` → `gemini-3.7-flash`). Free Tier 15 RPM 준수를 위해 `concurrency: 1`, `throttle_sec: 4.2` 적용.
* **파이프라인 내 호출 지점 (4단계):**
  1. **프로필 분류 (`src/ai/classifier.py`):** 복수 후보 프로필(`["redteam-sec", "ai-dev-trend"]`)이 부여된 원천(Hacker News)에 한해 각 프로필의 `match.md`를 기준으로 최종 프로필 결정. 나머지 단일 지정 원천(LWN, GeekNews, Simon Willison 등)은 API 호출 생략.
  2. **1차 스코어링 (`src/ai/analyzer.py`):** 수집된 모든 항목을 프로필별 `analysis.md` 루브릭으로 0~10점 평가 및 태그 추출. Pydantic 스키마 검증 실패 시 오류 원인을 프롬프트에 주입하여 `temperature=0`으로 1회 자동 복구.
  3. **토픽 중복 병합 (`src/processing/selection.py`):** 임계값을 통과한 항목 간 동일 사건 중복 여부를 LLM으로 판별하여 최고 점수 항목으로 병합.
  4. **2차 맥락 보강 및 요약 (`src/ai/enricher.py`):**
     * **Tool Planning:** `profile.json`에 블록별로 선언된 허용 툴(`history_search`, `web_search`) 범위 내에서 `ToolPlan` JSON 생성 및 인자 검증 후 실행.
     * **Artifact Generation:** 원문·툴 결과·커뮤니티 댓글을 종합해 `enrichment.md` 규격의 한국어 블록(`summary`, `attack_vector`, `background`, `redteam_takeaway` 등) 생성 및 `source_refs` 출처 ID 실존 검증.

### 2-2. Slack Incoming Webhook (`HORIZON_WEBHOOK_URL`)
* **구현 위치:** `src/services/webhook.py` (`WebhookNotifier`, `_markdown_to_slack_mrkdwn`)
* **프로토콜:** `httpx` 비동기 HTTPS `POST` (`Content-Type: application/json`), 본문 템플릿 `{"text": "*#{message_title}*\n\n#{summary?limit=3400&split=\n\n}\n\n<https://bitifij.github.io/Horizon/|웹 아카이브에서 전체 보기>"}`.
* **포맷 변환:** `platform: "slack"` 지정 시 코드 블록/인라인 코드를 보호한 채 `[제목](URL)` → `<URL|제목>`, 헤딩·`**굵게**` → `*굵게*`, GFM 이스케이프(`\(` `\)` 등) 해제를 수행하여 Slack 네이티브 `mrkdwn`으로 변환.
* **전송 정책:** `delivery: "summary_and_items"`, `overview_position: "last"` 적용. 선별된 항목을 개별 메시지로 분할 전송한 뒤 마지막 메시지로 전체 목차 요약을 발송하여 Slack 단일 메시지 길이 제한(4,000자대) 회피. 치명적 오류 시 `DigestPublisher.notify_failure()`를 통해 실패 알림 발송.

### 2-3. 공개 수집 API 및 내부 검색 엔진 (인증 불필요)

| 모듈 | 대상 / 프로토콜 | 기술적 역할 |
| :--- | :--- | :--- |
| `src/scrapers/rss.py` | 보안뉴스, 데일리시큐, KISA KNVD(보안공지/공개 취약점), CISA Advisories, THN, BleepingComputer, PortSwigger, Project Zero 등 15개 피드 | `httpx` + `feedparser` 비동기 수집, `published_at >= since` 시간창 필터링 |
| `src/scrapers/google_news.py` | `https://news.google.com/rss/search` (`hl=ko&gl=KR`) | 보안 전용 RSS가 없는 국내 매체(이데일리·전자신문·지디넷) 대상 `when:14h` 연산자 기반 키워드 검색 |
| `src/scrapers/hackernews.py` | `https://hacker-news.firebaseio.com/v0/` | 인기 게시물(100점 이상) 메타데이터 및 상위 댓글 수집 |
| `src/scrapers/github.py` | `https://api.github.com/repos/{owner}/{repo}/releases` | 주요 AI·개발 오픈소스(`vllm`, `uv`, `rust`) 릴리스 노트 수집 |
| `src/processing/tools.py` | `ddgs` (DuckDuckGo / Brave / Wikipedia) | 2차 보강 단계의 `web_search` 툴 실행 |
| `src/processing/history.py` | 로컬 `data/summaries/horizon-*.md` (Actions 실행 전 `origin/gh-pages:_posts/`에서 복원) | 외부 API·벡터 DB 없이 순수 Python **한글/CJK 2-gram 토크나이저 + BM25(`k1=1.5, b=0.75`)**로 과거 브리핑 검색 (`am`/`pm` 파일명 정규식 호환) |

---

## 3. 업스트림 대비 커스터마이징 변경 이력

업스트림 코어 로직은 유지하고, Python 소스 수정은 4개 파일로 최소화하여 향후 업스트림 머지 충돌 가능성을 낮췄습니다.

| 파일 경로 | 변경 유형 | 변경 내용 및 목적 |
| :--- | :---: | :--- |
| `src/ai/localization.py` | 수정 (+35줄) | `LABELS["ko"]` 로케일 사전 추가 (헤더, 날짜, 태그, 참고 링크 등 UI 전면 한국어화) |
| `src/storage/manager.py` | 수정 (+3줄) | `HORIZON_EDITION`(`am`/`pm`) 환경변수 기반 로컬 요약 파일명 분리 |
| `src/services/pages.py` | 수정 (+5줄) | `HORIZON_EDITION` 기반 GitHub Pages 파일명 및 프론트매터 제목(`아침`/`저녁`) 분리 |
| `src/services/webhook.py` | 수정 (+36줄) | `platform: "slack"` 전용 `_markdown_to_slack_mrkdwn` 변환기 추가 |
| `profiles/{kr-security,redteam-sec,ai-dev-trend}/*` | 신규 (12개) | 국내 보안·글로벌 레드팀·AI/개발 맞춤형 라우팅·채점·보강 프롬프트 및 블록 권한 정의 |
| `data/config.github.json` (`data/config.json`) | 수정 | 수집 원천(RSS 15종), `5/7/5` 프로필 쿼터, 단일 프로필 고정(호출 절감), Gemini 4모델 Failover 체인, Slack `mrkdwn` + Pages 링크 |
| `.github/workflows/daily-summary.yml` | 신규 | KST 기준 06:37(`am`) / 17:43(`pm`) 비정형 분 2회 크론, `gh-pages` → `data/summaries/` 히스토리 복원, `--hours 14`, `gh-pages` 자동 배포 |
| `tests/test_balanced_digest.py`, `tests/test_webhook.py` | 수정 | 신규 프로필 3종 CI 테스트 기대값 갱신 및 Slack `mrkdwn` 변환 단위 테스트 추가 |
| `my-docs/*` | 신규 (4개) | 업스트림 `docs/`와 격리된 개인 운영·기술 문서 보관 |
