# Horizon 운영·개발 인계서 (`bitifij/Horizon`)

## 1. 시스템 개요

본 시스템은 `Thysrael/Horizon`을 기반으로 구축된 **보안(국내 사건사고 · 글로벌 레드팀) 및 AI·개발 트렌드 자동 수집·분석·배포 파이프라인**입니다. GitHub Actions를 통해 매일 오전/오후 2회 자동 실행되며, 수집된 정보를 Gemini API로 평가·중복 제거·맥락 보강한 뒤 Slack과 GitHub Pages로 발행합니다.

* **운영 레포지토리:** `https://github.com/bitifij/Horizon` (Upstream: `https://github.com/Thysrael/Horizon`)
* **웹 아카이브:** `https://bitifij.github.io/Horizon/`
* **실행 런타임:** Python 3.12+ (`uv`), GitHub Actions (`ubuntu-latest`)
* **발행 주기:** 매일 2회 (`07:15 KST` 오전판 / `18:15 KST` 오후판, 직전 12시간 수집)

---

## 2. 외부 API 및 인증 연동 명세

| 연동 대상 | 인증 방식 / 시크릿 키 | 호출 단계 및 책임 | Rate Limit 및 과금 정책 |
| :--- | :--- | :--- | :--- |
| **Google Gemini API** | `GOOGLE_API_KEY`<br>(로컬 `.env`, GitHub Secrets) | 1. **프로필 분류 (`ContentClassifier`):** 복수 후보 프로필이 지정된 항목의 섹션 라우팅<br>2. **1차 평가 (`ContentAnalyzer`):** 프로필 루브릭 기반 0~10점 채점 및 노이즈 필터링<br>3. **토픽 중복 병합 (`DigestSelector`):** 상이한 매체의 동일 사건 기사 병합<br>4. **2차 맥락 보강 및 요약 (`ContentEnricher`):** 검색 툴 쿼리 수립 및 최종 한국어 블록 작성 | Free Tier 15 RPM 제한<br>(`concurrency: 1`, `throttle_sec: 4.2`, 4개 모델 자동 Failover 적용) |
| **Slack Incoming Webhook** | `HORIZON_WEBHOOK_URL`<br>(로컬 `.env`, GitHub Secrets) | 최종 생성된 한국어 브리핑을 Slack으로 단방향 HTTPS POST 전송 (`summary_and_items` 모드). 파이프라인 실패 시 장애 알림 전송. | 무료 (메시지당 3,500자 분할 전송) |
| **GitHub Actions / Pages** | `GITHUB_TOKEN`<br>(GitHub Actions 자동 주입) | 스케줄 기반 워크플로우 실행 및 생성된 Markdown 문서를 `gh-pages` 브랜치로 자동 커밋·배포. | Public 레포지토리 기준 무료 |
| **RSS / Atom 피드 (13종)** | 인증 불필요 (공개 피드) | 국내 보안(보안뉴스, 데일리시큐, KISA KNVD), 글로벌 레드팀(THN, BleepingComputer, PortSwigger, Project Zero, Krebs, Schneier, LWN), AI·개발(GitHub Trending, GeekNews, Simon Willison) 수집. | 무료 |
| **Google News RSS Search** | 인증 불필요 (공개 엔드포인트) | 보안 전용 RSS가 없는 국내 주요 매체(이데일리, 전자신문, 지디넷) 대상 보안 사건사고 키워드 기반 검색 수집 (`hl=ko&gl=KR`). | 무료 (회당 최대 12건) |
| **Hacker News Firebase API** | 인증 불필요 (공개 REST API) | Hacker News 인기 게시물 상위 15건(100점 이상) 및 상위 댓글 수집. | 무료 |
| **GitHub REST API** | 인증 불필요 (공개 Releases) | `vllm-project/vllm`, `astral-sh/uv`, `rust-lang/rust` 신규 릴리스 노트 수집. | 무료 |
| **웹 검색 (`ddgs`)** | 인증 불필요 | 2차 보강 단계에서 CVE 세부 버전, 과거 유사 사고 등 원문에 누락된 사실 확인. | 무료 |

---

## 3. 운영 구성 및 발행 정책

### 3-1. 스케줄 및 에디션 분리 정책
* **워크플로우:** `.github/workflows/daily-summary.yml`
* **실행 시각:**
  * 오전판 (`HORIZON_EDITION=am`): `15 22 * * *` (UTC) = `07:15 KST` / `--hours 12` (야간 글로벌 보안·AI 이슈 중심)
  * 오후판 (`HORIZON_EDITION=pm`): `15 9 * * *` (UTC) = `18:15 KST` / `--hours 12` (주간 국내 보안 사건사고·공지 중심)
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

## 4. 주요 관리 대상 파일

업스트림 코어 엔진(`src/`) 및 테스트 스위트(`tests/`)는 유지하며, 운영 변경 시 아래 파일만 관리합니다.

| 경로 | 관리 목적 | Git 추적 |
| :--- | :--- | :---: |
| `.env` | 로컬 실행용 시크릿 (`GOOGLE_API_KEY`, `HORIZON_WEBHOOK_URL`) | 미추적 (`.gitignore`) |
| `data/config.github.json` | GitHub Actions 운영 설정 (소스, 모델 체인, 쿼터, Webhook) | 추적 |
| `data/config.json` | 로컬 테스트용 설정 (`config.github.json`과 동기화 유지) | 미추적 (`.gitignore`) |
| `profiles/{kr-security,redteam-sec,ai-dev-trend}/` | 프로필별 라우팅(`match.md`), 채점(`analysis.md`), 요약(`enrichment.md`), 블록 권한(`profile.json`) | 추적 |
| `.github/workflows/daily-summary.yml` | 실행 스케줄, 수집 시간창, `gh-pages` 배포 정의 | 추적 |

---

## 5. 운영 Runbook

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

## 6. 장애 대응 및 트러블슈팅

| 증상 / 오류 코드 | 원인 | 대응 방안 (현재 적용 상태) |
| :--- | :--- | :--- |
| `429 RESOURCE_EXHAUSTED` | Gemini Free Tier 분당 15회(RPM) 초과 | `analysis_concurrency: 1`, `enrichment_concurrency: 1`, `throttle_sec: 4.2` 유지 |
| `503 UNAVAILABLE` | 특정 Gemini 모델의 일시적 트래픽 과부하 | `ai.models` 4단계 자동 Failover 체인 적용 (`gemini-3.5-flash-lite` → `3.5-flash` → `3.1-flash-lite` → `3.7-flash`) |
| Slack `HTTP 500 (messages_tab_disabled)` | Slack 앱 DM 대상 Webhook 전송 시 기본 차단 | Slack App 설정 → `App Home` → `Messages Tab` 활성화 완료 (또는 전용 `#채널` 연결) |
| 보안뉴스 RSS 수집 0건 | 구 피드 URL(`media/news_rss.xml`) 응답 비어 있음 | 정상 피드 URL(`https://www.boannews.com/rss/allArticle.xml`)로 교체 완료 |
| Reddit 수집 0건 (`302 login`) | 비인증 요청에 대한 로그인 리다이렉트 차단 | `sources.reddit.enabled: false`로 비활성화 및 RSS 원천으로 대체 |
