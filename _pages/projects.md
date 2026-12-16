---
layout: portfolio
title: Projects
permalink: /projects/
nav: true
nav_order: 1
---
{% for project in site.projects %}
<section class="project-card">
  <div><h2>{{ project.title | escape }}</h2><p>{{ project.description | escape }}</p></div>
  <a class="button primary" href="{{ project.url | relative_url }}" aria-label="View {{ project.title | escape }}">View Project <span aria-hidden="true">↗</span></a>
</section>
{% endfor %}
