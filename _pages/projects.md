---
layout: page
title: Projects
permalink: /projects/
description: Selected projects.
nav: true
nav_order: 2
---

<style>
  /* Card colors, separate from the site theme so only this page changes.
     The theme's own card color matches the page background in light mode. */
  .project-grid {
    --project-card-bg: #edf2f7;
    --project-card-border: #b9c8d6;
    --project-card-title: #0f2a43;
    --project-card-text: #46525e;
    --project-tag-bg: #c9dcef;
    --project-tag-text: #143a5c;
    --project-lang-bg: #b9e2d9;
    --project-lang-text: #0c4a40;
  }

  html[data-theme="dark"] .project-grid {
    --project-card-bg: #272e36;
    --project-card-border: #46525e;
    --project-card-title: #ffffff;
    --project-card-text: #aeb8c2;
    --project-tag-bg: #1f4b73;
    --project-tag-text: #d6e9fb;
    --project-lang-bg: #14594e;
    --project-lang-text: #cdf3ea;
  }

  /* Project cards: fixed-size grid, centered and slightly wider than the text column.
     The width is capped, so large monitors get the same size cards as laptops. */
  .project-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 300px), 344px));
    justify-content: center;
    gap: 24px;
    width: min(1080px, calc(100vw - 4rem));
    position: relative;
    left: 50%;
    transform: translateX(-50%);
    margin-top: 1.5rem;
  }

  .project-card {
    display: flex;
    flex-direction: column;
    min-height: 340px;
    padding: 1.75rem;
    border: 1px solid var(--project-card-border);
    border-radius: 12px;
    background-color: var(--project-card-bg);
    color: var(--global-text-color);
    transition:
      transform 0.15s ease,
      box-shadow 0.15s ease,
      border-color 0.15s ease;
  }

  .project-card:hover {
    transform: translateY(-3px);
    border-color: var(--global-theme-color);
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.12);
    color: var(--global-text-color);
    text-decoration: none;
  }

  .project-card h2 {
    margin: 0 0 0.75rem;
    color: var(--project-card-title);
    font-size: 1.45rem;
    font-weight: 700;
    line-height: 1.25;
    letter-spacing: -0.01em;
  }

  .project-card p {
    margin: 0;
    color: var(--project-card-text);
    font-weight: 400;
    line-height: 1.55;
  }

  .project-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: auto;
    padding-top: 1.5rem;
  }

  .project-tag {
    padding: 0.2rem 0.7rem;
    border-radius: 999px;
    background-color: var(--project-tag-bg);
    color: var(--project-tag-text);
    font-size: 0.8rem;
    font-weight: 500;
    line-height: 1.5;
    white-space: nowrap;
  }

  /* Programming languages are teal; every other tag is blue */
  .project-tag-language {
    background-color: var(--project-lang-bg);
    color: var(--project-lang-text);
  }

  @media (max-width: 640px) {
    .project-card {
      min-height: 0;
    }
  }
</style>

{% comment %} Tags in this list get the language color. Add new languages here. {% endcomment %}
{% assign languages = "Python,Java,JavaScript,TypeScript,C++,C,SQL,R,HTML/CSS" | split: "," %}
{% assign sorted_projects = site.projects | sort: "importance" %}

<div class="project-grid">
  {% for project in sorted_projects %}
  <a class="project-card" href="{{ project.url | relative_url }}">
    <h2>{{ project.title }}</h2>
    <p>{{ project.summary | default: project.description }}</p>
    {% if project.tech.size > 0 %}
    <div class="project-tags">
      {% for tool in project.tech %}<span class="project-tag{% if languages contains tool %} project-tag-language{% endif %}">{{ tool }}</span>{% endfor %}
    </div>
    {% endif %}
  </a>
  {% endfor %}
</div>
