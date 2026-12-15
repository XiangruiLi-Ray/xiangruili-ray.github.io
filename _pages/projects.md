---
layout: page
title: projects
permalink: /projects/
description: Research projects, most recent first.
nav: true
nav_order: 3
---

<div class="project-list">
{% assign groups = "graduate,undergraduate" | split: "," %}
{% for group in groups %}
<h2 class="category">{{ group }} research</h2>
{% for project in site.data.projects[group] %}
<div class="mb-4">
<div class="d-flex flex-wrap justify-content-between align-items-baseline">
<h5 class="mb-0 font-weight-bold">{{ project.title }}</h5>
<span class="text-muted small">{{ project.period }}</span>
</div>
<div class="text-muted small mb-2">{{ project.affiliation }}</div>
{% if project.image %}
<div class="d-flex align-items-start">
<div style="flex: 1 1 auto; min-width: 0;">
<ul class="mb-0">
{% for item in project.highlights %}<li>{{ item | markdownify | remove: '<p>' | remove: '</p>' | strip }}</li>
{% endfor %}</ul>
</div>
<div style="flex: 0 0 auto; margin-left: 1.25rem;">
<img src="{{ '/assets/img/projects/' | append: project.image | relative_url }}" alt="{{ project.title }}" class="rounded" style="display: block; width: auto; height: auto; max-height: 170px; max-width: 300px;" loading="lazy">
</div>
</div>
{% else %}
<ul>
{% for item in project.highlights %}<li>{{ item | markdownify | remove: '<p>' | remove: '</p>' | strip }}</li>
{% endfor %}</ul>
{% endif %}
</div>
{% endfor %}
{% endfor %}
</div>
