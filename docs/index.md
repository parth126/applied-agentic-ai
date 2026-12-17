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
    {% for i in c.instructors %}<li><span class="name">{{ i.name }}</span><span class="aff">{{ i.affiliation }}</span></li>{% endfor %}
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
