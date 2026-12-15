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
<div class="row">
<div class="col-md-3 mb-2">
<img src="{{ '/assets/img/projects/' | append: project.image | relative_url }}" alt="{{ project.title }}" class="img-fluid rounded" loading="lazy">
</div>
<div class="col-md-9">
<ul>
{% for item in project.highlights %}<li>{{ item | markdownify | remove: '<p>' | remove: '</p>' | strip }}</li>
{% endfor %}</ul>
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
