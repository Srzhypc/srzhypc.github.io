---
layout: page
title: Music
permalink: /music/
---

## 作品

<ul>
{% for post in site.categories.music %}
  <li>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    <small style="color:#999">{{ post.date | date: "%Y-%m-%d" }}</small>
  </li>
{% endfor %}
</ul>

## 试听

<a href="https://neginerock.bandcamp.com/album/lost-oceanography" target="_blank"
   style="display:flex;gap:14px;align-items:center;padding:14px;border:1px solid #e5e5e5;
          border-radius:12px;text-decoration:none;max-width:420px;margin:24px auto">
  <img src="https://f4.bcbits.com/img/a2192670964_10.jpg" width="84" height="84"
       style="border-radius:8px;object-fit:cover">
  <div>
    <div style="font-weight:600;font-size:16px;color:#111">Lost Oceanography</div>
    <div style="color:#666;font-size:13px">Srzhypc · 2026 · EP</div>
    <div style="color:#999;font-size:12px;margin-top:4px">关于海面以下的那部分声音。</div>
  </div>
</a>
  </p>
</div>
