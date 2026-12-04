---
layout: speaker-page
title: Blog
permalink: /blog/
description: "Articles about software development, AI, Ruby on Rails upgrades, technical debt, and building sustainable software businesses by Ernesto Tagwerker."
---

<section class="page-header">
  <div class="container">
    <h1>Blog</h1>
    <p class="lead">Thoughts on software development, AI, Ruby on Rails, technical debt, and building sustainable software businesses.</p>
  </div>
</section>

<section class="blog-list">
  <div class="container">
    {% for post in site.posts %}
    <article class="blog-post-item">
      <h2><a href="{{ post.url }}">{{ post.title }}</a></h2>
      <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%B %d, %Y" }}</time>
      <p>{{ post.excerpt | strip_html | truncate: 200 }}</p>
      <a href="{{ post.url }}" class="read-more">Read more →</a>
    </article>
    {% endfor %}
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
.blog-list {
  padding: var(--space-xl, 6rem) 0;
}
.blog-post-item {
  margin-bottom: var(--space-lg, 4rem);
  padding-bottom: var(--space-md, 2rem);
  border-bottom: 1px solid var(--color-border, #e0e0e0);
}
.blog-post-item:last-child {
  border-bottom: none;
}
.blog-post-item h2 {
  margin: 0 0 var(--space-xs, 0.5rem);
  font-size: 1.75rem;
}
.blog-post-item h2 a {
  color: var(--color-secondary, #2c3e50);
}
.blog-post-item h2 a:hover {
  color: var(--color-primary, #9b2335);
}
.blog-post-item time {
  color: var(--color-text-muted, #888);
  font-size: 0.9rem;
}
.blog-post-item p {
  color: var(--color-text-light, #666);
  margin: var(--space-sm, 1rem) 0;
}
.read-more {
  font-weight: 700;
  font-size: 1rem;
  display: inline-flex;
  align-items: center;
  min-height: 44px;
  padding: 0.5rem 0;
}
</style>
