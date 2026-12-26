# Horizon 운영·개발 인계 문서 (bitifij/Horizon)

> **한 줄 요약:** 내 컴퓨터를 꺼놔도 **매일 아침(07:15 KST) · 저녁(18:15 KST)** GitHub 무료 서버가 국내·글로벌 보안(레드팀) + AI/개발 뉴스를 수집하고, **Gemini API**로 채점·중복제거·한국어 요약한 뒤 **Slack + 웹사이트([bitifij.github.io/Horizon](https://bitifij.github.io/Horizon/))**로 자동 배달하는 시스템입니다.

---

## 1. 핵심: 어떤 API가 무슨 역할로 쓰이나?

이 시스템은 **인증이 필요한 API 2개** + **키가 필요 없는 공개 수집 API 4종** + **GitHub 자동 토큰**으로 돌아갑니다.

| API / 시크릿 | 키 위치 | 정확한 역할 (어디서 왜 호출하나?) | 과금 / 한도 |
| :--- | :--- | :--- | :--- |
| **Google Gemini API**<br>(`GOOGLE_API_KEY`) | 로컬 `.env`<br>GitHub Secrets | **AI 두뇌 전체 담당 (4단계 호출)**<br>① **프로필 분류:** 복수 후보 기사를 `레드팀` vs `AI/개발` 중 어디로 보낼지 판별<br>② **1차 채점 (0~10점):** 프로필 루브릭 기준으로 보도자료/노이즈 탈락시키고 핵심만 선별<br>③ **토픽 중복 병합:** 여러 언론사가 같은 사고를 보도하면 1건으로 합침<br>④ **2차 보강 & 한국어 작성:** 선별된 기사만 웹 검색 쿼리 생성 → 검색 결과·댓글을 종합해 최종 한국어 브리핑(`요약·공격 벡터·배경·시사점`) 작성 | **무료 티어** (분당 15회 제한 → `throttle_sec: 4.2`로 제어, 4개 모델 자동 Failover) |
| **Slack Incoming Webhook**<br>(`HORIZON_WEBHOOK_URL`) | 로컬 `.env`<br>GitHub Secrets | **최종 결과 푸시 알림**<br>완성된 한국어 브리핑을 기사별 1건씩 + 맨 마지막 전체 목차 요약으로 내 Slack 앱에 HTTPS POST 전송 (파이프라인 실패 시 에러 알림도 전송) | **무료** |
| **GitHub Actions / Pages**<br>(`GITHUB_TOKEN`, 자동) | GitHub 자동 주입 | **무료 실행 서버 + 웹 아카이브**<br>매일 07:15 / 18:15 KST에 Ubuntu 러너 실행 → 결과 Markdown을 `gh-pages` 브랜치에 커밋·배포 | **무료** (Public 레포 무제한) |
| **공개 수집 API (키 불필요)** | 설정 파일 (`config.github.json`) | • **RSS/Atom 13종:** 보안뉴스, 데일리시큐, KISA KNVD, BleepingComputer, The Hacker News, PortSwigger, Project Zero, Krebs, Schneier, LWN, GitHub Trending, GeekNews, Simon Willison<br>• **Google News RSS:** 이데일리·전자신문·지디넷 국내 보안 사건사고 키워드 검색<br>• **Hacker News Firebase API:** 인기 글 15건 + 상위 댓글 수집<br>• **GitHub Releases API:** `vllm`, `uv`, `rust` 신규 릴리스 수집<br>• **웹 검색 (`ddgs`):** 2차 보강 시 CVE·과거 사고 배경 팩트체크 | **무료 (인증 불필요)** |

---

## 2. 운영 스펙 (아침 · 저녁 2회 자동화)

* **레포지토리:** `https://github.com/bitifij/Horizon` (`upstream`: `Thysrael/Horizon`)
* **웹 브리핑 주소:** `https://bitifij.github.io/Horizon/`
* **자동 실행 스케줄 (`.github/workflows/daily-summary.yml`):**
  * **아침 브리핑 (`am`):** 매일 **07:15 KST** (`15 22 * * *` UTC) / 최근 12시간(`--hours 12`) → 밤사이 글로벌 레드팀·CVE·AI 이슈 중심
  * **저녁 브리핑 (`pm`):** 매일 **18:15 KST** (`15 9 * * *` UTC) / 최근 12시간(`--hours 12`) → 낮 동안 국내 보안 사건사고·KISA 공지 중심
* **파일명 분리 (덮어쓰기 방지):**
  * `HORIZON_EDITION=am|pm` 환경변수에 따라 로컬(`horizon-YYYY-MM-DD-am-ko.md`)과 웹(`YYYY-MM-DD-summary-am-ko.md`, 제목 `아침`/`저녁`)이 분리 저장됩니다.
* **섹션별 쿼터 (`5 / 7 / 5`, 회당 최대 17건):**
  * `kr-security` (국내 보안 사건사고 · 공지): 6.0점↑, 최대 5건
  * `redteam-sec` (글로벌 레드팀 · 해킹 · 취약점): 6.0점↑, 최대 7건
  * `ai-dev-trend` (AI · 개발 · 오픈소스 트렌드): 6.5점↑, 최대 5건

---

## 3. 운영자가 실제로 만지는 파일 (딱 4곳)

전체 레포 파일이 많아 보이지만, 원본 엔진(`src/`)과 테스트(`tests/` 81개)는 건드릴 필요가 없습니다.

| 파일 / 폴더 | 수정 목적 | Git 커밋 여부 |
| :--- | :--- | :---: |
| `.env` | 로컬 테스트용 `GOOGLE_API_KEY`, `HORIZON_WEBHOOK_URL` | ❌ (`.gitignore`) |
| `data/config.github.json`<br>(`data/config.json`) | 수집 소스 추가/제거, 컷오프 점수, 쿼터, Gemini 모델 체인 변경 | `config.github.json`만 ✅ |
| `profiles/kr-security/`<br>`profiles/redteam-sec/`<br>`profiles/ai-dev-trend/` | AI 채점 기준(`analysis.md`) 및 요약 관점(`enrichment.md`) 수정 — **Python 코드 수정 불필요** | ✅ |
| `.github/workflows/daily-summary.yml` | 실행 시각(`cron`), 수집 시간(`--hours 12`) 변경 | ✅ |

---

## 4. 자주 쓰는 운영 명령어 (Runbook)

```bash
cd /Users/jin/project/Horizon

# 1. 로컬에서 최근 12시간 브리핑 테스트 실행 (상세 로그 포함)
HORIZON_EDITION=pm .venv/bin/horizon -l INFO --hours 12

# 2. Slack 알림만 1초 만에 테스트 발송 (Gemini 호출 안 함)
.venv/bin/horizon-webhook --lang ko

# 3. 설정 변경 후 GitHub에 반영 (로컬 config.json → config.github.json 동기화)
cp data/config.json data/config.github.json
git add data/config.github.json && git commit -m "chore: update sources" && git push origin main

# 4. GitHub Actions 수동 즉시 실행 & 상태 확인
gh workflow run daily-summary.yml --repo bitifij/Horizon
gh run list --workflow=daily-summary.yml --repo bitifij/Horizon --limit 5
```

---

## 5. 트러블슈팅 (실제 겪고 해결한 케이스)

| 증상 / 에러 | 원인 | 해결 (이미 적용됨) |
| :--- | :--- | :--- |
| `429 RESOURCE_EXHAUSTED` | Gemini 무료 티어 15 RPM 초과 | `concurrency: 1`, `throttle_sec: 4.2` 유지 |
| `503 UNAVAILABLE` | 특정 Gemini 모델 일시적 과부하 | `ai.models` 4개 모델 자동 Failover 체인 적용 (`3.5-flash-lite` → `3.5-flash` → `3.1-flash-lite` → `3.7-flash`) |
| Slack `500 messages_tab_disabled` | Slack 앱 DM으로 Webhook 연결 시 기본 차단 | Slack 앱 설정 → `App Home` → `Messages Tab` On (또는 `#채널`에 연결) |
| 보안뉴스 RSS 수집 0건 | 구 URL(`media/news_rss.xml`) 빈 피드 | 신 URL(`https://www.boannews.com/rss/allArticle.xml`)로 교체 |
| Reddit 수집 0건 (`302 login`) | 비인증 요청 로그인 리다이렉트 차단 | `sources.reddit.enabled: false` 비활성화 |
