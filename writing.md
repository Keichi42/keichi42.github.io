---
layout: default
title: 글
permalink: /writing/
---
{% if site.posts.size > 0 %}
<ul class="list">
{% for post in site.posts %}
<li><span class="date">{{ post.date | date: "%Y.%m.%d" }}</span><a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
{% endfor %}
</ul>
{% else %}
<p class="empty">첫 글을 준비하고 있습니다.</p>
{% endif %}
