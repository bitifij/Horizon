# Horizon 기술 활용 및 커스터마이징 분석 (Fact-Based Tech Deep Dive)

> 이 문서는 원본 오픈소스(`Thysrael/Horizon`)에서 **그대로 가져다 쓴 기술 요소**와 **우리 목적(국내·글로벌 레드팀/보안 + AI·개발 레이더)에 맞게 직접 추가·수정한 요소**를 코드·설정 팩트 기반으로 구분하여 정리한 기술 문서입니다.

---

## 1. 원본 vs 커스터마이징 경계 (Exact Diff 기준)

우리가 수정·추가한 파일은 전체 레포(~280+ 파일) 중 **딱 16개**입니다. 나머지 코어 엔진은 원본을 100% 그대로 활용했습니다.

| 구분 | 경로 | 원본 활용 / 직접 수정 |
| :--- | :--- | :--- |
| **코어 파이프라인** | `src/orchestrator.py`, `src/scrapers/*`, `src/ai/analyzer.py`, `src/ai/enricher.py`, `src/processing/*`, `src/services/webhook.py` | **원본 100% 그대로 활용** |
| **한국어 UI 로케일** | `src/ai/localization.py` | **직접 수정** (`LABELS["ko"]` 35줄 추가 — 유일한 Python 코드 수정) |
| **맞춤형 편집 프로필** | `profiles/kr-security/*`, `profiles/redteam-sec/*`, `profiles/ai-dev-trend/*` | **직접 생성** (12개 파일, 코드 수정 없이 선언적 Markdown + JSON) |
| **실행 설정** | `data/config.json` (로컬), `data/config.github.json` (Actions용) | **직접 작성** (소스, 모델 체인, 5/7/5 쿼터, Slack Webhook) |
| **CI/CD 자동화** | `.github/workflows/daily-summary.yml` | **직접 활성화·수정** (07:15 KST 스케줄, Secrets 매핑) |
| **내 문서 모음** | `my-docs/` (`HANDOFF.md`, `TECH_DEEPDIVE.md`, `IMPLEMENTATION_PLAN.md`, `WALKTHROUGH.md`) | **직접 생성** (원본 파일과 식별되도록 별도 폴더 격리) |

---

## 2. 계층별 기술 스택 & 실제 동작 원리 (Fact-Based)

### Layer 1. 데이터 수집 (Ingestion) — `src/scrapers/`
* **사용한 원본 스크래퍼 4종** (총 9종 지원 중 4종 활성화):
  1. **`RSSScraper` (`rss.py`)**: `httpx` 비동기 HTTP + `feedparser`로 XML/Atom 파싱. `published_at >= since(24h)`로 최근 24시간 기사만 1차 컷.
     * *우리 활용:* 국내(보안뉴스 `allArticle.xml`, 데일리시큐, KISA KNVD), 글로벌 레드팀(The Hacker News, BleepingComputer, PortSwigger Research, Google Project Zero, Krebs, Schneier, LWN), AI/개발(GitHub Trending RSS, GeekNews, Simon Willison).
  2. **`GoogleNewsScraper` (`google_news.py`)**: API 키 없이 Google News 공개 RSS 엔드포인트(`https://news.google.com/rss/search`)에 `when:24h`, `hl=ko`, `gl=KR`, `ceid=KR:ko` 파라미터로 질의.
     * *우리 활용:* 보안 전용 RSS가 없는 **이데일리·전자신문·지디넷**에서 `(해킹 OR 랜섬웨어 OR 개인정보유출 OR 보안사고 OR 취약점 OR 침해사고)` 키워드로 국내 보안 사건사고만 정밀 추출.
  3. **`HackerNewsScraper` (`hackernews.py`)**: Firebase 공식 REST API(`/v0/topstories.json`, `/v0/item/{id}.json`)로 상위 15건(100점 이상) + 상위 댓글까지 수집.
  4. **`GitHubScraper` (`github.py`)**: GitHub REST API(`/repos/{owner}/{repo}/releases`)로 `vllm`, `uv`, `rust` 신규 릴리스 노트 수집.
* **URL 중복 제거 (`src/processing/deduplication.py`)**: 여러 원천에서 동일 URL이 수집되면 AI 호출 전에 먼저 병합해 토큰 절약.

### Layer 2. 프로필 라우팅 & 1차 AI 채점 — `src/ai/classifier.py`, `src/ai/analyzer.py`
* **프로필 라우팅 (`ProfileRoute`)**:
  * 단일 지정(예: 보안뉴스 → `"kr-security"`)은 AI 호출 없이 즉시 매핑(`method: "source_override"`).
  * 복수 후보 지정(예: Hacker News → `["redteam-sec", "ai-dev-trend"]`)은 `ContentClassifier`가 각 프로필의 `match.md`를 보고 적합한 프로필을 AI로 자동 분류(`method: "ai_match"`).
* **1차 채점 (`ContentAnalyzer`)**:
  * 각 프로필의 `analysis.md` 루브릭을 System Prompt로 넣고 0~10점(`score`), 사유(`reason`), 태그(`tags`)를 JSON으로 추출.
  * **Pydantic 검증 + Self-healing**: JSON 파싱이나 스키마 검증 실패 시 `ValidationError` 내용을 LLM에 돌려보내 `temperature=0`으로 1회 자동 복구.

### Layer 3. 선별 · 중복 병합 · 쿼터 밸런싱 — `src/processing/selection.py`, `filtering.py`
1. **임계값 필터:** `kr-security >= 6.0`, `redteam-sec >= 6.0`, `ai-dev-trend >= 6.5` 미만 탈락.
2. **LLM 토픽 중복 병합 (`topic_dedup: true`):** URL은 다르지만 같은 사건(예: 네이버클라우드 해킹을 보안뉴스와 이데일리가 동시 보도)을 AI가 묶어 최고 점수 1건으로 병합.
3. **프로필별 쿼터 밸런싱 (`digest.group_by: "profile"`):**
   * `apply_balanced_digest()`가 점수 내림차순으로 뽑되 그룹별 상한(`kr-security: 5`, `redteam-sec: 7`, `ai-dev-trend: 5`, 전체 `max_items: 17`)을 강제 적용해 한 분야가 전체 브리핑을 도배하지 않도록 보장.

### Layer 4. 2차 AI 맥락 보강 (Tool-Calling Agent) — `src/ai/enricher.py`, `src/processing/history.py`
최종 선별된 최대 17건에만 2차 고비용 보강을 수행합니다.
1. **블록 단위 툴 권한 통제 (`profile.json`):**
   * 각 블록마다 허용된 툴만 선언(예: `redteam-sec`의 `attack_vector`는 `web_search`만, `background`는 `history_search` + `web_search`, `summary`는 툴 금지).
   * LLM이 먼저 `ToolPlan` JSON을 생성하면 코드가 허용된 블록/툴인지 검증 후 실행.
2. **무의존성 CJK/한글 BM25 `history_search` (`src/processing/history.py`):**
   * 벡터 DB나 임베딩 API 없이 `data/summaries/horizon-*.md`를 직접 파싱해 순수 Python BM25(`k1=1.5, b=0.75`)로 과거 브리핑 검색.
   * 한글(`\uac00-\ud7a3`) 2글자 바이그램 토크나이저 내장 + 과거 메인 요약만 인덱싱해 에코 체임버 방지.
3. **웹 검색 (`ddgs` 기반 `web_search`):**
   * 원문에 빠진 CVE 세부 버전, 이전 사고 이력 등을 DuckDuckGo/Brave/Wikipedia 등에서 자동 조회 후 출처(`source_refs`) 실존 여부까지 검증.
4. **Gemini 다중 모델 자동 장애조치 (`AIModelList` in `src/ai/client.py`):**
   * 단일 모델의 `503 UNAVAILABLE` 과부하에 대비해 `gemini-3.5-flash-lite` → `gemini-3.5-flash` → `gemini-3.1-flash-lite` → `gemini-3.7-flash` 순으로 자동 Failover 구성.
   * 무료 티어(15 RPM) 준수를 위해 `concurrency: 1`, `throttle_sec: 4.2` 적용.

### Layer 5. 렌더링 · 배포 · 알림 — `src/services/publisher.py`, `webhook.py`, GitHub Actions
1. **로컬 Markdown & GitHub Pages (`pages.py`):**
   * `data/summaries/horizon-YYYY-MM-DD-ko.md` 저장 + `docs/_posts/YYYY-MM-DD-summary-ko.md` 복사.
   * `src/ai/localization.py`에 추가한 `"ko"` 라벨로 전체 UI 100% 한국어 렌더링.
2. **Slack Incoming Webhook (`webhook.py`):**
   * `delivery: "summary_and_items"` + `overview_position: "last"`로 기사별 1메시지(3,500자 컷) + 맨 마지막 최신 메시지로 전체 목차 요약을 전송.
   * 인증 정보는 `.env` / GitHub Secrets(`HORIZON_WEBHOOK_URL`)로 완전 격리.
3. **서버리스 CI/CD (`.github/workflows/daily-summary.yml`):**
   * `ubuntu-latest` 무료 러너에서 매일 `22:15 UTC` (= `07:15 KST`) 실행 → `peaceiris/actions-gh-pages@v4`로 `gh-pages` 브랜치에 누적 배포(`keep_files: true`).
