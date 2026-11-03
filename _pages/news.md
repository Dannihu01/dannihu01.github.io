---
title: News
layout: default
permalink: /news/
published: true
---

<div class="news-archive">
  <h1 class="page-title">News</h1>

  {% include news-list.html excerpt_words=60 %}

  <p class="see-all">
    <a href="{{ '/' | relative_url }}">← Back to home</a>
  </p>
</div>
