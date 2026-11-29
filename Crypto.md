---
layout: page
title: Crypto 
permalink: /crypto/
---

<ul>
{% for post in site.categories.crypto %}
  <li>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    <small style="color:#999">{{ post.date | date: "%Y-%m-%d" }}</small>
  </li>
{% endfor %}
</ul>
