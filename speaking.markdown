---
layout: speaker-page
title: Speaking
permalink: /speaking/
description: "Conference talks, keynotes, and workshops by Ernesto Tagwerker on technical debt, Rails upgrades, code quality, and AI-assisted development."
---

<section class="page-header">
  <div class="container">
    <h1>Conference Talks &amp; Workshops</h1>
    <p class="lead">I've spoken at conferences in Argentina, Uruguay, Chile, Australia, and the United States—in both Spanish and English—about technical debt, code quality, Rails upgrades, and open source.</p>
  </div>
</section>

<section class="talks-list">
  <div class="container">
    {% assign talks_by_year = site.data.talks | group_by: "year" | sort: "name" | reverse %}
    {% for year_group in talks_by_year %}
    <div class="year-section">
      <h2 class="year-heading">{{ year_group.name }}</h2>
      <div class="year-talks">
        {% for talk in year_group.items %}
        <article class="talk-item">
          <div class="talk-header">
            <h3>{{ talk.title }}</h3>
            <span class="talk-type">{{ talk.type | capitalize }}</span>
          </div>
          <p class="talk-meta">
            <strong>{{ talk.event }}</strong>
            {% if talk.location %} • {{ talk.location }}{% endif %}
            {% if talk.date %} • {{ talk.date | date: "%B %Y" }}{% endif %}
          </p>
          <p class="talk-description">{{ talk.description }}</p>
          
          {% if talk.video_id %}
          <div class="talk-video-embed">
            <lite-youtube videoid="{{ talk.video_id }}" playlabel="Play: {{ talk.title }}">
              <a href="https://www.youtube.com/watch?v={{ talk.video_id }}" class="lty-playbtn" title="Play Video">
                <span class="lyt-visually-hidden">Play Video: {{ talk.title }}</span>
              </a>
            </lite-youtube>
          </div>
          {% endif %}
          
          <div class="talk-links">
            {% if talk.video_url %}
            <a href="{{ talk.video_url }}" target="_blank" rel="noopener" class="btn btn-sm">Watch Video</a>
            {% endif %}
            {% if talk.slides_url %}
            <a href="{{ talk.slides_url }}" target="_blank" rel="noopener" class="btn btn-sm btn-outline">View Slides</a>
            {% endif %}
          </div>
        </article>
        {% endfor %}
      </div>
    </div>
    {% endfor %}
  </div>
</section>

<section class="speaking-cta">
  <div class="container">
    <h2>Interested in Having Me Speak?</h2>
    <p>I'm available for conference keynotes, technical workshops, podcast appearances, and corporate training sessions.</p>
    <div class="cta-buttons">
      <a href="/#contact" class="btn btn-primary">Get in Touch</a>
      <a href="/media-kit/" class="btn btn-secondary">Speaker Kit</a>
    </div>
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
  max-width: 700px;
  margin: 0 auto;
  color: rgba(255,255,255,0.8);
}
.talks-list {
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
.talk-item {
  margin-bottom: var(--space-lg, 4rem);
  padding-bottom: var(--space-md, 2rem);
  border-bottom: 1px solid var(--color-border, #e0e0e0);
}
.talk-item:last-child {
  border-bottom: none;
}
.talk-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: var(--space-sm, 1rem);
  flex-wrap: wrap;
}
.talk-header h3 {
  margin: 0;
}
.talk-type {
  background: var(--color-bg-alt, #f8f9fa);
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.875rem;
  font-weight: 700;
  text-transform: uppercase;
  color: var(--color-text-muted, #888);
  white-space: nowrap;
}
.talk-meta {
  color: var(--color-primary, #9b2335);
  margin: var(--space-xs, 0.5rem) 0;
}
.talk-description {
  color: var(--color-text-light, #666);
}
.talk-video-embed {
  position: relative;
  padding-bottom: 56.25%;
  margin: var(--space-md, 2rem) 0;
  background: #000;
  border-radius: var(--border-radius, 8px);
  overflow: hidden;
}
.talk-video-embed lite-youtube {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
}
.talk-links {
  display: flex;
  gap: var(--space-sm, 1rem);
  flex-wrap: wrap;
}
.btn-sm {
  padding: 0.75rem 1.25rem;
  font-size: 0.9rem;
  min-height: 44px;
}
.speaking-cta {
  background: var(--color-bg-alt, #f8f9fa);
  padding: var(--space-xl, 6rem) 0;
  text-align: center;
}
.speaking-cta h2 {
  margin-bottom: var(--space-sm, 1rem);
}
.speaking-cta p {
  max-width: 600px;
  margin: 0 auto var(--space-md, 2rem);
  color: var(--color-text-light, #666);
}
.cta-buttons {
  display: flex;
  justify-content: center;
  gap: var(--space-sm, 1rem);
  flex-wrap: wrap;
}
</style>
