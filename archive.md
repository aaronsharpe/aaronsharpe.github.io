---
layout: default
title: "Archive"
permalink: "/archive/"
hide_from_nav: true
---

{%- assign by_year = site.posts | group_by_exp: "post", "post.date | date: '%Y'" -%}
{%- for year in by_year %}
<div class="year-border" markdown="1">
## {{ year.name }}
<ul class="archive-list">
{%- for post in year.items %}
  <li><span class="post-meta">{{ post.date | date: "%b %-d" }}</span><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></li>
{%- endfor %}
</ul>
</div>
{%- endfor %}
