# Horizon 기술 아키텍처 & API 호출 흐름 (Fact-Based Tech Deep Dive)

> **목적:** 원본 오픈소스(`Thysrael/Horizon`) 위에서 **우리가 무엇을 직접 고쳤는지**, 그리고 **각 외부 API가 코드의 어느 지점에서 정확히 무슨 일을 하는지** 팩트 기반으로 이해하기 위한 기술 문서입니다.

---

## 1. 전체 데이터 & API 호출 흐름도

```mermaid
flowchart TD
    subgraph S["1단계: 수집 (키 불필요 · 공개 API/RSS)"]
        A1["RSS 13종<br/>(보안뉴스·데일리시큐·KISA·THN·Bleeping·PortSwigger 등)"]
        A2["Google News RSS<br/>(이데일리·전자신문·지디넷 보안사고 검색)"]
        A3["Hacker News Firebase API<br/>(인기 글 15건 + 상위 댓글)"]
        A4["GitHub Releases API<br/>(vllm · uv · rust 릴리스)"]
    end

    subgraph AI["2~4단계: AI 처리 (🔑 GOOGLE_API_KEY — Gemini API)"]
        B1["① 프로필 분류<br/>ContentClassifier (복수 후보 기사만)"]
        B2["② 1차 0~10점 채점<br/>ContentAnalyzer (전 기사, 노이즈 탈락)"]
        B3["③ 토픽 중복 병합 + 5/7/5 쿼터 선별<br/>DigestSelector (같은 사건 1건으로 병합)"]
        B4["④ 2차 툴 플래닝 + 한국어 요약 작성<br/>ContentEnricher (선별된 최대 17건만)"]
        T1["내부 툴: history_search<br/>(로컬 과거 .md BM25 검색, API 없음)"]
        T2["외부 툴: web_search<br/>(ddgs 웹 검색, 키 불필요)"]
        B4 <--> T1
        B4 <--> T2
    end

    subgraph OUT["5단계: 배포 · 알림"]
        O1["로컬/Pages Markdown 저장<br/>horizon-YYYY-MM-DD-am|pm-ko.md"]
        O2["🔑 HORIZON_WEBHOOK_URL<br/>Slack Incoming Webhook POST"]
        O3["🔑 GITHUB_TOKEN (자동)<br/>gh-pages 브랜치 배포 → 웹 사이트"]
    end

    A1 & A2 & A3 & A4 --> B1 --> B2 --> B3 --> B4
    B4 --> O1 --> O3
    B4 --> O2
```

---

## 2. API별 정확한 호출 코드 위치 & 역할

### ① Google Gemini API (`GOOGLE_API_KEY`) — `src/ai/client.py` (`GeminiClient`)
* **사용 SDK:** `google-genai` (`client.aio.models.generate_content`, JSON 응답 강제)
* **장애조치(Failover):** `AIModelList` 체인으로 1순위 모델이 `503`을 뱉으면 다음 모델로 자동 전환:
  `gemini-3.5-flash-lite` → `gemini-3.5-flash` → `gemini-3.1-flash-lite` → `gemini-3.7-flash`
* **정확한 4가지 호출 지점:**
  1. **프로필 분류 (`src/ai/classifier.py`):** HN, GeekNews, LWN 등 복수 프로필 후보(`["redteam-sec", "ai-dev-trend"]`)가 걸린 기사만 `match.md`를 보고 분류. *(단일 프로필 지정 기사는 API 호출 0회)*
  2. **1차 스코어링 (`src/ai/analyzer.py`):** 모든 수집 기사를 프로필별 `analysis.md` 루브릭으로 0~10점 채점. Pydantic 검증 실패 시 `temperature=0`으로 1회 자동 JSON 복구.
  3. **토픽 중복 병합 (`src/processing/selection.py`):** 임계값 통과 기사들 중 동일 사건(예: 보안뉴스 + 이데일리의 같은 해킹 보도)을 AI가 묶어 최고 점수 1건만 유지.
  4. **2차 툴 플래닝 + 한국어 최종 작성 (`src/ai/enricher.py`):**
     * **Call A (`ToolPlan`):** `profile.json`에서 블록별로 허용한 툴(`history_search`, `web_search`)만 호출할 수 있게 검색 쿼리를 기획.
     * **Call B (`GeneratedArtifact`):** 원문 + 검색 결과 + HN 댓글을 합쳐 최종 한국어 블록(`summary`, `attack_vector`, `background`, `redteam_takeaway` 등) 생성 및 `source_refs` 실존 여부 검증.

### ② Slack Incoming Webhook API (`HORIZON_WEBHOOK_URL`) — `src/services/webhook.py`
* **방식:** `httpx` 비동기 HTTPS `POST` (`Content-Type: application/json`, payload: `{"text": "*#{message_title}*\n\n#{summary?limit=3500&split=\n\n}"}`)
* **전송 모드:** `summary_and_items` + `overview_position: "last"`
  * 선별된 각 기사를 개별 메시지로 1건씩 전송 (3,500자 컷으로 Slack 길이 제한 방지)
  * 맨 마지막 최신 메시지로 전체 목차 요약(Overview) 전송
  * 파이프라인 치명적 실패 시 `DigestPublisher.notify_failure()`가 에러 알림 전송

### ③ 공개 수집 API & 검색 툴 (API 키 불필요)
| 모듈 | 대상 엔드포인트 | 역할 |
| :--- | :--- | :--- |
| `src/scrapers/rss.py` | 보안뉴스·데일리시큐·KISA·THN·BleepingComputer·PortSwigger·Project Zero 등 13개 피드 | `feedparser`로 최근 12시간 기사 수집 |
| `src/scrapers/google_news.py` | `https://news.google.com/rss/search` (`hl=ko&gl=KR`) | 보안 전용 RSS가 없는 이데일리·전자신문·지디넷에서 보안 사건사고 키워드 기사 수집 |
| `src/scrapers/hackernews.py` | `https://hacker-news.firebaseio.com/v0/` | 인기 글 상위 15건(100점↑) + 상위 댓글 수집 |
| `src/scrapers/github.py` | `https://api.github.com/repos/{owner}/{repo}/releases` | `vllm`, `uv`, `rust` 신규 릴리스 노트 수집 |
| `src/processing/tools.py` | `ddgs` (DuckDuckGo/Brave/Wikipedia 등) | 2차 보강 시 원문에 없는 CVE 세부 정보·과거 사고 배경 조회 |
| `src/processing/history.py` | 로컬 `data/summaries/horizon-*.md` (**외부 API 호출 없음**) | 순수 Python **한글/CJK 2-gram BM25**로 과거 브리핑 검색 (벡터 DB·임베딩 비용 0원) |

---

## 3. 원본 대비 우리가 직접 수정/추가한 파일 목록 (Exact Diff)

코어 엔진은 원본을 그대로 쓰고, **Python 코드 수정은 단 3개 파일(소규모 패치)**로 최소화했습니다.

| 파일 | 변경 성격 | 핵심 내용 |
| :--- | :--- | :--- |
| `src/ai/localization.py` | 코드 수정 (+35줄) | `LABELS["ko"]` 추가 → 헤더·날짜·태그 등 UI 100% 한국어화 |
| `src/storage/manager.py` | 코드 수정 (+3줄) | `HORIZON_EDITION`(`am`/`pm`) 환경변수 시 파일명 분리 (`horizon-YYYY-MM-DD-am-ko.md`) |
| `src/services/pages.py` | 코드 수정 (+5줄) | `HORIZON_EDITION` 시 Pages 파일명 및 제목 분리 (`아침` / `저녁`) |
| `profiles/kr-security/*`<br>`profiles/redteam-sec/*`<br>`profiles/ai-dev-trend/*` | 신규 추가 (12개) | 국내 보안·글로벌 레드팀·AI/개발 맞춤형 채점 루브릭 & 요약 블록 정의 (Markdown/JSON) |
| `data/config.github.json`<br>`data/config.json` | 설정 작성 | 국내+글로벌 원천, `5/7/5` 쿼터, Gemini 4모델 Failover, Slack Webhook |
| `.github/workflows/daily-summary.yml` | 워크플로우 활성화 | 매일 `07:15 KST (am)` · `18:15 KST (pm)`, `--hours 12`, `gh-pages` 배포 |
| `my-docs/*` | 문서 격리 | 원본 레포 문서(`docs/`)와 구분되는 개인 운영/기술 문서 보관 |
