---
layout: default
body_class: home-page
seo_title: 경희대 정윤태 교수 연구실 | AION Lab
description: 경희대학교 전자공학부 정윤태 교수(Yoontae Jake Jung)가 이끄는 AION Lab. 신경 인터페이스, 지능형 센싱, 온칩 AI를 위한 아날로그·혼합신호 집적회로를 연구합니다.
---

<section class="home-hero">
  <div class="shell">
    <div class="hero-copy">
      <p class="eyebrow">AION LAB<br>Analog Intelligence On-Chip Neural Circuit Lab</p>
      <h1>Circuits for <em>what matters.</em></h1>
      <p class="hero-lead">Analog and mixed-signal circuits for neural interfaces, intelligent sensing, and on-chip computing.</p>
      <p class="hero-affiliation" lang="ko">경희대학교 전자공학부 <a href="{{ '/people/professor/' | relative_url }}">정윤태 교수</a> 연구실</p>
    </div>
    <figure class="hero-art">
      <img src="{{ '/assets/images/hero-chip.webp' | relative_url }}" alt="Concept illustration of a silicon chip with circuit traces flowing into neural signal patterns" width="1672" height="941" fetchpriority="high">
      <figcaption>Analog intelligence, from signal to system · Concept illustration</figcaption>
    </figure>
  </div>
</section>

<section class="home-section notice-section" aria-labelledby="notice-title">
  <div class="shell">
    <div class="section-heading">
      <div>
        <p class="eyebrow">OPPORTUNITIES</p>
        <h2 id="notice-title">Notice<span class="heading-dot">.</span></h2>
      </div>
      <p class="section-aside">Student opportunities and announcements.</p>
    </div>
    <div class="notice-grid">
      <article class="notice-card">
        <span class="status-pill">OPEN POSITIONS</span>
        <h3>Fall 2027 Graduate Admissions <span class="notice-local" lang="ko">2027년 가을학기 대학원 신입생 모집</span></h3>
        <p>Applications for Spring 2027 are closed. We are now accepting applications for Fall 2027 MS and PhD programs.</p>
        <p lang="ko">2027년 봄학기 대학원생 모집은 마감되었습니다. 현재 2027년 가을학기 석사·박사과정 지원을 받고 있습니다.</p>
        <a class="text-link" href="{{ '/people/#graduate-students' | relative_url }}">View students <span aria-hidden="true">↗</span></a>
      </article>
      <article class="notice-card">
        <span class="status-pill">RESEARCH OPPORTUNITIES</span>
        <h3>Undergraduate students</h3>
        <p>Explore circuit design and intelligent sensing through hands-on research with the AION Lab team.</p>
        <a class="text-link" href="{{ '/people/#under-graduate-students' | relative_url }}">View students <span aria-hidden="true">↗</span></a>
      </article>
    </div>
  </div>
</section>

<section class="home-section news-section" aria-labelledby="news-title">
  <div class="shell">
    <div class="section-heading">
      <div>
        <p class="eyebrow">LATEST FROM AION</p>
        <h2 id="news-title">News<span class="heading-dot">.</span></h2>
      </div>
      <p class="section-aside">Updates from the lab.</p>
    </div>
    <div class="news-list">
      {% assign news = site.data.news | sort: 'date' | reverse %}
      {% for item in news limit: 5 %}
      <a class="news-item" href="{{ item.url | relative_url | escape }}">
        <time class="news-date" datetime="{{ item.date }}">{{ item.date | slice: 0, 7 | append: '-01' | date: '%Y %B' }}</time>
        <span class="news-copy"><small>{{ item.category | escape }}</small><strong>{{ item.title | escape }}</strong></span>
        <span class="news-arrow" aria-hidden="true">↗</span>
      </a>
      {% endfor %}
    </div>
  </div>
</section>

<section class="home-section contact-section" aria-labelledby="contact-title">
  <div class="shell contact-panel">
    <div>
      <p class="eyebrow eyebrow-light">GET IN TOUCH</p>
      <h2 id="contact-title">Contact the lab<span class="heading-dot">.</span></h2>
      <p>For research inquiries, collaborations, and student opportunities, please reach out.</p>
    </div>
    <div class="contact-panel-details">
      <div><span>EMAIL</span><a href="mailto:yoontaejake.jung@khu.ac.kr">yoontaejake.jung@khu.ac.kr</a></div>
      <div><span>LOCATION</span><p>Woojungwon B6096 · Kyung Hee University</p></div>
      <a class="text-link text-link-light" href="{{ '/contact' | relative_url }}">Contact information <span aria-hidden="true">↗</span></a>
    </div>
  </div>
</section>
