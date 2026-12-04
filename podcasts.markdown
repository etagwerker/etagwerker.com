---
layout: speaker-page
title: Podcast Appearances
permalink: /podcasts/
description: "Podcast and interview appearances by Ernesto Tagwerker on software engineering, entrepreneurship, AI, and open source."
---

<section class="page-header">
  <div class="container">
    <h1>Podcast Appearances</h1>
    <p class="lead">I've been a guest on podcasts covering software engineering, entrepreneurship, AI, and open source. Here's a collection of my appearances.</p>
  </div>
</section>

<section class="podcasts-list">
  <div class="container">
    {% assign podcasts_by_year = site.data.podcasts | group_by: "year" | sort: "name" | reverse %}
    {% for year_group in podcasts_by_year %}
    <div class="year-section">
      <h2 class="year-heading">{{ year_group.name }}</h2>
      <div class="year-podcasts">
        {% for podcast in year_group.items %}
        <article class="podcast-item">
          <h3><a href="{{ podcast.url }}" target="_blank" rel="noopener">{{ podcast.title }}</a></h3>
          <p class="podcast-meta">
            <strong>{{ podcast.show }}</strong>
            {% if podcast.episode %} • Episode {{ podcast.episode }}{% endif %}
            {% if podcast.date %} • {{ podcast.date | date: "%B %Y" }}{% endif %}
          </p>
          <p class="podcast-description">{{ podcast.description }}</p>
          <a href="{{ podcast.url }}" target="_blank" rel="noopener" class="podcast-link">Listen to Episode →</a>
        </article>
        {% endfor %}
      </div>
    </div>
    {% endfor %}
  </div>
</section>

<section class="podcast-cta">
  <div class="container">
    <h2>Invite Me on Your Podcast</h2>
    <p>I enjoy discussing technical debt, code quality, Rails upgrades, AI-assisted development, open source, and entrepreneurship.</p>
    <a href="/#contact" class="btn btn-primary">Get in Touch</a>
  </div>
</section>

<style>
.page-header {
  background: var(--color-bg-dark, #1a1a2e);
  color: #fff;
  padding: calc(80px + var(--space-lg, 4rem)) 0 var(--space-lg, 4rem);
  text-align: center;
}
.page-header h1 {
  color: #fff;
  margin-bottom: var(--space-sm, 1rem);
}
.page-header .lead {
  max-width: 600px;
  margin: 0 auto;
  color: rgba(255,255,255,0.8);
}
.podcasts-list {
  padding: var(--space-xl, 6rem) 0;
}
.year-section {
  margin-bottom: var(--space-lg, 4rem);
}
.year-heading {
  font-size: 1.5rem;
  color: var(--color-primary, #9b2335);
  border-bottom: 2px solid var(--color-border, #e0e0e0);
  padding-bottom: var(--space-sm, 1rem);
  margin-bottom: var(--space-md, 2rem);
}
.podcast-item {
  background: var(--color-bg-alt, #f8f9fa);
  padding: var(--space-md, 2rem);
  border-radius: var(--border-radius, 8px);
  margin-bottom: var(--space-md, 2rem);
}
.podcast-item h3 {
  margin: 0 0 var(--space-xs, 0.5rem);
}
.podcast-item h3 a {
  color: var(--color-secondary, #2c3e50);
}
.podcast-item h3 a:hover {
  color: var(--color-primary, #9b2335);
}
.podcast-meta {
  color: var(--color-primary, #9b2335);
  font-size: 0.9rem;
  margin-bottom: var(--space-sm, 1rem);
}
.podcast-description {
  color: var(--color-text-light, #666);
  margin-bottom: var(--space-sm, 1rem);
}
.podcast-link {
  font-weight: 700;
  font-size: 1rem;
  display: inline-flex;
  align-items: center;
  min-height: 44px;
  padding: 0.5rem 0;
}
.podcast-cta {
  background: var(--color-bg-alt, #f8f9fa);
  padding: var(--space-xl, 6rem) 0;
  text-align: center;
}
.podcast-cta h2 {
  margin-bottom: var(--space-sm, 1rem);
}
.podcast-cta p {
  max-width: 600px;
  margin: 0 auto var(--space-md, 2rem);
  color: var(--color-text-light, #666);
}
</style>
