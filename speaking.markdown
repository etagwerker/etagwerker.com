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
.talks-list { padding: var(--space-xl) 0; }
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
.talk-item {
  margin-bottom: var(--space-lg);
  padding-bottom: var(--space-md);
  border-bottom: 1px solid var(--hairline, rgba(244,239,230,0.14));
}
.talk-item:last-child { border-bottom: none; }
.talk-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: var(--space-sm);
  flex-wrap: wrap;
}
.talk-header h3 { margin: 0; color: var(--ivory, #f4efe6); }
.talk-type {
  background: transparent;
  padding: 0.35rem 0;
  border-radius: 0;
  font-size: 0.8rem;
  font-weight: 700;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--ivory-dim, #9e9688);
  white-space: nowrap;
}
.talk-meta { color: var(--brass, #c6a15b); margin: var(--space-xs) 0; }
.talk-description { color: var(--ivory-muted, #c9c2b4); }
.talk-video-embed {
  position: relative;
  padding-bottom: 56.25%;
  margin: var(--space-md) 0;
  background: #000;
  overflow: hidden;
}
.talk-video-embed lite-youtube {
  position: absolute; top: 0; left: 0; width: 100%; height: 100%;
}
.talk-links { display: flex; gap: var(--space-sm); flex-wrap: wrap; }
.btn-sm { padding: 0.7rem 1.2rem; font-size: 0.95rem; min-height: 44px; }
.speaking-cta {
  background: var(--ink-elevated, #141210);
  padding: var(--space-xl) 0;
  text-align: left;
  border-top: 1px solid var(--hairline, rgba(244,239,230,0.14));
}
.speaking-cta h2 { margin-bottom: var(--space-sm); }
.speaking-cta p {
  max-width: 36rem;
  margin: 0 0 var(--space-md);
  color: var(--ivory-muted, #c9c2b4);
}
.cta-buttons { display: flex; gap: var(--space-sm); flex-wrap: wrap; }
</style>
