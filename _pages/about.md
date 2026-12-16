---
layout: portfolio
title: About
permalink: /
---

<section class="hero">
  <div class="hero-copy">
    <h1>Arzan Katki<span class="title-detail">Engineering Portfolio</span></h1>
    <div class="hero-contact">
      <span>Mechanical Engineering Freshman</span>
      <a href="mailto:arzankatki@gmail.com">arzankatki@gmail.com ↗</a>
    </div>
    <p class="hero-description">I'm a mechanical engineering student at Georgia Tech interested in automotive engineering, engine systems, and mechanical design.</p>
    <div class="actions">
      <a class="button primary" href="{{ '/projects/' | relative_url }}">Explore projects <span aria-hidden="true">↗</span></a>
      <a class="button secondary" href="{{ '/cv/' | relative_url }}">View CV</a>
    </div>
  </div>
  <div class="hero-profile">
    <img class="about-photo" src="{{ '/assets/img/arzan-louvre.png' | relative_url }}" alt="Arzan Katki in front of the Louvre pyramid in Paris" width="1280" height="1920">
 </div>
</section>
  <aside class="focus-panel about-focus" aria-label="Engineering interests and tools">
    <div class="panel-top"><span class="status-dot" aria-hidden="true"></span> Engineering focus</div>
    <div class="focus-item"><span>Design</span><strong>Mechanical systems</strong></div>
    <div class="focus-item"><span>Build</span><strong>CAD & fabrication</strong></div>
    <div class="focus-item"><span>Explore</span><strong>Automotive engineering</strong></div>
    <div class="tool-list"><span>SOLIDWORKS</span><span>Onshape</span><span>Python</span></div>
  </aside>

<section class="section-block" aria-labelledby="work-heading">
  <div class="section-heading"><h2 id="work-heading">Selected projects</h2><a href="{{ '/projects/' | relative_url }}">All projects ↗</a></div>
  {% for project in site.projects %}
    <article class="project-card">
      <div><h3>{{ project.title | escape }}</h3><p>{{ project.description | escape }}</p></div>
      <a class="button secondary" href="{{ project.url | relative_url }}">View Project <span aria-hidden="true">↗</span></a>
    </article>
  {% endfor %}
</section>
<section class="section-block experience-section" aria-labelledby="background-heading">
  <h2 id="background-heading">Engineering experience</h2>
  <div class="experience-grid">
    <article><h3>Electric vehicle fabrication</h3><p>I led a 30-member TSA team in designing and building two electric rally cars, designing frame components and teaching welding and workshop safety.</p></article>
    <article><h3>Hands-on automotive work</h3><p>As an automotive technician trainee, I performed maintenance on more than 60 vehicles and assisted with engine and transmission replacements.</p></article>
  </div>
</section>
<div class="contact-row"><a href="mailto:arzankatki@gmail.com">Email me ↗</a><a href="https://www.linkedin.com/in/arzan-katki/">LinkedIn ↗</a><a href="{{ '/assets/pdf/arzan-katki-cv.pdf' | relative_url }}">Download CV ↓</a></div>
