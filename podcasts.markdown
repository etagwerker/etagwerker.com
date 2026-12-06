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
.podcasts-list { padding: var(--space-xl) 0; }
.year-section { margin-bottom: var(--space-lg); }
.year-heading {
  font-family: var(--font-body);
  font-size: 0.8rem;
  font-weight: 700;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: var(--brass, #c6a15b);
  border-bottom: 1px solid var(--hairline, rgba(244,239,230,0.14));
  padding-bottom: var(--space-sm);
  margin-bottom: var(--space-md);
}
.podcast-item {
  background: transparent;
  padding: var(--space-md) 0;
  border-radius: 0;
  margin-bottom: 0;
  border-bottom: 1px solid var(--hairline, rgba(244,239,230,0.14));
}
.podcast-item h3 { margin: 0 0 var(--space-xs); }
.podcast-item h3 a { color: var(--ivory, #f4efe6); text-decoration: none; }
.podcast-item h3 a:hover { color: var(--brass, #c6a15b); }
.podcast-meta {
  color: var(--brass, #c6a15b);
  font-size: 0.9rem;
  margin-bottom: var(--space-sm);
}
.podcast-description {
  color: var(--ivory-muted, #c9c2b4);
  margin-bottom: var(--space-sm);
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
  background: var(--ink-elevated, #141210);
  padding: var(--space-xl) 0;
  border-top: 1px solid var(--hairline, rgba(244,239,230,0.14));
}
.podcast-cta h2 { margin-bottom: var(--space-sm); }
.podcast-cta p {
  max-width: 36rem;
  margin: 0 0 var(--space-md);
  color: var(--ivory-muted, #c9c2b4);
}
</style>
