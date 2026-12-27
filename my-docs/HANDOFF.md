# Horizon 운영·개발 인계서 (`bitifij/Horizon`)

## 1. 시스템 개요

본 시스템은 `Thysrael/Horizon`을 기반으로 구축된 **보안(국내 사건사고 · 글로벌 레드팀) 및 AI·개발 트렌드 자동 수집·분석·배포 파이프라인**입니다. GitHub Actions를 통해 매일 오전/오후 2회 자동 실행되며, 수집된 정보를 Gemini API로 평가·중복 제거·맥락 보강한 뒤 Slack과 GitHub Pages로 발행합니다.

* **운영 레포지토리:** `https://github.com/bitifij/Horizon` (Upstream: `https://github.com/Thysrael/Horizon`)
* **웹 아카이브:** `https://bitifij.github.io/Horizon/`
* **실행 런타임:** Python 3.12+ (`uv`), GitHub Actions (`ubuntu-latest`)
* **발행 주기:** 매일 2회 (`06:37 KST` 오전판 / `17:43 KST` 오후판, 직전 14시간 수집 — 정각 큐 폭주 회피 및 2시간 오버랩)

---

## 2. 외부 API 및 인증 연동 명세

| 연동 대상 | 인증 방식 / 시크릿 키 | 호출 단계 및 책임 | Rate Limit 및 과금 정책 |
| :--- | :--- | :--- | :--- |
| **Google Gemini API** | `GOOGLE_API_KEY`<br>(로컬 `.env`, GitHub Secrets) | 1. **프로필 분류 (`ContentClassifier`):** 복수 후보 프로필이 지정된 항목의 섹션 라우팅<br>2. **1차 평가 (`ContentAnalyzer`):** 프로필 루브릭 기반 0~10점 채점 및 노이즈 필터링<br>3. **토픽 중복 병합 (`DigestSelector`):** 상이한 매체의 동일 사건 기사 병합<br>4. **2차 맥락 보강 및 요약 (`ContentEnricher`):** 검색 툴 쿼리 수립 및 최종 한국어 블록 작성 | Free Tier 15 RPM 제한<br>(`concurrency: 1`, `throttle_sec: 4.2`, 4개 모델 자동 Failover 적용) |
| **Slack Incoming Webhook** | `HORIZON_WEBHOOK_URL`<br>(로컬 `.env`, GitHub Secrets) | 최종 생성된 한국어 브리핑을 Slack으로 단방향 HTTPS POST 전송 (`platform: "slack"`, `mrkdwn` 자동 변환, `summary_and_items` 모드, 웹 아카이브 링크 포함). 파이프라인 실패 시 장애 알림 전송. | 무료 (메시지당 3,400자 분할 전송) |
| **GitHub Actions / Pages** | `GITHUB_TOKEN`<br>(GitHub Actions 자동 주입) | 스케줄 기반 워크플로우 실행 및 생성된 Markdown 문서를 `gh-pages` 브랜치로 자동 커밋·배포. | Public 레포지토리 기준 무료 |
| **RSS / Atom 피드 (15종)** | 인증 불필요 (공개 피드) | 국내 보안(보안뉴스, 데일리시큐, KISA KNVD 보안공지/공개 취약점), 글로벌 레드팀(CISA Advisories, THN, BleepingComputer, PortSwigger, Project Zero, Krebs, Schneier, LWN), AI·개발(GitHub Trending, GeekNews, Simon Willison) 수집. | 무료 |
| **Google News RSS Search** | 인증 불필요 (공개 엔드포인트) | 보안 전용 RSS가 없는 국내 주요 매체(이데일리, 전자신문, 지디넷) 대상 보안 사건사고 키워드 기반 검색 수집 (`hl=ko&gl=KR`). | 무료 (회당 최대 12건) |
| **Hacker News Firebase API** | 인증 불필요 (공개 REST API) | Hacker News 인기 게시물 상위 15건(100점 이상) 및 상위 댓글 수집. | 무료 |
| **GitHub REST API** | 인증 불필요 (공개 Releases) | `vllm-project/vllm`, `astral-sh/uv`, `rust-lang/rust` 신규 릴리스 노트 수집. | 무료 |
| **웹 검색 (`ddgs`)** | 인증 불필요 | 2차 보강 단계에서 CVE 세부 버전, 과거 유사 사고 등 원문에 누락된 사실 확인. | 무료 |

---

## 3. 운영 구성 및 발행 정책

### 3-1. 스케줄 및 에디션 분리 정책
* **워크플로우:** `.github/workflows/daily-summary.yml`
* **실행 시각:**
  * 오전판 (`HORIZON_EDITION=am`): `37 21 * * *` (UTC) = `06:37 KST` / `--hours 14` (야간 글로벌 보안·AI 이슈 중심, 정각 폭주 회피 및 cron 지연 대비 2시간 오버랩)
  * 오후판 (`HORIZON_EDITION=pm`): `43 8 * * *` (UTC) = `17:43 KST` / `--hours 14` (주간 국내 보안 사건사고·공지 중심, 정각 폭주 회피 및 cron 지연 대비 2시간 오버랩)
* **산출물 파일명 규칙 (동일 날짜 덮어쓰기 방지):**
  * 로컬 아카이브: `data/summaries/horizon-YYYY-MM-DD-{am|pm}-ko.md`
  * GitHub Pages: `docs/_posts/YYYY-MM-DD-summary-{am|pm}-ko.md` (제목: `Horizon Summary: YYYY-MM-DD 아침|저녁 (KO)`)

### 3-2. 프로필별 선별 기준 및 쿼터 (`digest.group_by: "profile"`, 회당 최대 17건)

| 프로필 ID | 섹션명 | 컷오프 (`threshold`) | 최대 선별 건수 | 주요 평가 기준 |
| :--- | :--- | :---: | :---: | :--- |
| `kr-security` | 국내 보안 사건사고 · 공지 | 6.0 | 5건 | 국내 침해사고, 랜섬웨어, 개인정보 유출, KISA 보안공지 (홍보/행사 기사 필터링) |
| `redteam-sec` | 글로벌 레드팀 · 해킹 · 취약점 | 6.0 | 7건 | 0-day/CVE, RCE/권한상승, 신규 공격 기법(TTP), AI/LLM 보안 리서치 |
| `ai-dev-trend` | AI · 개발 · 오픈소스 트렌드 | 6.5 | 5건 | AI 모델·에이전트·인프라, GitHub Trending, Rust·시스템 엔지니어링 |

---

## 4. GitHub Actions 및 GitHub Pages 배포 아키텍처

본 시스템은 별도 웹 서버 없이 **GitHub Actions(스케줄 실행)**, **브랜치 분리(`main` / `gh-pages`)**, **GitHub Pages(정적 호스팅 + Jekyll 빌드)** 조합으로 운영됩니다.

```text
[main 브랜치] (코드 · 프로필 · 워크플로우)
      │  매일 06:37 / 17:43 KST (on.schedule) 또는 수동 실행 (workflow_dispatch)
      ▼
[GitHub Actions: ubuntu-latest] (.github/workflows/daily-summary.yml)
      │  1. data/config.github.json → data/config.json 복사
      │  2. origin/gh-pages _posts/*.md → data/summaries/horizon-*.md 복원 (history_search용)
      │  3. secrets.* (GOOGLE_API_KEY, HORIZON_WEBHOOK_URL) 환경변수 주입
      │  4. uv run horizon --hours 14 실행 → docs/_posts/YYYY-MM-DD-summary-{am|pm}-ko.md 생성
      │  5. peaceiris/actions-gh-pages@v4 (publish_dir: ./docs, keep_files: true, enable_jekyll: true)
      ▼
[gh-pages 브랜치] (Markdown · _config.yml · CSS/JS 누적 저장)
      │  푸시 감지 시 GitHub 내장 Jekyll 자동 빌드 (pages build and deployment)
      ▼
[GitHub Pages CDN] https://bitifij.github.io/Horizon/ (HTTPS 자동 제공)
```

### 4-1. GitHub Actions 핵심 설정 (`.github/workflows/daily-summary.yml`)
* **트리거 (`on`):** `schedule` (`cron`은 UTC 기준: `37 21 * * *` = `06:37 KST`, `43 8 * * *` = `17:43 KST`) 및 `workflow_dispatch`(Actions 탭 수동 실행 버튼).
* **권한 (`permissions`):** `contents: write` — `gh-pages` 브랜치 커밋·푸시 권한. (`GITHUB_TOKEN`은 GitHub가 실행 시 자동 주입)
* **시크릿 등록 경로:** `Settings → Secrets and variables → Actions → New repository secret` (`GOOGLE_API_KEY`, `HORIZON_WEBHOOK_URL`). 워크플로우 로그에는 `***`로 마스킹됩니다.

### 4-2. GitHub Pages 활성화 및 브랜치 분리 정책
* **`main` vs `gh-pages`:** 소스코드·프로필·설정은 `main`에만 유지하고, 일일 발행 산출물은 `gh-pages` 브랜치에만 누적(`keep_files: true`)하여 `main` 커밋 이력을 오염시키지 않습니다.
* **최초 1회 활성화:**
  * 웹 UI: `Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: gh-pages / (root) → Save`
  * CLI (`gh` API):
    ```bash
    gh api -X POST repos/bitifij/Horizon/pages \
      -f "source[branch]=gh-pages" \
      -f "source[path]=/"
    ```
* **주의:** Fork 직후에는 원작자(`Thysrael/Horizon`)의 과거 영문/중문 포스트가 `gh-pages`에 함께 복제되므로, 운영 전환 시 과거 포스트를 정리하고 `lang: ko` 전용 인덱스를 유지합니다.

---

## 5. Jekyll HTML 변환 및 웹 UI 커스터마이징 가이드

현재는 `enable_jekyll: true` 설정으로 GitHub 내장 Jekyll이 `_posts/*.md`를 정적 HTML로 자동 변환합니다. 디자인·레이아웃·빌드 엔진은 아래 4단계로 제어할 수 있습니다.

| 단계 | 수정 대상 | 제어 가능 범위 |
| :--- | :--- | :--- |
| **1. 테마 교체** | `docs/_config.yml` (`theme:` / `remote_theme:`) | 기본 테마(`jekyll-theme-cayman`)를 다른 Jekyll 테마로 교체. `url: "https://bitifij.github.io"`, `baseurl: "/Horizon"`, `future: true`(KST 날짜 선행 발행 허용) 유지 필요 |
| **2. 목록·CSS/JS 커스터마이징** *(현재 방식)* | `docs/index.md`<br>`docs/_includes/head-custom.html`<br>`docs/assets/css/horizon.css`<br>`docs/assets/js/horizon.js` | `docs/index.md`의 Liquid 필터(`site.posts | where: "lang", "ko"`)로 표시 대상 제어. CSS/JS로 점수 배지, 한국어 `태그:` 및 `google_news ·` 출처 스타일, 불필요한 `EN/中文` 토글 숨김 처리 |
| **3. HTML 뼈대 재작성** | `docs/_layouts/default.html` *(신규 생성)* | 테마 기본 레이아웃을 오버라이드하여 `<header>`, 사이드바, 목차, `{{ content }}` 배치 등 최종 HTML 마크업 구조를 직접 설계 |
| **4. Jekyll 비활성화 (커스텀 빌드)** | `enable_jekyll: false` 또는 `docs/.nojekyll` 추가 | Jekyll 변환을 중지하고 Python(Jinja2)·React·Vite·Astro 등으로 직접 생성한 정적 HTML/JS 번들을 `gh-pages`에 배포 |

---

## 6. GitHub Push 포함·제외 기준

원격 저장소 반영 대상은 **실행 필수 여부**와 **민감 정보·로컬 산출물 여부** 기준으로 분리합니다.

| 구분 | 대상 경로 | 기준 및 사유 |
| :--- | :--- | :--- |
| **`main` Push 포함** | `data/config.github.json` | GitHub Actions 운영 설정 (시크릿 값 대신 환경변수명만 참조) |
| **`main` Push 포함** | `profiles/{kr-security,redteam-sec,ai-dev-trend}/*` | Actions 러너가 참조하는 맞춤형 프로필 3종 |
| **`main` Push 포함** | `src/ai/localization.py`<br>`src/storage/manager.py`<br>`src/services/pages.py`<br>`src/services/webhook.py` | 한국어 UI 라벨, `am`/`pm` 파일명 분리, Slack `mrkdwn` 변환용 최소 패치 (4개 파일) |
| **`main` Push 포함** | `.github/workflows/daily-summary.yml` | 정기 실행 스케줄, 시크릿 매핑 및 `gh-pages` 배포 정의 |
| **`main` Push 포함** | `docs/_config.yml`, `docs/index.md`, `docs/assets/js/horizon.js` | GitHub Pages Jekyll 설정, 한국어 인덱스 및 UI 스크립트 |
| **`main` Push 포함** | `my-docs/*` | 원본 `docs/`와 구분된 운영·기술 문서 (민감 정보 없음; Public 공개 주의) |
| **`gh-pages` 전용** | `_posts/YYYY-MM-DD-summary-{am|pm}-ko.md` 및 정적 `docs/` | Actions 자동 배포로 누적되는 발행 산출물 (`main` 미포함) |
| **제외 (`.gitignore`)** | `.env` | 실제 `GOOGLE_API_KEY`, `HORIZON_WEBHOOK_URL` 보관 (GitHub은 Repository Secrets 사용) |
| **제외 (`.gitignore`)** | `data/config.json` | 로컬 테스트용 설정 파일 |
| **제외 (`.gitignore`)** | `.venv/`, `__pycache__/` | 로컬 Python 가상환경 및 바이트코드 캐시 |
| **제외 (`.gitignore`)** | `data/summaries/`, 로컬 `docs/_posts/` | 로컬 수동 실행으로 생성된 일회성 브리핑 산출물 |

---

## 7. 주요 관리 대상 파일

업스트림 코어 엔진(`src/` 나머지) 및 테스트 스위트(`tests/`)는 유지하며, 운영 변경 시 아래 파일만 관리합니다.

| 경로 | 관리 목적 | Git 추적 |
| :--- | :--- | :---: |
| `.env` | 로컬 실행용 시크릿 (`GOOGLE_API_KEY`, `HORIZON_WEBHOOK_URL`) | 미추적 (`.gitignore`) |
| `data/config.github.json` | GitHub Actions 운영 설정 (소스, 모델 체인, 쿼터, Webhook) | 추적 |
| `data/config.json` | 로컬 테스트용 설정 (`config.github.json`과 동기화 유지) | 미추적 (`.gitignore`) |
| `profiles/{kr-security,redteam-sec,ai-dev-trend}/` | 프로필별 라우팅(`match.md`), 채점(`analysis.md`), 요약(`enrichment.md`), 블록 권한(`profile.json`) | 추적 |
| `.github/workflows/daily-summary.yml` | 실행 스케줄, 수집 시간창, `gh-pages` 배포 정의 | 추적 |
| `docs/_config.yml`, `docs/index.md`, `docs/assets/js/horizon.js` | GitHub Pages 호스트/Jekyll 설정, 한국어 브리핑 목록 필터 및 UI 스타일링 | 추적 |

---

## 8. 운영 Runbook

```bash
cd /Users/jin/project/Horizon

# 1. 로컬 파이프라인 수동 실행 (최근 12시간, 상세 로그 출력)
HORIZON_EDITION=pm .venv/bin/horizon -l INFO --hours 12

# 2. Slack Webhook 단독 발송 테스트 (Gemini API 호출 없음)
.venv/bin/horizon-webhook --lang ko

# 3. 로컬 설정 변경 사항을 GitHub Actions 운영 설정에 반영 및 배포
cp data/config.json data/config.github.json
git add data/config.github.json
git commit -m "chore: update Horizon operating config"
git push origin main

# 4. GitHub Actions 수동 트리거 및 실행 이력 조회
gh workflow run daily-summary.yml --repo bitifij/Horizon
gh run list --workflow=daily-summary.yml --repo bitifij/Horizon --limit 5
```

---

## 9. 장애 대응 및 트러블슈팅

| 증상 / 오류 코드 | 원인 | 대응 방안 (현재 적용 상태) |
| :--- | :--- | :--- |
| `429 RESOURCE_EXHAUSTED` | Gemini Free Tier 분당 15회(RPM) 초과 | `analysis_concurrency: 1`, `enrichment_concurrency: 1`, `throttle_sec: 4.2` 유지 |
| `503 UNAVAILABLE` | 특정 Gemini 모델의 일시적 트래픽 과부하 | `ai.models` 4단계 자동 Failover 체인 적용 (`gemini-3.5-flash-lite` → `3.5-flash` → `3.1-flash-lite` → `3.7-flash`) |
| Slack `HTTP 500 (messages_tab_disabled)` | Slack 앱 DM 대상 Webhook 전송 시 기본 차단 | Slack App 설정 → `App Home` → `Messages Tab` 활성화 완료 (또는 전용 `#채널` 연결) |
| 보안뉴스 RSS 수집 0건 | 구 피드 URL(`media/news_rss.xml`) 응답 비어 있음 | 정상 피드 URL(`https://www.boannews.com/rss/allArticle.xml`)로 교체 완료 |
| Reddit 수집 0건 (`302 login`) | 비인증 요청에 대한 로그인 리다이렉트 차단 | `sources.reddit.enabled: false`로 비활성화 및 RSS 원천으로 대체 |
| GitHub Actions 스케줄 지연 · 조용한 드롭(Silent Drop) | 매시 정각(`:00`) 전 세계 cron 트래픽 폭주로 대기열 지연·누락(별도 알림 없음) | 비정형 분(`37 21 * * *` = `06:37 KST`, `43 8 * * *` = `17:43 KST`)으로 분산 및 `--hours 14` 오버랩 적용. 100% 정시 보장이 필요하면 외부 크론(`cron-job.org` 등)으로 `workflow_dispatch` API 호출 |
