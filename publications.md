---
title: Publications
intro: Replace these placeholders with your papers, preprints, software papers, and book chapters.
---

{% assign pubs = site.data.publications | sort: 'year' | reverse %}

{% if site.show_publication_years %}
  {% assign grouped = pubs | group_by: 'year' %}
  {% for year_group in grouped %}
## {{ year_group.name }}

  {% for pub in year_group.items %}
- **{{ pub.title }}**  
  {{ pub.authors }}  
  *{{ pub.journal }}*  
  {% if pub.links %}
    {% for link in pub.links %}
      [{{ link.label }}]({{ link.url }}){% unless forloop.last %} · {% endunless %}
    {% endfor %}
  {% endif %}

  {% endfor %}
  {% endfor %}
{% else %}
  {% for pub in pubs %}
- **{{ pub.title }}** — {{ pub.authors }} — *{{ pub.journal }}*
  {% endfor %}
{% endif %}
