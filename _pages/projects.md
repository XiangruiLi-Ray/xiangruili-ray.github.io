---
layout: page
title: projects
permalink: /projects/
description: Research projects, most recent first.
nav: true
nav_order: 3
display_categories: [graduate, undergraduate]
---

<div class="project-list">
{% for category in page.display_categories %}
  {% if category == "graduate" %}
    <h2 class="category">graduate research</h2>
  {% else %}
    <h2 class="category">undergraduate research</h2>
  {% endif %}
  {% assign sorted_projects = site.projects | where: "category", category | sort: "importance" %}
  {% for project in sorted_projects %}
    <div class="mb-4">
      <div class="d-flex flex-wrap justify-content-between align-items-baseline">
        <h5 class="mb-0 font-weight-bold">{{ project.title }}</h5>
        <span class="text-muted small">{{ project.period }}</span>
      </div>
      <div class="text-muted small mb-1">{{ project.affiliation }}</div>
      {{ project.content | markdownify }}
    </div>
  {% endfor %}
{% endfor %}
</div>
