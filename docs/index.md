---
title: Home
---
{% assign c = site.data.course %}
{% assign total = 0 %}{% for m in c.modules %}{% assign total = total | plus: m.lectures %}{% endfor %}
<section class="hero">
  <p class="eyebrow">{{ c.code }} · {{ c.category }} · {{ c.institute }} · {{ c.semester }}</p>
  <h1>{{ c.title }}</h1>
  <p class="lead">{{ c.summary }}</p>
  <ul class="instructors">
    {% for i in c.instructors %}<li><a href="{{ i.linkedin }}" target="_blank" rel="noopener" aria-label="{{ i.name }} on LinkedIn"><span class="name">{{ i.name }}</span><span class="aff">{{ i.affiliation }}</span><span class="li"><svg viewBox="0 0 24 24" width="14" height="14" aria-hidden="true"><path fill="currentColor" d="M20.45 20.45h-3.56v-5.57c0-1.33-.02-3.04-1.85-3.04-1.85 0-2.14 1.45-2.14 2.94v5.67H9.35V9h3.41v1.56h.05c.48-.9 1.64-1.85 3.37-1.85 3.6 0 4.27 2.37 4.27 5.46v6.28zM5.34 7.43a2.06 2.06 0 1 1 0-4.13 2.06 2.06 0 0 1 0 4.13zM7.12 20.45H3.56V9h3.56v11.45zM22.22 0H1.77C.79 0 0 .77 0 1.73v20.54C0 23.23.79 24 1.77 24h20.45c.98 0 1.78-.77 1.78-1.73V1.73C24 .77 23.2 0 22.22 0z"/></svg>LinkedIn</span></a></li>{% endfor %}
  </ul>
</section>

<section class="video-block">
  <video controls playsinline preload="metadata" src="{{ '/videos/intro.mp4' | relative_url }}"></video>
</section>

<section class="facts">
  <div><span class="v">{{ c.credits }}</span><span class="k">Credits (L-T-P-C)</span></div>
  <div><span class="v">~{{ total }}</span><span class="k">Lectures</span></div>
  <div><span class="v">{{ c.modules | size }}</span><span class="k">Modules</span></div>
  <div><span class="v">{{ c.projects | size }}</span><span class="k">Projects</span></div>
</section>

<section class="cards">
  <a class="card" href="{{ '/syllabus/' | relative_url }}"><h2>Syllabus</h2><p>Modules and topics, projects, evaluation, prerequisites and textbooks.</p></a>
  <a class="card" href="{{ '/lectures/' | relative_url }}"><h2>Lectures</h2><p>Dates, notes and slides for each lecture, added as the course runs.</p></a>
  <a class="card" href="{{ '/surveys/' | relative_url }}"><h2>Surveys</h2><p>Short surveys during the semester. Check here when one is announced.</p></a>
</section>
