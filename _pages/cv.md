---
layout: academic
title: CV
permalink: /cv/
redirect_from:
  - /resume
---
<article class="page-content prose" markdown="1">
{% include academic-page-intro.html %}

## Education

- **B.S. in Computer Science**, Sun Yat-sen University, 2028 (expected)
- Applying for Ph.D. programs for Fall 2028

## Research Interests

{% include academic-interests.html %}

## Publications

<ul class="cv-publications">
  {% assign papers = site.publications | sort: 'date' | reverse %}
  {% for paper in papers %}
    <li>
      <a href="{{ paper.url | relative_url }}">{{ paper.title | escape }}</a>
      <p class="publication-authors">{% include academic-authors.html paper=paper %}</p>
      <span class="publication-venue">{% include academic-venue.html paper=paper %}</span>
    </li>
  {% endfor %}
</ul>

## Academic Service

- Reviewer for ICML, NeurIPS, and TMLR
- ICML Gold Reviewer

## Skills

C/C++ and Python

## Contact

[{{ site.author.email }}](mailto:{{ site.author.email }})

{% include academic-contact.html %}
</article>
