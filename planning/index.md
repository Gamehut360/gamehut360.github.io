---
layout: page
title: Planning
permalink: /planning/
---

Planning notes: documents, money, insurance, finding places and a bed, and other things
that apply across countries.

{% assign notes = site.pages | where_exp: "p", "p.path contains 'planning/'" | where_exp: "p", "p.path != 'planning/index.md'" | sort: "title" %}
{% for p in notes %}- [{{ p.title }}]({{ p.url | relative_url }})
{% endfor %}
