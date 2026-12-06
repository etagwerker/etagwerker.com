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
.blog-list { padding: var(--space-xl) 0; }
.blog-post-item {
  margin-bottom: var(--space-lg);
  padding-bottom: var(--space-md);
  border-bottom: 1px solid var(--hairline, rgba(244,239,230,0.14));
}
.blog-post-item:last-child { border-bottom: none; }
.blog-post-item h2 {
  margin: 0 0 var(--space-xs);
  font-size: clamp(1.5rem, 3vw, 2rem);
}
.blog-post-item h2 a { color: var(--ivory, #f4efe6); text-decoration: none; }
.blog-post-item h2 a:hover { color: var(--brass, #c6a15b); }
.blog-post-item time { color: var(--ivory-dim, #9e9688); font-size: 0.9rem; }
.blog-post-item p { color: var(--ivory-muted, #c9c2b4); margin: var(--space-sm) 0; }
.read-more {
  font-weight: 700;
  font-size: 1rem;
  display: inline-flex;
  align-items: center;
  min-height: 44px;
  padding: 0.5rem 0;
}
</style>
