---
layout: page
title: Music
permalink: /music/
---

<div style="max-width:350px;margin:24px auto;">
  <iframe style="border:0;width:100%;height:522px;"
    src="https://bandcamp.com/EmbeddedPlayer/album=3304837301/size=large/bgcol=f5f5f5/linkcol=0687f5/track=1288479702/transparent=true/"
    seamless>
    <a href="https://neginerock.bandcamp.com/album/lost-oceanography">Lost Oceanography by Srzhypc</a>
  </iframe>
</div>

## 作品

<ul>
{% for post in site.categories.music %}
  <li>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    <small style="color:#999">{{ post.date | date: "%Y-%m-%d" }}</small>
  </li>
{% endfor %}
</ul>
