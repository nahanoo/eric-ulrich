---
layout: default
title: Home
---

{% assign profile = site.data.profile %}

<section class="hero card">
  <div class="hero-text">
    <p class="eyebrow">{{ profile.position }}</p>
    <h1>{{ profile.name }}</h1>
    <p class="lead">{{ profile.institution }} · {{ profile.location }}</p>
    <p>{{ profile.research_summary }}</p>
    <div class="button-row">
      <a class="button" href="{{ '/research/' | relative_url }}">View research</a>
      <a class="button button-secondary" href="{{ '/contact/' | relative_url }}">Contact</a>
    </div>
  </div>
</section>

<section class="grid-two">
  <div class="card">
    <h2>Research interests</h2>
    <ul>
      {% for interest in profile.interests %}
        <li>{{ interest }}</li>
      {% endfor %}
    </ul>
  </div>
  <div class="card">
    <h2>Profiles</h2>
    <ul class="link-list">
      <li><a href="mailto:{{ profile.email }}">{{ profile.email }}</a></li>
      <li><a href="{{ profile.orcid }}">ORCID</a></li>
      <li><a href="{{ profile.google_scholar }}">Google Scholar</a></li>
      <li><a href="{{ profile.github }}">GitHub</a></li>
      <li><a href="{{ profile.linkedin }}">LinkedIn</a></li>
    </ul>
  </div>
</section>

{% if site.show_news %}
<section class="card">
  <h2>News</h2>
  <ul class="news-list">
    {% for item in site.data.news %}
      <li><strong>{{ item.date }}</strong> — {{ item.text }}</li>
    {% endfor %}
  </ul>
</section>
{% endif %}
