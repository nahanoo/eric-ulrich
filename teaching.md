---
title: Teaching
intro: Example teaching and mentoring entries.
---

{% assign teaching = site.data.teaching | sort: 'year' | reverse %}

{% for item in teaching %}
## {{ item.year }}
**{{ item.role }}** — {{ item.course }}

{{ item.details }}

{% endfor %}

## Mentoring
You can also use this page to list student supervision, reading groups, workshops, or community contributions.
