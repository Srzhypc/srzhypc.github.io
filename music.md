---
layout: page
title: Music_Production
permalink: /music/
---

<ul>
{% for post in site.categories.music %}
  <li>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    <small style="color:#999">{{ post.date | date: "%Y-%m-%d" }}</small>
  </li>
{% endfor %}
</ul>
