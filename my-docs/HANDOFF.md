# Horizon 개발·운영 인계 문서 (Dev & Ops Handoff)

> **대상 프로젝트:** `Thysrael/Horizon` (v2.0.0, MIT License, Python 3.11.5+)  
> **로컬 경로:** `/Users/jin/project/Horizon`  
> **목적:** 여러 기술·보안·AI 원천에서 최신 정보를 수집해 AI로 채점·중복 제거·맥락 보강(웹 검색/과거 히스토리/댓글 요약)을 거쳐 일간 브리핑(Markdown / 알림)을 자동 생성하는 파이프라인.

---

## 1. "왜 파일이 이렇게 많나?" — 한눈에 보는 구조 요약

클론해 보면 파일이 수백 개처럼 보이지만, **실제 운영 시 만지는 파일은 딱 3곳**입니다.

| 구분 | 경로 | 역할 | 운영 시 수정 여부 |
| :--- | :--- | :--- | :---: |
| **시크릿** | `.env` | LLM API 키 (`GOOGLE_API_KEY` 등) | **필수 수정** |
| **운영 설정** | `data/config.json` | 수집 원천, 모델, 언어, 컷오프, 알림 설정 | **자주 수정** |
| **편집 규칙** | `profiles/*/` | 채점 기준(루브릭) 및 요약 프롬프트 (Markdown + JSON) | 필요 시 수정 |
| **출력 결과** | `data/summaries/` | 생성된 일간 브리핑 Markdown (`horizon-YYYY-MM-DD-ko.md`) | 자동 생성 (읽기) |
| **코어 엔진** | `src/` (~88개 `.py`) | 수집기 9종 + LLM 12종 + 알림 5종 + MCP 서버 모듈 | 개발 시에만 |
| **테스트** | `tests/` (81개) | 단위/통합 테스트 (`pytest`) | 개발 시에만 |
| **문서/에셋** | `docs/` (40개) | 공식 문서, 스크린샷, GitHub Pages 템플릿 | 무시 가능 |
| **에이전트 스킬** | `skills/` (5개) | 외부 코딩 에이전트(Claude Code 등) 연동용 스킬 정의 | 선택 사항 |

> **요약:** 파일이 많아 보이는 이유는 **단일 책임 원칙으로 9개 수집기, 12개 LLM 클라이언트, 5개 알림 채널, 81개 테스트, 문서 이미지**가 모두 별도 파일로 분리되어 있기 때문입니다. 실제로 우리가 쓰는 건 그중 선택한 몇 개 모듈뿐입니다.

---

## 2. 디렉토리 상세 맵

### 2-1. 최상위 디렉토리
```text
Horizon/
├── .env                    # [운영] API 키 (Git 제외)
├── .venv/                  # [운영] Python 가상환경 (Git 제외)
├── pyproject.toml          # 패키지 의존성 및 CLI 엔트리포인트 정의
├── Dockerfile              # 컨테이너 빌드 정의
├── docker-compose.yml      # Docker 실행 템플릿
├── HANDOFF.md              # 본 인계 문서
├── data/                   # [운영] 설정, 추천 프리셋, 생성된 브리핑 저장소
│   ├── config.json         # ★ 현재 운영 설정 파일 (Git 제외)
│   ├── config.example.json # 전체 옵션 참고용 템플릿
│   ├── presets.json        # 도메인별(AI/보안/시스템 등) 검증된 추천 소스 모음
│   └── summaries/          # ★ 생성된 일간 브리핑 아카이브 (history_search 대상)
├── profiles/               # [운영/기획] 프로필별 채점·요약 프롬프트 (코드 수정 불필요)
│   ├── tech-news/          # 기술 뉴스 (profile.json, match.md, analysis.md, enrichment.md)
│   ├── tech-blog/          # 엔지니어링 딥다이브
│   ├── finance-news/       # 금융 뉴스
│   ├── ai-creator/         # AI 크리에이터 소재
│   └── flightsim-news/     # 비행 시뮬레이션 뉴스
├── scripts/                # 운영 자동화 스크립트
│   ├── daily-run.sh        # Cron + GitHub Pages 자동 배포 쉘 스크립트
│   └── check_mcp.py        # MCP 서버 상태 점검 스크립트
├── docs/                   # 공식 문서 및 GitHub Pages 출력물 (`docs/_posts/`)
├── skills/                 # AI 코딩 에이전트용 Skill 패키지
├── tests/                  # pytest 테스트 스위트 (81개 파일)
└── src/                    # Python 애플리케이션 소스 코드
```

### 2-2. `src/` 코어 모듈 구조 (개발 인계용)

| 패키지/파일 | 핵심 파일 | 담당 책임 |
| :--- | :--- | :--- |
| **엔트리포인트** | `src/main.py`<br>`src/orchestrator.py`<br>`src/models.py` | CLI 인자 파싱(`.env` 로드), 전체 5단계 파이프라인 제어, Pydantic 설정/데이터 스키마 정의 |
| **`src/scrapers/`** | `collector.py`, `base.py`, `hackernews.py`, `rss.py`, `github.py`, `reddit.py`, `twitter.py`, `telegram.py`, `google_news.py`, `gdelt.py`, `openbb.py` | 각 외부 소스에서 원시 아이템(`ContentItem`) 수집. `collector.py`가 활성화된 스크래퍼를 병렬 실행하고 수집 리포트 생성 |
| **`src/extractors/`** | `registry.py`, `trafilatura.py`, `firecrawl.py`, `outcrawl.py`, `specstream.py` | RSS 등 요약만 제공하는 링크에서 본문 전문(Full-text) 추출 |
| **`src/ai/`** | `client.py`, `analyzer.py`, `enricher.py`, `classifier.py`, `summarizer.py`, `localization.py`, `tokens.py`, `prompting/*` | 12개 LLM Provider 추상화, 1차 스코어링(`analyzer`), 2차 툴 기반 맥락 보강(`enricher`), 다국어 라벨(`localization`), 토큰 집계 |
| **`src/processing/`** | `profiles.py`, `selection.py`, `deduplication.py`, `filtering.py`, `history.py`, `tools.py` | 프로필 로딩, 임계값 필터링, LLM 토픽 중복 병합, 쿼터 밸런싱, 순수 Python CJK/한글 BM25 과거 브리핑 검색(`history_search`) |
| **`src/services/`** | `publisher.py`, `pages.py`, `email.py`, `webhook.py`, `feishu.py`, `wechat.py`, `wecom.py` | 최종 Markdown 저장, GitHub Pages 복사, Email/Webhook(Slack·Discord·Feishu 등)/WeChat 발송 및 실패 알림 |
| **`src/storage/`** | `manager.py` | `config.json` 로딩 및 `${ENV_VAR}` 환경변수 치환, 브리핑 파일 원자적 저장 |
| **`src/mcp/`** | `server.py`, `service.py`, `horizon_adapter.py`, `run_store.py` | FastMCP 기반 MCP 서버 (`horizon-mcp`). 외부 AI 에이전트가 파이프라인 단계를 개별 툴로 호출할 때 사용 |
| **`src/setup/`** | `wizard.py`, `presets.py`, `chatgpt.py` | 대화형 초기 설정 마법사(`horizon-wizard`), ChatGPT OAuth 인증(`horizon-chatgpt`) |
| **`src/cli/`** | `arguments.py`, `logging.py`, `summary.py`, `icons.py` | 공통 CLI 옵션, Rich 콘솔 로깅 및 실행 결과 요약 테이블 출력 |

---

## 3. 실행 파이프라인 & 데이터 흐름

```mermaid
flowchart TD
    A["1. 수집 (SourceCollector)<br/>HN · RSS · GitHub · Reddit 등"] --> B["URL 기반 중복 병합<br/>(merge_cross_source_duplicates)"]
    B --> C["2. 1차 AI 분석 (ContentAnalyzer)<br/>프로필별 0~10점 채점 + 태그 추출"]
    C --> D["3. 선별 (DigestSelector)<br/>임계값 필터 → AI 토픽 중복 병합 → 쿼터 밸런싱"]
    D --> E["4. 2차 AI 보강 (ContentEnricher)<br/>ToolPlan 수립 → history_search / web_search 실행<br/>→ 블록별 다국어 요약 + 출처 검증"]
    E --> F["5. 배포 (DigestPublisher)<br/>data/summaries/*.md 저장<br/>docs/_posts/ 복사 · 알림 채널 발송"]
```

### 주요 아키텍처 특징 (개발자 참고)
1. **2-Pass AI 비용 절감:** 1차에서 전체 아이템을 가볍게 채점해 걸러낸 뒤, 최종 선별된 소수(`digest.max_items`)에만 2차 웹 검색 + 상세 요약을 수행합니다.
2. **JSON 자동 복구 (Self-healing):** LLM 응답이 Pydantic 스키마를 위반하면 에러 원인을 첨부해 `temperature=0`으로 1회 자동 재요청합니다 (`analyzer.py`, `enricher.py`).
3. **블록별 툴 권한 통제:** `profiles/*/profile.json`에서 각 블록(`summary`, `background`, `impact`, `community_discussion`)이 호출할 수 있는 툴(`history_search`, `web_search`)을 제한하고, 인용된 `source_refs` 실존 여부를 검증합니다.
4. **Prompt Caching 최적화:** 다국어 출력 시 원문 + 툴 결과를 User 메시지 앞부분(prefix)에 고정하고 언어 지시 suffix만 교체합니다 (`enricher.py`).
5. **무의존성 BM25 히스토리 검색:** 별도 벡터 DB 없이 `data/summaries/horizon-*.md`의 메인 요약만 파싱해 한글/CJK 2-gram + BM25로 검색합니다 (`history.py`).

---

## 4. 운영 인계 가이드 (Operations Runbook)

### 4-1. 설치된 실행 환경
* **가상환경:** `/Users/jin/project/Horizon/.venv` (Python 3.14.2)
* **등록된 CLI 명령어** (`.venv/bin/` 하위):
  * `horizon` — 메인 파이프라인 실행
  * `horizon-wizard` — 대화형 `config.json` 생성 마법사
  * `horizon-mcp` — MCP 서버 실행
  * `horizon-webhook` / `horizon-wechat` — 알림 채널 테스트 CLI

### 4-2. 자주 쓰는 실행 명령어
```bash
cd /Users/jin/project/Horizon

# 기본 실행 (data/config.json 기준 최근 24시간)
.venv/bin/horizon

# 상세 로그 포함 실행 (장애 진단·모니터링 권장)
.venv/bin/horizon -l INFO

# 수집 기간 강제 지정 (예: 최근 48시간)
.venv/bin/horizon --hours 48

# 별도 설정 파일로 실행
.venv/bin/horizon -c data/config.custom.json
```

### 4-3. 현재 운영 설정 요약 (`data/config.json` & `data/config.github.json`)
* **LLM (4모델 자동 Failover 체인):** `gemini-3.5-flash-lite` → `gemini-3.5-flash` → `gemini-3.1-flash-lite` → `gemini-3.7-flash` (`api_key_env: "GOOGLE_API_KEY"`)
* **출력 언어:** `["ko"]` (UI 고정 라벨 포함 100% 한국어)
* **속도 제한 대응 (Gemini 무료 티어 15 RPM 기준):**
  * `analysis_concurrency: 1`, `enrichment_concurrency: 1`, `throttle_sec: 4.2`
* **활성 수집 원천 (국내 보안 · 글로벌 레드팀 · AI/개발):**
  * **국내 보안 (`kr-security`, 최대 5건):** 보안뉴스(`allArticle.xml`), 데일리시큐, KISA KNVD 보안공지, Google News KR(이데일리·전자신문·지디넷 보안 사건사고 쿼리)
  * **글로벌 레드팀·보안 (`redteam-sec`, 최대 7건):** The Hacker News, BleepingComputer, PortSwigger Research, Google Project Zero, Krebs on Security, Schneier on Security, LWN.net
  * **AI · 개발 (`ai-dev-trend`, 최대 5건):** Hacker News(상위 15건), GitHub Trending Daily, GeekNews, Simon Willison, GitHub Releases(`vllm`, `uv`, `rust`)
* **알림 & 배포:** Slack Incoming Webhook(`summary_and_items`, `overview_position: "last"`) + GitHub Actions (`bitifij/Horizon`, 매일 `22:15 UTC` = `07:15 KST` 자동 실행 → `gh-pages` 배포)

### 4-4. 시크릿 및 보안 관리
* 모든 API 키는 `.env`에만 보관하며 `data/config.json`에는 **환경변수 이름**(`"GOOGLE_API_KEY"`) 또는 `${VAR_NAME}` 참조만 기록합니다.
* `.env`, `data/config.json`, `data/summaries/*.md`, `docs/_posts/*.md`는 모두 `.gitignore`에 등록되어 있어 Git 커밋 시 유출되지 않습니다.

### 4-5. 정기 자동 실행 방법 (택 1)
1. **macOS Cron:**
   ```cron
   # 매일 오전 8시 실행
   0 8 * * * cd /Users/jin/project/Horizon && /Users/jin/project/Horizon/.venv/bin/horizon >> /Users/jin/project/Horizon/logs/cron.log 2>&1
   ```
2. **Docker Compose:**
   ```bash
   docker compose run --rm horizon
   ```
3. **GitHub Actions (서버비 0원):** 레포를 Fork한 뒤 GitHub Secrets에 `GOOGLE_API_KEY` 등록 및 워크플로우 활성화 (`scripts/daily-run.sh` 참고).

### 4-6. 트러블슈팅 (실제 발생 및 검증된 케이스)

| 증상 / 에러 | 원인 | 해결 방법 |
| :--- | :--- | :--- |
| `429 RESOURCE_EXHAUSTED` (Free Tier limit: 15 RPM) | Gemini 무료 티어 분당 15회 요청 초과 | `config.json`에서 `analysis_concurrency: 1`, `enrichment_concurrency: 1`, `throttle_sec: 4.2` 유지 |
| `503 Service Unavailable` (`gemini-3.6-flash` 등) | 특정 Gemini 모델 일시적 과부하/장애 | `config.json`의 `ai.model`을 안정적인 모델(`gemini-3.5-flash-lite` 등)로 변경 |
| `404 Not Found` (`gemini-2.5-flash` 등) | `google-genai` v1 엔드포인트에서 지원 중단/미지원 모델명 | 사용 가능한 모델 목록 조회 후 `ai.model` 교체 |
| Reddit 수집 0건 (`302` → `old.reddit.com/login`) | 비인증 요청에 대한 Reddit 로그인 리다이렉트 차단 | `sources.reddit.enabled: false`로 비활성화하거나 RSS 대체 원천 사용 |
| 브리핑 결과 0~1건만 출력 | `time_window_hours` 내 수집량 부족 또는 `threshold`가 너무 높음 | `--hours 48`로 확장하거나 `processing.profile_settings.*.threshold`를 5.5~6.0으로 조정 |

---

## 5. 개발 인계 & 커스터마이징 가이드

### 5-1. 코드 수정 없이 할 수 있는 커스터마이징
1. **나만의 프로필 추가 (예: 보안 전용 `security-alert`):**
   * `profiles/tech-news/` 폴더를 통째로 복사해 `profiles/security-alert/` 생성
   * `profile.json`의 `id`, `blocks` 수정 + `analysis.md`(채점 기준), `enrichment.md`(요약 관점) 수정
   * `data/config.json`의 `processing.profile_settings` 및 각 소스의 `"profile"`에 연결
2. **소스 추가/제거:** `data/config.json`의 `sources.rss`, `sources.github` 배열 편집 (`data/presets.json` 참고)

### 5-2. 코드 수정이 필요한 주요 확장 포인트
* **한국어 UI 고정 라벨 추가:** `src/ai/localization.py`의 `LABELS` 딕셔너리에 `"ko"` 키 추가 (현재 `en`, `zh`, `ru`, `ar`만 정의되어 있어 미등록 언어는 영어로 폴백됨. AI 본문은 이미 한국어 정상 출력).
* **새 수집기(Scraper) 추가:**
  1. `src/scrapers/base.py`의 `BaseScraper` 상속 클래스 구현
  2. `src/models.py`의 `SourceType`, `SOURCE_REGISTRY`, `SourcesConfig`에 등록
  3. `src/scrapers/collector.py`에 수집 연결
* **새 알림 채널 추가:** `src/services/`에 노티파이어 구현 후 `src/services/publisher.py`의 `DigestPublisher.publish()`에 연결
* **테스트 실행:**
  ```bash
  # dev 의존성 설치 후
  .venv/bin/pip install -e ".[dev]"
  .venv/bin/pytest
  ```
