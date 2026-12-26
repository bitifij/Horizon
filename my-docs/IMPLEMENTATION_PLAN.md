# 나만의 보안(레드팀)·AI·개발 Horizon 뉴스 레이더 구축 계획

## Goal Description
`Thysrael/Horizon`을 기반으로 **보안 실무(특히 레드팀·해킹·취약점)**와 **AI·개발 트렌드**를 동시에 커버하되, **국내 보안 사건사고(보안뉴스·이데일리·데일리시큐·KISA)**와 **글로벌 레드팀/AI/개발 트렌드**가 서로 밀리지 않고 매일 아침 균형 있게 배달되는 개인 맞춤형 뉴스 레이더를 구축하고, **GitHub Actions + GitHub Pages**로 월 0원 자동 운영되도록 배포합니다.

```mermaid
flowchart LR
    subgraph Sources["수집 원천 (국내 + 글로벌)"]
        S1["국내 보안<br/>보안뉴스 · 데일리시큐 · KISA<br/>Google News KR (이데일리 등)"]
        S2["글로벌 레드팀/보안<br/>BleepingComputer · The Hacker News<br/>PortSwigger · Project Zero · Krebs · Schneier · LWN"]
        S3["AI · 개발 트렌드<br/>Hacker News · GitHub Trending<br/>GeekNews · Simon Willison · vLLM/uv/Rust"]
    end

    subgraph Profiles["맞춤형 프로필 (쿼터 보장)"]
        P1["kr-security<br/>최대 5건"]
        P2["redteam-sec<br/>최대 7건"]
        P3["ai-dev-trend<br/>최대 5건"]
    end

    S1 --> P1
    S2 --> P2
    S3 --> P3
    P1 & P2 & P3 --> G["GitHub Actions (07:15 KST 트리거 → 08:00 전 배포)<br/>→ GitHub Pages 웹 브리핑 (100% 한국어) + 선택 Webhook 알림"]
```

---

## User Review Required

> [!IMPORTANT]
> **Gemini 무료 티어(15 RPM) 기준 실행 시간 고려**
> 현재 `gemini-3.5-flash-lite` 무료 티어는 분당 15회 제한이 있어, 안전 간격(`throttle_sec: 4.2`) 기준 수집 아이템 60~80건을 분석할 때 약 6~8분 소요됩니다. GitHub Actions 무료 러너(최대 6시간 제한)에서는 전혀 문제없으나, 수집 소스별 상한을 적절히 조절해 매일 안정적으로 5~8분 내 완주되도록 설계합니다.

> [!NOTE]
> **국내 매체 수집 방식 (이데일리 보안 포함)**
> - **보안뉴스 / 데일리시큐 / KISA KNVD**는 전용 보안 RSS 피드를 직접 연결합니다.
> - **이데일리**는 보안 전용 RSS가 없으므로, Horizon 내장 `google_news` 스크래퍼(`language: "ko"`, `country: "KR"`)에 `(해킹 OR 랜섬웨어 OR 개인정보유출 OR 보안사고 OR 취약점) (site:edaily.co.kr OR site:etnews.com OR site:zdnet.co.kr)` 쿼리를 걸어 주식/일반 기사 노이즈 없이 국내 보안 사건사고만 정밀 수집합니다.

---

## Recommended Delivery & Schedule (제안)

1. **수신 채널 (추천 조합):**
   * **기본 아카이브 — GitHub Pages (웹):** 날짜별 전체 브리핑 열람 및 누적 아카이빙 (별도 서버/비용 0원).
   * **아침 알림 — 메신저 Webhook 1개 (선택, Slack / Discord / Telegram 중 평소 쓰시는 앱):** 이메일은 묻히기 쉬워, *"오늘 브리핑 완료 + 헤드라인 요약 + Pages 링크"*를 메신저 알림으로 받고 클릭해서 읽는 흐름이 가장 꾸준히 보게 됩니다. (당장 Webhook 없이 Pages로만 먼저 시작하고 나중에 URL 1개만 추가해도 됩니다.)
2. **발행 시각 (추천: `22:15 UTC` = 매일 오전 07:15 KST 트리거):**
   * GitHub Actions `schedule` cron은 정시(`0 *`)에 15~45분 지연되는 경우가 흔하고, 실행 자체도 약 7~9분 걸립니다.
   * **07:15 KST (`15 22 * * *` UTC)**에 트리거하면 지연이 있더라도 **오전 8:00 출근길 전에 딱 맞춰** 브리핑이 준비됩니다.

---

## Proposed Changes

### 1. 맞춤형 Processing Profiles 신설 (`profiles/`)
단일 `tech-news` 프로필 대신, 업무와 관심사에 최적화된 **3개 프로필**로 분리하여 각 영역에 맞는 채점 기준(0~10점)과 요약 블록 구조를 적용합니다.

#### [NEW] `profiles/redteam-sec/` (`profile.json`, `match.md`, `analysis.md`, `enrichment.md`)
* **대상:** 글로벌 레드팀, 해킹, 익스플로잇, 0-day/CVE, 공격 기법(TTP), AI/LLM 보안(프롬프트 인젝션·에이전트 보안), 악성코드/APT 분석.
* **채점 기준 (`analysis.md`):**
  * **9–10점:** 원격 코드 실행(RCE)/권한 상승 0-day, 실제 악용 중인 치명적 CVE, 새로운 레드팀 우회/공격 기법, 주요 AI 모델/에이전트 탈옥·보안 결함.
  * **7–8점:** 실전 PoC가 포함된 취약점 분석, 주요 보안 리서치(PortSwigger/Project Zero 등), 신규 오픈소스 레드팀 도구.
  * **0–4점:** 단순 벤더 홍보, 추상적 보안 캠페인, 기술적 세부 사항 없는 일반 기사.
* **출력 블록 (`enrichment.md`):**
  * `summary` (무엇이 어떻게 뚫렸는지 핵심 기술 요약)
  * `attack_vector` (영향 버전, CVE, 공격 조건/기법 — `web_search` 허용)
  * `background` (이전 취약점·연관 캠페인 맥락 — `history_search`, `web_search`)
  * `redteam_takeaway` (레드팀/공격자·방어자 관점 실무 시사점 및 대응)

#### [NEW] `profiles/kr-security/` (`profile.json`, `match.md`, `analysis.md`, `enrichment.md`)
* **대상:** 국내 보안 사건사고(해킹, 랜섬웨어, 개인정보 유출, 공급망 침해), KISA/KrCERT 보안공지, 국내 금융·공공 보안 규제/정책 변화.
* **채점 기준 (`analysis.md`):**
  * **9–10점:** 국내 주요 기업·기관 해킹/개인정보 유출 사고, KISA 긴급 보안 업데이트 권고, 국내 광범위 사용 SW 취약점.
  * **7–8점:** 국내 타깃 랜섬웨어/피싱 캠페인, 주요 보안 규제·과징금·법령 개정.
  * **0–4점:** 단순 행사/세미나/MOU/인사 보도자료, 기업 마케팅 기사 (강력 필터링).
* **출력 블록 (`enrichment.md`):**
  * `summary` (사건·공지 핵심: 대상, 규모, 원인, 현재 상태)
  * `background` (과거 유사 사고·동일 조직 이력 — `history_search`, `web_search`)
  * `impact` (국내 보안 실무자 관점 영향 및 즉시 점검/조치 사항)

#### [NEW] `profiles/ai-dev-trend/` (`profile.json`, `match.md`, `analysis.md`, `enrichment.md`)
* **대상:** 글로벌 AI 에이전트/모델/인프라(LLM 서빙·툴링), 오픈소스(GitHub Trending), 시스템/Rust/개발자 도구.
* **출력 블록 (`enrichment.md`):** `summary`, `background` (`history_search`, `web_search`), `impact`, `community_discussion` (HN 댓글 여론 요약).

---

### 2. 한국어 UI 고정 라벨 완성 (`src/ai/`)

#### [MODIFY] [localization.py](file:///Users/jin/project/Horizon/src/ai/localization.py)
* 현재 `LABELS`에 `en`, `zh`, `ru`, `ar`만 정의되어 있어 `ko` 설정 시 `From N items...`, `References`, `Tags`, 날짜 포맷 등이 영어로 표시됩니다.
* `"ko"` 로케일 딕셔너리를 추가하여 Markdown 및 GitHub Pages 브리핑 전체를 100% 자연스러운 한국어로 출력합니다.
  * 예: `"header": "Horizon 일간 브리핑"`, `"selected_items": "수집된 {total}건 중 핵심 이슈 {selected}건을 선별했습니다."`, `"references": "참고 링크"`, `"tags": "태그"`, `"published_at": "{dt.month}월 {dt.day}일 {dt:%H:%M}"`
* 각 신설 프로필의 `profile.json`에도 `"display_names": { "ko": "국내 보안 사건사고" }` 등을 지정해 섹션 제목까지 깔끔하게 한국어화합니다.

---

### 3. 소스 및 프로필별 쿼터 밸런싱 설정 (`data/`)

#### [MODIFY] [config.json](file:///Users/jin/project/Horizon/data/config.json) & [config.github.json](file:///Users/jin/project/Horizon/data/config.github.json)
* **프로필별 쿼터 보장 (`digest.group_by: "profile"`):**
  * `profile_order`: `["kr-security", "redteam-sec", "ai-dev-trend"]`
  * `max_items: 17` (`kr-security`: 최대 **5건**, `redteam-sec`: 최대 **7건**, `ai-dev-trend`: 최대 **5건** — 주력 분야 비중 확보 + 분야 간 균형 보장)
* **검증된 소스 구성 (실행 단계에서 모든 RSS URL 실제 HTTP 200 응답 검증 후 확정):**
  * **국내 보안 (`kr-security`):**
    * 보안뉴스 RSS (`http://www.boannews.com/media/news_rss.xml`)
    * 데일리시큐 RSS (`https://www.dailysecu.com/rss/allArticle.xml`)
    * KISA 보호나라/KNVD 보안공지 RSS (`https://knvd.krcert.or.kr/rss/security/notice`)
    * Google News KR (`language: "ko"`, `country: "KR"`, 이데일리·전자신문·지디넷 등 국내 보안 사건사고 키워드 쿼리, `max_results: 15`)
  * **글로벌 레드팀/보안 (`redteam-sec`):**
    * The Hacker News (`https://feeds.feedburner.com/TheHackersNews`)
    * BleepingComputer (`https://www.bleepingcomputer.com/feed/`)
    * PortSwigger Research (`https://portswigger.net/research/rss`)
    * Krebs on Security (`https://krebsonsecurity.com/feed/`)
    * Schneier on Security (`https://www.schneier.com/feed/atom/`)
    * Google Project Zero (`https://googleprojectzero.blogspot.com/feeds/posts/default`)
    * LWN.net (`https://lwn.net/headlines/rss`)
  * **AI · 개발 트렌드 (`ai-dev-trend`):**
    * Hacker News (상위 15건, 100점 이상)
    * GitHub Trending Daily (`https://mshibanami.github.io/GitHubTrendingRSS/daily/all.xml`)
    * GeekNews (`https://news.hada.io/rss/news`)
    * Simon Willison (`https://simonwillison.net/atom/everything/`)
    * GitHub Releases (`vllm-project/vllm`, `astral-sh/uv`, `rust-lang/rust`)
* `data/config.github.json`에 동일한 설정(시크릿 없이 `"api_key_env": "GOOGLE_API_KEY"`)을 동기화합니다.

---

### 4. GitHub Actions & GitHub Pages 자동화 활성화 (`.github/workflows/`)

#### [NEW] `.github/workflows/daily-summary.yml` (기존 `daily-summary.yml.disabled` 활성화 및 최적화)
* 스케줄: `cron: '15 22 * * *'` (매일 오전 07:15 KST 트리거 → Actions 지연 및 실행 시간 고려해 오전 8시 전 배포 완료) + `workflow_dispatch` (수동 실행)
* `GOOGLE_API_KEY` 시크릿 주입 및 `uv run horizon --hours 24` 실행 후 `gh-pages` 브랜치 자동 배포 (`keep_files: true`).
* GitHub Pages 사이트 설정(`docs/_config.yml`) 확인하여 한국어 브리핑이 깨짐 없이 노출되도록 점검합니다.

---

## Verification Plan

### Automated Tests
1. **설정 및 프로필 스키마 검증:**
   ```bash
   /Users/jin/project/Horizon/.venv/bin/python -c "from pathlib import Path; import json; from src.models import Config; from src.processing import ProfileRegistry; c = Config.model_validate(json.loads(Path('/Users/jin/project/Horizon/data/config.json').read_text())); ProfileRegistry.from_config(c, base_dir=Path('/Users/jin/project/Horizon')); print('ALL_VALID')"
   ```
2. **기존 유닛 테스트(로컬라이제이션·프로필·밸런싱) 통과 확인:**
   ```bash
   cd /Users/jin/project/Horizon && .venv/bin/pytest tests/test_output_language_config.py tests/test_profiles.py tests/test_balanced_digest.py
   ```
   *(필요 시 `pytest` 미설치면 `.venv/bin/pip install -e ".[dev]"` 선행)*
3. **모든 신규 RSS/Google News 피드 실접속 검증:**
   * 한국 보안 RSS(보안뉴스, 데일리시큐, KISA, Google News KR) 및 글로벌 레드팀 RSS(BleepingComputer, PortSwigger 등)가 HTTP 200 + 정상 피드 파싱되는지 사전 체크 후, 깨지거나 차단되는 URL은 즉시 대체/제거.

### Manual Verification
1. **로컬 End-to-End 실행 테스트:**
   * `.venv/bin/horizon -l INFO --hours 24` 실행 후 생성된 `data/summaries/horizon-YYYY-MM-DD-ko.md` 직접 확인:
     * 3개 섹션(`국내 보안 사건사고`, `글로벌 레드팀·보안`, `AI·개발 트렌드`)이 균형 있게 출력되는지
     * UI 라벨이 100% 한국어로 표시되는지
     * 국내 보안 보도자료/홍보성 노이즈가 잘 걸러지고 실제 사건사고·취약점이 잡히는지
2. **GitHub Actions 수동 실행 및 Pages 확인 (사용자 수행):**
   * 본인 Fork 레포에 Push → `GOOGLE_API_KEY` Secret 등록 → Actions `Run workflow` 실행 → `https://<GitHub_ID>.github.io/Horizon/` 페이지 정상 표시 확인.
