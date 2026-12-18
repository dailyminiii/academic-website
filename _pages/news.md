---
title: "News"
permalink: /news/
description: "Recent publications, awards, and research milestones from Minwoo Seong."
author_profile: true
---

{% assign entries = site.data.news | sort: "date" | reverse %}
{% for entry in entries %}
<article aria-labelledby="news-{{ entry.date }}">
  <p class="section-eyebrow"><time datetime="{{ entry.date }}">{{ entry.date | date: "%b %-d, %Y" }}</time></p>
  <h2 id="news-{{ entry.date }}">{{ entry.title | escape }}</h2>
  <p>{{ entry.description | escape }}</p>
  {% if entry.url and entry.link_label %}
  <p><a href="{{ entry.url | relative_url }}">{{ entry.link_label | escape }}</a></p>
  {% endif %}
</article>
{% endfor %}
