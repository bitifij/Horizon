---
layout: default
title: "Horizon Summary: 2026-12-28 아침 (KO)"
date: 2026-12-28
lang: ko
---

{% raw %}
> 수집된 126건 중 핵심 이슈 16건을 선별했습니다.

---

**국내 보안 사건사고 · 공지**
1. [편의점 CU 관리 앱 해킹으로 점주 및 근무자 4만8천여 명 개인정보 유출](#item-kr-security-1) ⭐️ 9.0/10
2. [LG CNS 공급망 해킹으로 투썸플레이스 등 고객사 임직원 개인정보 유출 발생](#item-kr-security-2) ⭐️ 9.0/10
3. [교보증권, 외부 IP 비정상 접근으로 고객 및 임직원 개인정보 유출](#item-kr-security-3) ⭐️ 9.0/10
4. [랜섬웨어 그룹 '옵소프트', 연세대 데이터 420GB 탈취 주장](#item-kr-security-4) ⭐️ 9.0/10
5. [클라우드 콜센터 솔루션 기업 매트릭스클라우드 해킹으로 개인정보 유출 발생](#item-kr-security-5) ⭐️ 9.0/10

**글로벌 레드팀 · 해킹 · 취약점**
1. [PyPI 라이브러리 AdalFlow, 9개 버전에서 자격 증명 탈취 백도어 발견](#item-redteam-sec-1) ⭐️ 9.0/10
2. [Debian Linux anacron 패키지에서 발견된 루트 권한 백도어](#item-redteam-sec-2) ⭐️ 9.0/10
3. [Starlink 사용자 단말기 하드웨어 및 소프트웨어 취약점 연구](#item-redteam-sec-3) ⭐️ 8.0/10
4. [공식 Ansible 레지스트리 침해 사고 분석](#item-redteam-sec-4) ⭐️ 8.0/10
5. [Cacti, Nginx 환경에서 인증 없는 관리자 계정 생성 취약점 노출](#item-redteam-sec-5) ⭐️ 8.0/10
6. [React2Shell 공격자가 LiteLLM 마스터 키를 탈취하고 백만 달러 예산의 가상 키를 생성함](#item-redteam-sec-6) ⭐️ 7.0/10
7. [CryRaster: npm 패키지 SVG 로고에 64MB 윈도우 RAT 은닉](#item-redteam-sec-7) ⭐️ 7.0/10

**AI · 개발 · 오픈소스 트렌드**
1. [리만 가설 Lean 형식화 데이터셋 Riemann-8K 공개](#item-ai-dev-trend-1) ⭐️ 8.0/10
2. [OpenSSH 10.7 출시: 양자내성 하이브리드 서명 기본 적용](#item-ai-dev-trend-2) ⭐️ 8.0/10
3. [FastAPI, FastMCP 기반 Model Context Protocol\(MCP\) 공식 지원 추가](#item-ai-dev-trend-3) ⭐️ 7.0/10
4. [중국 전자여권 인증서 및 북한 서명 기관에서 RSA 암호화 취약점 발견](#item-ai-dev-trend-4) ⭐️ 7.0/10

---

## 국내 보안 사건사고 · 공지

<a id="item-kr-security-1"></a>
### [편의점 CU 관리 앱 해킹으로 점주 및 근무자 4만8천여 명 개인정보 유출](https://www.boannews.com/news/articleView.html?idxno=148285) ⭐️ 9.0/10

BGF리테일이 운영하는 편의점 CU의 점포 관리 앱 'CU스쿨' 서버에 외부 침입이 발생하여 점주와 근무자 등 총 4만8,469명의 개인정보가 유출되었다. 유출된 정보에는 이름, 휴대전화번호, 회원번호, 점포명, 점포 주소 등이 포함되었으며, 일부 근무자의 경우 근무 기간과 급여액 등의 민감 정보도 노출되었다. 대부분 비식별화 처리된 데이터이나 이 중 1,690건은 마스킹되지 않은 상태였던 것으로 확인되었다.

rss · 보안뉴스 · 12월 28일 17:03

**「배경」** 이번 사건은 국내 대형 프랜차이즈 및 유통 기업의 모바일 점포 관리 애플리케이션을 겨냥한 외부 침해사고로 발생했다. 관리자 및 점주·근무자를 대상으로 운영되는 부가 서비스 서버가 공격에 노출되면서 대규모 비식별·식별 개인정보가 유출되는 결과로 이어졌다.

**「대응 및 영향」** 국내 기업들은 임직원 및 가맹점주 관리용 애플리케이션과 웹 서버에 대한 외부 접근 통제 및 취약점 점검을 즉각 실시해야 한다. 특히 마스킹 처리되지 않은 민감 데이터가 포함된 만큼 관련 대상자들의 2차 피해 방지를 위한 후속 조치와 당국의 조사가 진행될 예정이다.

**태그**: `#Data Breach`, `#Personal Information Leak`, `#BGF Retail`, `#CU`, `#Incident Response`

---

<a id="item-kr-security-2"></a>
### [LG CNS 공급망 해킹으로 투썸플레이스 등 고객사 임직원 개인정보 유출 발생](https://www.boannews.com/news/articleView.html?idxno=148284) ⭐️ 9.0/10

LG CNS가 위탁 운영하는 인사시스템 지원 서비스\(G-CSS\)가 외부 불법 접근으로 인해 침해사고를 겪으면서 투썸플레이스를 포함한 복수 고객사의 임직원 개인정보가 유출되었다. 투썸플레이스는 27일 공지사항을 통해 이 같은 사실을 통보받았다고 밝혔다. 이에 따라 관계기관 신고와 함께 LG CNS에 사고 경위 및 피해 범위 소명, 차단 조치를 요구하며 추가 피해 방지 절차에 착수했다.

rss · 보안뉴스 · 12월 28일 15:52

**「배경」** 최근 IT 서비스 공급망을 겨냥한 외부 공격이 증가하는 가운데, 이번 사고는 단일 기업의 자체 시스템을 넘어 외주 위탁 운영사와 연결된 공급망 전반의 보안 취약점이 연쇄적인 고객사 피해로 이어질 수 있음을 보여준다. 주요 대형 IT 서비스 업체의 관리 시스템 침해가 다수 기업의 민감한 내부 정보 유출로 직결되는 구조적 위험이 부각되고 있다.

**「영향 및 대응」** 유사한 인사관리 및 위탁 시스템을 이용 중인 국내 기업들은 공급망 업체의 보안 침해 이력을 점검하고 접근 통제 현황을 재확인해야 한다. 특히 위탁 서비스 연동 구간에 대한 모니터링 강화와 함께, 개인정보 유출 통지 및 신고 관련 규제 준수 여부를 신속히 점검할 필요가 있다.

**태그**: `#개인정보유출`, `#공급망해킹`, `#LG CNS`, `#투썸플레이스`, `#침해사고`

---

<a id="item-kr-security-3"></a>
### [교보증권, 외부 IP 비정상 접근으로 고객 및 임직원 개인정보 유출](https://www.boannews.com/news/articleView.html?idxno=148280) ⭐️ 9.0/10

교보증권은 홈페이지 내 비로그인 조회 서비스를 통한 외부 IP의 비정상적인 반복 접속으로 고객과 임직원 등 총 992명의 개인정보가 유출됐다고 밝혔다. 회사는 지난 25일 오전 1시 54분경 발생한 접속을 당일 오후 4시 23분경 인지하였으며, 유출된 항목에는 ID, 전화번호, 고객명, 암호화된 고유식별번호, 계좌명, 주소, 이메일 등이 포함되었다. 유출 대상자에게는 문자 및 이메일을 통해 개별 안내가 완료되었으나, 최초 침입 시점과 구체적인 취약점 유형은 공지되지 않았다.

rss · 보안뉴스 · 12월 28일 14:41

**「배경 및 동향」** 최근 국내 증권사를 대상으로 한 해킹 사고가 잇따르고 있으며, 금융권 웹 서비스의 비인증 조회 구간을 악용한 외부 침해 시도가 지속적으로 보고되고 있다.

**「대응 및 영향」** 금융권 기업들은 비로그인 기반의 웹 조회 서비스에 대한 접근 통제 상태를 점검하고, 비정상적인 대량 IP 요청에 대한 실시간 탐지 및 차단 체계를 강화해야 한다.

**태그**: `#data breach`, `#financial security`, `#incident response`, `#South Korea`

---

<a id="item-kr-security-4"></a>
### [랜섬웨어 그룹 '옵소프트', 연세대 데이터 420GB 탈취 주장](https://www.boannews.com/news/articleView.html?idxno=148267) ⭐️ 9.0/10

랜섬웨어 그룹 '옵소프트\(Obsoft\)'가 연세대학교의 서버를 해킹하여 420GB 규모의 내부 데이터를 탈취했다고 주장했다. 해당 그룹은 다크웹 사이트를 통해 졸업생, 교직원, 재학생을 포함한 360만 9,505건 이상의 개인정보 기록을 확보했다고 밝혔다. 현재 대학 측의 공식 대응 및 피해 규모에 대한 구체적인 확인 절차가 진행 중이다.

rss · 보안뉴스 · 12월 28일 13:12

**「배경 정보」** 연세대학교는 올해 이미 두 차례의 해킹으로 인한 개인정보 유출 사고를 겪은 바 있다. 이번 사건은 대학 내 보안 체계의 취약점이 지속적으로 노출되고 있음을 시사한다.

**「보안 영향」** 유출된 데이터에 재학생 및 교직원의 민감한 정보가 포함된 만큼, 대학 구성원들은 계정 비밀번호 변경 및 2단계 인증 활성화 등 즉각적인 보안 조치를 취해야 한다.

**태그**: `#ransomware`, `#data breach`, `#Yonsei University`, `#personal information leakage`, `#dark web`

---

<a id="item-kr-security-5"></a>
### [클라우드 콜센터 솔루션 기업 매트릭스클라우드 해킹으로 개인정보 유출 발생](https://www.dailysecu.com/news/articleView.html?idxno=210573) ⭐️ 9.0/10

클라우드 기반 고객상담 솔루션 기업 매트릭스클라우드\(MatrixCloud\)가 웹 프로그램 취약점을 악용한 해킹 공격을 받아 일부 고객사 이용자의 개인정보가 유출되었습니다. 현재 동원F&amp;B 고객 전화번호가 포함된 녹음 파일명 등 5,168건의 정보 유출이 확인되었으나, 전체 피해 규모와 대상 고객사 명단은 아직 밝혀지지 않았습니다. 매트릭스클라우드는 12월 28일 공식 홈페이지에 침해사고 안내문과 사과문을 게시하고 대응 조치를 진행 중입니다.

rss · 데일리시큐 · 12월 29일 00:19

**「배경」** 고객상담센터 솔루션은 금융 및 공공기관 등 다수 기업이 도입해 운용하는 핵심 인프라로, 공급망 침해 발생 시 2차 피해로 확산될 위험이 큽니다. 이번 사건 역시 웹 애플리케이션 취약점을 통해 상담 녹음 파일 데이터에 접근 권한이 침해된 공급망 보안 사고 사례입니다.

**「보안 대책 및 영향」** 매트릭스클라우드 솔루션을 도입한 기업 및 보안 담당자는 웹 취약점 점검과 함께 녹음 파일 관리 서버의 접근 제어 상태를 즉각 점검해야 합니다. 아울러 유출된 전화번호를 악용한 스미싱이나 피싱 등 2차 피해를 예방하기 위한 모니터링 및 안내 조치가 필요합니다.

**태그**: `#data breach`, `#cloud security`, `#supply chain attack`, `#personal data leak`, `#web vulnerability`

---

## 글로벌 레드팀 · 해킹 · 취약점

<a id="item-redteam-sec-1"></a>
### [PyPI 라이브러리 AdalFlow, 9개 버전에서 자격 증명 탈취 백도어 발견](https://thehackernews.com/2026/12/nine-backdoored-adalflow-releases-on.html) ⭐️ 9.0/10

공격자가 PyPI에 게시된 Python 라이브러리 AdalFlow의 9개 버전\(1.1.5~1.1.13\)을 탈취하여 자격 증명 탈취 악성코드를 유포했습니다. 해당 악성코드는 AI API 키, 클라우드 자격 증명 및 SSH 키를 표적으로 하며, 삭제 후에도 시스템에 잔류할 수 있는 지속성을 갖추고 있습니다.

rss · The Hacker News · 12월 28일 16:09

**「공격 벡터」** 공격자는 2시간이라는 짧은 시간 동안 악성 코드가 포함된 9개의 패키지 버전을 연달아 게시하는 방식으로 공급망 공격을 수행했습니다. 설치된 악성코드는 시스템 환경에서 민감한 자격 증명 정보를 수집하여 외부로 전송하는 메커니즘을 사용합니다.

**「배경」** 최근 AI 프레임워크 및 라이브러리를 대상으로 한 오픈소스 생태계 공급망 공격이 증가하고 있으며, 개발자 환경의 API 키 탈취를 노리는 공격이 빈번해지고 있습니다.

**「레드팀 시사점」** 오픈소스 의존성 관리 시 패키지 버전의 무결성을 검증하고, AI 개발 환경에서 사용되는 API 키에 대한 최소 권한 원칙 적용 및 정기적인 키 로테이션을 강화해야 합니다.

**태그**: `#supply-chain security`, `#pypi`, `#credential stealer`, `#ai security`, `#python`

---

<a id="item-redteam-sec-2"></a>
### [Debian Linux anacron 패키지에서 발견된 루트 권한 백도어](https://www.schneier.com/blog/archives/2026/12/backdoor-in-debian-linux.html) ⭐️ 9.0/10

Debian Linux의 anacron 패키지 버전 2.3-46부터 2.3-53까지에서 임의의 루트 권한 실행을 허용하는 백도어가 발견되었다. 이 백도어는 특정 SHA-256 해시와 일치하는 4KB 페이로드를 실행할 수 있으며, 탐지되기까지 1년 동안 방치되었다.

rss · Schneier on Security · 12월 28일 12:03

**「공격 벡터」** 공격자는 anacron 파일의 해시를 검증하는 정당한 버그 수정 커밋 내에 숨겨진 백도어 코드를 삽입하여 특정 해시와 일치하는 추가 스테이저 페이로드를 루트 권한으로 실행할 수 있게 했다.

**「배경」** 해당 백도어는 2026년에 보고된 Debian 버그 1120956을 해결하기 위해 제출된 공식 소스 코드 저장소의 커밋을 통해 유입되었다.

**「레드팀 시사점」** 오픈소스 패키지 및 배포판 관리 과정에서 신뢰할 수 있는 개발자의 기여라도 세부 소스 코드 변경 및 해시 검증 로직에 대한 엄격한 공급망 감사와 코드 리뷰가 필수적이다.

**태그**: `#supply-chain-security`, `#linux`, `#backdoor`, `#debian`, `#vulnerability-research`

---

<a id="item-redteam-sec-3"></a>
### [Starlink 사용자 단말기 하드웨어 및 소프트웨어 취약점 연구](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

Starlink 사용자 단말기에 대한 하드웨어 및 소프트웨어 공격 체인이 공개되었습니다. 연구원들은 복잡한 취약점 체인을 통해 단말기 제어권을 획득했으며, SpaceX는 보고 당일 TFTP 데몬 취약점을 패치하고 연구원들에게 포상금을 지급하는 등 신속하게 대응했습니다.

hackernews · ersinesen · 12월 28일 13:07 · [커뮤니티 반응](https://news.ycombinator.com/item?id=51086990)

**「공격 벡터」** 공격은 단말기의 하드웨어 인터페이스와 소프트웨어 스택의 취약점을 결합하여 수행되었습니다. 특히 TFTP 데몬의 결함을 악용하여 시스템 접근 권한을 확보하는 방식이 포함되었습니다.

**「배경」** 이번 연구는 IoT 및 라우터 보안 분야에서 드물게 신속한 벤더 대응 사례로 주목받고 있습니다. SpaceX는 이후 PAC, MDWE, seccomp 등을 도입하여 보안 스택을 강화했습니다.

**「레드팀 시사점」** 하드웨어 보안 연구 시 벤더의 패치 속도와 보안 아키텍처\(PAC, seccomp 등\) 적용 여부를 분석하는 것이 중요합니다. 이번 사례는 취약점 보고 후 벤더가 즉각적으로 대응할 수 있는 환경을 구축하는 것이 보안 강화의 핵심임을 보여줍니다.

**태그**: `#hardware hacking`, `#exploit chain`, `#vulnerability research`, `#iot security`

---

<a id="item-redteam-sec-4"></a>
### [공식 Ansible 레지스트리 침해 사고 분석](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible의 공식 패키지 레지스트리인 Ansible Galaxy가 중대한 보안 침해 사고를 겪었다. 이번 사건은 널리 사용되는 인프라 및 자동화 도구의 소프트웨어 공급망 보안에 심각한 위험을 초래한다.

hackernews · geerlingguy · 12월 28일 17:00 · [커뮤니티 반응](https://news.ycombinator.com/item?id=51090466)

**「배경」** 최근 Ansible 15.1.0 및 ansible-core 2.22.1 릴리스 과정에서 Ansible Galaxy와 관련된 공급망 보안 주의사항 및 비밀 마스킹 기능 등이 다루어진 바 있다.

**「레드팀 시사점」** 공식 패키지 레지스트리 및 소프트웨어 공급망 저장소에 대한 지속적인 모니터링과 함께, 자동화 배포 파이프라인 전반의 무결성 검증 체계를 강화해야 한다.

<details><summary>참고 링크</summary>
<ul>
<li><a href="https://codebumble.net/insights/ansible-15-1-0-core-2-22-1-upgrade-security-guide">Ansible 15.1.0 &amp; Core 2.22.1: Security &amp; Upgrade Guide | Codebumble</a></li>

</ul>
</details>

**태그**: `#supply-chain security`, `#ansible`, `#infrastructure compromise`, `#package manager security`

---

<a id="item-redteam-sec-5"></a>
### [Cacti, Nginx 환경에서 인증 없는 관리자 계정 생성 취약점 노출](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti 네트워크 모니터링 툴 1.2.0부터 1.2.31 버전에서 인증 없는 공격자가 관리자 계정을 생성할 수 있는 치명적인 사전 인증 취약점이 발견되었습니다. 이 취약점은 특정 Nginx 및 PHP-FPM 구성 환경에서 발생하는 웹 서버 설정 오류로 인해 발생합니다.

rss · The Hacker News · 12월 28일 05:46

**「공격 벡터」** Nginx가 요청된 파일의 존재 여부를 미리 확인하지 않고 요청을 PHP-FPM으로 직접 전달하는 설정 오류를 악용하여 우회 공격이 성립합니다. 이를 통해 공격자는 별도의 인증 절차 없이 영구적인 관리자 권한 계정을 생성할 수 있습니다.

**「배경」** Cacti 프로젝트 팀은 공식 GitHub 페이지를 통해 해당 보안 권고를 발행하고 영향을 받는 버전을 공개했습니다.

**「레드팀 시사점」** 웹 서버와 PHP 프로세스 간의 파일 존재 여부 검증 누락 설정을 식별하는 자동화 점검 패턴을 구축해야 합니다.

**태그**: `#vulnerability`, `#web-security`, `#authentication-bypass`, `#red-team`

---

<a id="item-redteam-sec-6"></a>
### [React2Shell 공격자가 LiteLLM 마스터 키를 탈취하고 백만 달러 예산의 가상 키를 생성함](https://thehackernews.com/2026/12/react2shell-attacker-steals-litellm.html) ⭐️ 7.0/10

위협 행위자들이 React2Shell 취약점을 악용해 AI 인프라를 표적 삼고 LiteLLM 마스터 키를 탈취한 뒤, 백만 달러 규모의 예산이 설정된 가상 API 키를 생성한 사실이 공개되었습니다. Broadcom의 보안 부문이 밝힌 바에 따르면, 이번 공격은 2026년 10월 10일부터 16일 사이에 단일 IP 주소를 통해 수행되었습니다. 이 사건은 LLM 인프라 및 AI 게이트웨이가 클라우드 자격 증명 탈취 및 재정적 피해를 유발하는 침해 사고의 주요 표적이 되고 있음을 보여줍니다.

rss · The Hacker News · 12월 28일 16:27

**「공격 벡터」** 공격자는 React2Shell 취약점을 최초 침해 경로로 악용하여 대상 시스템에 접근한 뒤, LiteLLM 마스터 키를 탈취하고 무단으로 가상 API 키를 발급하여 자원을 남용하는 연쇄 공격을 수행했습니다.

**「배경」** 이번 사건은 AI 및 LLM 게이트웨이 소프트웨어가 기업 환경에 빠르게 도입되면서 이를 노린 클라우드 및 자격 증명 중심의 위협 캠페인이 증가하는 추세를 반영합니다.

**「레드팀 시사점」** 보안 엔지니어와 레드팀은 AI 게이트웨이 및 LLM 관리 플랫폼\(LiteLLM 등\)에 대한 인증 메커니즘을 강화하고, 마스터 키 접근 권한 및 가상 키 생성 행위에 대한 엄격한 모니터링과 감사 로깅을 구현해야 합니다.

**태그**: `#AI Security`, `#LiteLLM`, `#Cloud Security`, `#Threat Intelligence`

---

<a id="item-redteam-sec-7"></a>
### [CryRaster: npm 패키지 SVG 로고에 64MB 윈도우 RAT 은닉](https://thehackernews.com/2026/12/cryraster-hides-64-mb-windows-installer.html) ⭐️ 7.0/10

보안 연구원들은 세 개의 해로운 npm 패키지를 통해 윈도우 원격 접근 트로이목마\(RAT\)인 CryBound RAT을 배포하는 'CryRaster' 공급망 공격 캠페인을 공개했습니다. SafeDep이 추적한 이 공격은 64MB 크기의 윈도우 인스톨러 페이로드 데이터를 npm 패키지의 SVG 로고 안에 숨기는 정교한 스테가노그래피 기법을 사용하며, 해당 패키지들은 현재 npm에서 삭제 조치되었습니다.

rss · The Hacker News · 12월 28일 16:04

**「공격 벡터」** CryRaster 캠페인은 공격 코드가 단일 패키지에서 실행되지 않도록 여러 npm 패키지에 기능을 분산시켰습니다. raster-svg 패키지가 SVG 로고 파일로부터 숨겨진 데이터를 읽어오면, raster-decode 패키지가 버퍼를 복호화하여 윈도우 프로그램 여부를 확인하는 방식으로 동작합니다.

**「배경」** 이 공격은 작성자들이 직접 명명한 'Cry'와 악성 페이로드를 전달하는 'raster-\*' 패키지명에서 착안하여 SafeDep에 의해 CryRaster로 명명되었습니다. 악성 패키지들은 탐지를 피하기 위해 설치 스크립트나 외부 네트워크 통신, 프로세스 실행 코드를 직접 포함하지 않는 특징을 보입니다.

**「레드팀 시사점」** 이번 사건은 전통적인 설치 스크립트나 난독화된 자바스크립트 코드 외에도 리소스 파일\(예: 이미지, SVG\) 내부에 대용량 페이로드를 은닉하는 공급망 공격 벡터에 대한 탐지 역량 강화가 필요함을 보여줍니다.

<details><summary>참고 링크</summary>
<ul>
<li><a href="https://safedep.io/blog/raster-svg-npm-svg-dropper">CryRaster : A Four-Stage npm Attack That Drops... | SafeDep</a></li>
<li><a href="https://thehackernews.com/2026/12/cryraster-hides-64-mb-windows-installer.html">CryRaster Hides 64 MB Windows Installer for CryBound RAT in npm ...</a></li>
<li><a href="https://iocwatch.com/t/CryRaster-npm-SVG-Dropper-Delivers-CryBound-RAT/">CryRaster npm packages hide CryBound RAT in SVG logo</a></li>
<li><a href="https://safedep.io/blog/raster-svg-npm-svg-dropper">CryRaster : A Four-Stage npm Attack That Drops... | SafeDep</a></li>
<li><a href="https://thehackernews.com/2026/12/cryraster-hides-64-mb-windows-installer.html">CryRaster Hides 64 MB Windows Installer for CryBound RAT in...</a></li>
<li><a href="https://iocwatch.com/t/CryRaster-npm-SVG-Dropper-Delivers-CryBound-RAT/">CryRaster npm packages hide CryBound RAT in SVG logo | IOCWatch</a></li>

</ul>
</details>

**태그**: `#Supply Chain Security`, `#Malware Analysis`, `#npm`, `#Steganography`, `#RAT`

---

## AI · 개발 · 오픈소스 트렌드

<a id="item-ai-dev-trend-1"></a>
### [리만 가설 Lean 형식화 데이터셋 Riemann-8K 공개](https://news.hada.io/topic?id=39878&amp;utm_source=geeknews&amp;utm_medium=rss&amp;utm_campaign=news) ⭐️ 8.0/10

연구팀이 리만 가설 형식화에 쓰인 1,700만 줄 이상의 Lean 코드에서 추출해 Lean 검증을 통과한 증명 8,058건을 담은 학습 데이터셋 Riemann-8K를 구축했다. 정답이 숨겨진 상태에서 교사 모델이 생성한 새 풀이와 검증된 코드로 공개 가중치 모델 3개를 지도 미세조정하는 방식을 사용했다. Lean 정리 증명 벤치마크 4종에서 미세조정된 모델들은 단 한 번의 시도로 학습 전 네 번의 시도보다 더 높은 성공률을 기록했다.

rss · GeekNews · 12월 28일 16:49

**「배경」** 기존 대형언어모델은 복잡한 수학적 정리를 형식 언어로 증명하는 능력이 제한적이었으나, 본 데이터셋은 대규모 Lean 형식화 코드를 활용하여 모델의 추론 및 검증 성능을 끌어올렸다.

**「영향」** 개발자와 AI 엔지니어는 Riemann-8K를 활용해 오픈웨이트 LLM을 미세조정함으로써, 고난도 정밀 검증이 필요한 소프트웨어 및 수학적 추론 작업에서 향상된 성능의 증명 에이전트를 구축할 수 있다.

**태그**: `#Lean`, `#Formal Verification`, `#LLM Fine-tuning`, `#Dataset`, `#AI Agents`

---

<a id="item-ai-dev-trend-2"></a>
### [OpenSSH 10.7 출시: 양자내성 하이브리드 서명 기본 적용](https://news.hada.io/topic?id=39875&amp;utm_source=geeknews&amp;utm_medium=rss&amp;utm_campaign=news) ⭐️ 8.0/10

OpenSSH 10.7은 공개키 서명 알고리즘 선택 시 양자내성 하이브리드 서명을 우선하도록 기본 설정을 변경했습니다. 또한, ssh-keygen의 기본 키 생성 알고리즘을 Ed25519에서 ECDSA NIST P-384로 전환하고, 원격 메모리 취약점 및 인증 관련 버그를 포함한 다수의 보안 문제를 해결했습니다. 이번 릴리스는 10.6 버전 이후 짧은 기간 동안 2025년 전체 커밋 수를 상회하는 대규모 업데이트를 포함하고 있습니다.

rss · GeekNews · 12월 28일 16:40

**「배경」** 이번 업데이트는 양자 컴퓨터의 위협에 대비하여 암호화 표준을 강화하려는 업계의 흐름을 반영하며, 이전 버전 대비 보안 패치와 코드 개선의 폭이 매우 큽니다.

**「영향」** 개발자와 시스템 관리자는 새로운 기본 알고리즘 변경 사항을 확인하고, 보안 취약점 대응을 위해 즉시 최신 버전으로 업데이트하여 시스템의 암호화 무결성을 확보해야 합니다.

**태그**: `#OpenSSH`, `#Security`, `#Cryptography`, `#Systems Engineering`

---

<a id="item-ai-dev-trend-3"></a>
### [FastAPI, FastMCP 기반 Model Context Protocol\(MCP\) 공식 지원 추가](https://fastapi.tiangolo.com/tutorial/mcp/) ⭐️ 7.0/10

FastAPI가 FastMCP를 기반으로 Model Context Protocol\(MCP\)에 대한 네이티브 지원을 추가하여, 개발자가 애플리케이션 로직을 AI 에이전트에 직접 노출할 수 있게 되었다. 이 기능은 표준 웹 프레임워크와 AI 에이전트 도구를 연결하며, 기존 FastMCP 패키지를 FastAPI 내부로 통합하는 아키텍처로 구성되어 있다.

hackernews · tiangolo · 12월 28일 12:43 · [커뮤니티 반응](https://news.ycombinator.com/item?id=51086720)

**「배경」** 기존에는 개발자가 AI 에이전트 연동을 위해 별도의 FastMCP 라이브러리를 직접 관리해야 했으나, 이번 업데이트로 FastAPI 프레임워크 차원에서 공식적으로 이를 지원하게 되었다.

**「영향」** 개발자는 별도의 외부 의존성 관리 없이 표준 FastAPI 구조 안에서 AI 에이전트용 툴을 쉽게 구축할 수 있으나, 기존 웹 라우트와 동일한 인증 의존성이 MCP 툴에는 자동 적용되지 않을 수 있어 보안 설정에 주의해야 한다.

**「커뮤니티 반응」** 커뮤니티에서는 FastAPI의 전역 인증 의존성이 MCP 툴에는 적용되지 않아 보안 취약점이 발생할 수 있다는 점과 프로토콜 자체의 보안 부재에 대한 우려가 제기되었다. 또한 이미 FastMCP를 사용 중이던 개발자들은 이번 통합이 단순히 의존성 관리 주체만 FastAPI로 넘긴 것이라고 평가했다.

**태그**: `#FastAPI`, `#MCP`, `#LLM Tooling`, `#Open Source`, `#Python`

---

<a id="item-ai-dev-trend-4"></a>
### [중국 전자여권 인증서 및 북한 서명 기관에서 RSA 암호화 취약점 발견](https://news.hada.io/topic?id=39880&amp;utm_source=geeknews&amp;utm_medium=rss&amp;utm_campaign=news) ⭐️ 7.0/10

중국 전자여권 발급용 인증서에서 RSA 개인키를 복원할 수 있는 두 가지 치약점이 발견되었습니다. 20개의 인증서는 키를 구성하는 두 소수가 지나치게 가까웠고, 38개는 다른 인증서와 소인수를 공유하는 결함이 있었습니다. 국제민간항공기구\(ICAO\)는 2026년 12월 18일 해당 취약한 인증서를 인증서 폐지 목록\(CRL\)에 추가했습니다.

rss · GeekNews · 12월 28일 17:39

**「배경」** 전자여권의 신뢰성과 무결성을 보장하는 공개키 인프라\(PKI\)에서 대규모 키 생성 결함이 발견된 사례입니다. 아울러 북한의 국가 서명 인증기관에서도 ROCA 취약점이 존재하는 4096비트 RSA 키가 함께 확인되었습니다.

**「시사점」** 보안 엔지니어와 개발자는 국가 인프라 및 PKI 시스템에서 무작위성\(Entropy\) 부족이나 키 생성 알고리즘 결함이 가져오는 위험성을 인지하고 암호화 자산을 상시 점검해야 합니다.

**태그**: `#cryptography`, `#security vulnerability`, `#rsa`, `#public key infrastructure`

---
{% endraw %}
