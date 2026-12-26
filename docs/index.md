---
layout: default
title: Horizon 보안 · AI · 개발 브리핑
---

# Horizon 일간 브리핑

국내 보안 사건사고 · 글로벌 레드팀/취약점 · AI/개발 트렌드 자동 수집 및 분석 아카이브입니다.  
매일 **오전(07:15 KST)** / **오후(18:15 KST)** 자동 발행됩니다.

## 최신 브리핑

<ul>
  {% assign ko_posts = site.posts | where: "lang", "ko" %}
  {% for post in ko_posts limit:50 %}
    <li>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    </li>
  {% else %}
    <li><em>아직 발행된 한국어 브리핑이 없습니다.</em></li>
  {% endfor %}
</ul>
