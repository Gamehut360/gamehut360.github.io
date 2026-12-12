---
layout: page
title: Planning
permalink: /planning/
---

Notes that apply across countries rather than to one of them.

{% assign notes = site.pages | where_exp: "p", "p.path contains 'planning/'" | where_exp: "p", "p.path != 'planning/index.md'" | sort: "title" %}
{% for p in notes %}- [{{ p.title }}]({{ p.url | relative_url }})
{% endfor %}
