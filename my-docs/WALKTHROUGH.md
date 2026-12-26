# 맞춤형 보안(레드팀)·AI·개발 Horizon 뉴스 레이더 구축 완료

## 1. 변경 사항 요약

### ① 맞춤형 Processing Profiles 3종 신설 (`profiles/`)
* **`profiles/kr-security/`** (`국내 보안 사건사고 · 공지`)
  * 국내 침해사고·랜섬웨어·개인정보 유출·KISA 보안공지·국내 보안 규제에 높은 점수를 부여하고, 행사/MOU/단순 보도자료 노이즈를 강력 필터링하도록 루브릭 설계.
  * 출력 블록: `summary`, `background` (`history_search`, `web_search`), `impact`.
* **`profiles/redteam-sec/`** (`글로벌 레드팀 · 해킹 · 취약점`)
  * 0-day/CVE, RCE/권한상승, 신규 공격 기법(TTP), 웹/클라우드/커널 취약점, AI/LLM 보안에 특화된 채점 기준과 출력 블록 설계.
  * 출력 블록: `summary`, `attack_vector` (`web_search`), `background` (`history_search`, `web_search`), `redteam_takeaway`.
* **`profiles/ai-dev-trend/`** (`AI · 개발 · 오픈소스 트렌드`)
  * AI 모델/에이전트/인프라, GitHub Trending, Rust·시스템 엔지니어링 중심.
  * 출력 블록: `summary`, `background`, `impact`, `community_discussion`.

### ② 한국어 UI 고정 라벨 완성 (`src/ai/localization.py`)
* [localization.py](file:///Users/jin/project/Horizon/src/ai/localization.py)의 `LABELS`에 `"ko"` 로케일을 추가해 헤더(`Horizon 일간 브리핑`), 선별 문구(`수집된 N건 중 핵심 이슈 M건을 선별했습니다.`), 날짜(`12월 25일 22:41`), 참고 링크, 태그 등 UI 전체를 100% 한국어화했습니다.

### ③ 국내 + 글로벌 소스 및 `5 / 7 / 5` 쿼터 설정 (`data/config.json`, `data/config.github.json`)
* **프로필별 쿼터 (`digest.group_by: "profile"`, `max_items: 17`):**
  * `kr-security`: 최대 5건
  * `redteam-sec`: 최대 7건
  * `ai-dev-trend`: 최대 5건
* **실접속 HTTP 200 검증 완료 원천:**
  * **국내 보안:** 보안뉴스 (`https://www.boannews.com/rss/allArticle.xml`), 데일리시큐, KISA KNVD 보안공지, Google News KR (이데일리·전자신문·지디넷 보안 사건사고 키워드 필터)
  * **글로벌 레드팀·보안:** The Hacker News, BleepingComputer, PortSwigger Research, Google Project Zero, Krebs on Security, Schneier on Security, LWN.net
  * **AI · 개발:** Hacker News(상위 15건), GitHub Trending Daily, GeekNews, Simon Willison, GitHub Releases(`vllm`, `uv`, `rust`)
* **Gemini 다중 모델 자동 장애조치(Failover) 체인 적용:**
  * 라이브 검증 중 단일 모델(`gemini-3.5-flash-lite`)에서 일시적 `503 UNAVAILABLE` 피크가 발생해, Horizon 내장 `AIModelList` 체인(`gemini-3.5-flash-lite` → `gemini-3.5-flash` → `gemini-3.1-flash-lite` → `gemini-3.7-flash`)으로 업그레이드해 503 장애 시 자동 우회하도록 보강했습니다.

### ④ GitHub Actions + GitHub Pages 자동화 활성화
* [.github/workflows/daily-summary.yml](file:///Users/jin/project/Horizon/.github/workflows/daily-summary.yml) 생성:
  * 스케줄: `cron: '15 22 * * *'` (매일 오전 07:15 KST 트리거 → Actions 지연 및 실행 시간 고려해 오전 8시 전 배포 완료) + `workflow_dispatch` 수동 실행 지원.
  * `data/config.github.json` 복사 → `GOOGLE_API_KEY` 시크릿 주입 실행 → `gh-pages` 브랜치 자동 배포.

---

## 2. 검증 결과

| 검증 항목 | 결과 | 비고 |
| :--- | :---: | :--- |
| 신규 RSS / Google News KR 실접속 체크 | **통과** | 구 보안뉴스 URL(`entries=0`) 제외하고 실데이터 피드(`allArticle.xml`, 50건)로 교체 완료 |
| `config.json` · `config.github.json` + 3종 프로필 스키마 검증 | **통과** | `AIModelList` 4개 모델 체인 및 `5/7/5` 쿼터 검증 완료 |
| 한국어 UI 라벨(`get_labels("ko")`) 검증 | **통과** | 헤더·날짜·태그·섹션명 100% 한국어 렌더링 확인 |
| 로컬 End-to-End 파이프라인 실실행 (`--hours 24`) | **통과** | **81건 수집 → 17건 선별(`5/7/5`) → 한국어 브리핑 생성 완료** ([horizon-2026-12-26-ko.md](file:///Users/jin/project/Horizon/data/summaries/horizon-2026-12-26-ko.md)) |

### 실제 생성된 브리핑 하이라이트 ([horizon-2026-12-26-ko.md](file:///Users/jin/project/Horizon/data/summaries/horizon-2026-12-26-ko.md))
* **국내 보안 사건사고 · 공지:** 네이버클라우드 공공기관용 NKS 해킹(9.0), 관세청 여행자 세관신고 웹 AI 해킹 86만명 유출(9.0), 연세대학교 랜섬웨어 의심 해킹(9.0)
* **글로벌 레드팀 · 해킹 · 취약점:** Lazarus Group 신형 `BLINDINGCAN` 백도어(X25519+ChaCha20, 7.0 — `공격 벡터`·`레드팀 시사점` 포함), WebRTC 기반 디지털 스키머(6.0)
* **AI · 개발 · 오픈소스 트렌드:** 구글 3D 인체 제어 오픈소스 모델 GNM(8.0), Blackwell 전용 MoE 추론 엔진 Basalt(8.0)

---

## 3. GitHub 배포 마무리 체크리스트 (사용자 수행)

로컬 구축과 검증은 모두 끝났습니다. 이제 본인 GitHub에서 아래 4단계만 하시면 매일 오전 8시 전에 자동 발행됩니다:

1. [Thysrael/Horizon](https://github.com/Thysrael/Horizon) **Fork** → 본인 레포 생성
2. 로컬 `/Users/jin/project/Horizon`에서 본인 Fork 레포로 remote 변경 후 Push:
   ```bash
   cd /Users/jin/project/Horizon
   git remote set-url origin https://github.com/<본인ID>/Horizon.git
   git add profiles/kr-security profiles/redteam-sec profiles/ai-dev-trend src/ai/localization.py data/config.github.json .github/workflows/daily-summary.yml
   git commit -m "feat: add Korean redteam/security/AI radar profiles and GitHub Actions"
   git push origin main
   ```
   *(참고: `.env`와 `data/config.json`은 `.gitignore` 처리되어 있어 절대 올라가지 않습니다.)*
3. 본인 Fork 레포 **Settings → Secrets and variables → Actions**에 `GOOGLE_API_KEY` 등록
4. **Actions → Daily Horizon Summary → Run workflow** 1회 수동 실행 후, **Settings → Pages**에서 Branch를 `gh-pages / (root)`로 설정!
