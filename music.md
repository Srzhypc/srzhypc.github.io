---
layout: page
title: Music
permalink: /music/
---

<div style="max-width:500px;margin:24px auto 8px;">
  <iframe style="border:0;display:block;width:100%;aspect-ratio:350/620;"
    src="https://bandcamp.com/EmbeddedPlayer/album=3304837301/size=large/bgcol=f5f5f5/linkcol=0687f5/track=1288479702/transparent=true/"
    seamless>
  </iframe>
</div>

<p style="text-align:center;font-size:13px;color:#888;margin-top:0;">
  <a href="https://neginerock.bandcamp.com/album/lost-oceanography" target="_blank">在 Bandcamp 打开 Lost Oceanography</a>
</p>

## 作品

<ul>
{% for post in site.categories.music %}
  <li>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    <small style="color:#999">{{ post.date | date: "%Y-%m-%d" }}</small>
  </li>
{% endfor %}
</ul>
