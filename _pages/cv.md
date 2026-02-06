---
permalink: /cv/
title: "Academic CV"
---

## Education

| Year | Degree | Institution |
|------|--------|-------------|
| <!-- TODO --> | <!-- TODO: Degree --> | <!-- TODO: University --> |
| <!-- TODO --> | <!-- TODO: Degree --> | <!-- TODO: University --> |

## Experience

| Period | Position | Organization |
|--------|----------|-------------|
| <!-- TODO --> | <!-- TODO: Role --> | <!-- TODO: Organization --> |
| <!-- TODO --> | <!-- TODO: Role --> | <!-- TODO: Organization --> |

## Skills

<!-- TODO: List your key skills, tools, programming languages, etc. -->

## Publications

Publications are loaded automatically from `_data/publications.yml`.

{% for pub in site.data.publications %}
- **{{ pub.title }}**
  {{ pub.authors }}.
  *{{ pub.venue }}*, {{ pub.year }}.{% if pub.doi %}
  [DOI]({{ pub.doi }}){% endif %}{% if pub.pdf %}
  \| [PDF]({{ pub.pdf }}){% endif %}{% if pub.code %}
  \| [Code]({{ pub.code }}){% endif %}
{% endfor %}

## Contact & Profiles

- Email: [your.email@example.com](mailto:your.email@example.com) <!-- TODO: Update email -->
- GitHub: [yourusername](https://github.com/yourusername) <!-- TODO: Update -->
- LinkedIn: [yourusername](https://linkedin.com/in/yourusername) <!-- TODO: Update -->
- Google Scholar: [Profile](https://scholar.google.com/citations?user=YOUR_ID) <!-- TODO: Update -->
- ORCID: [0000-0000-0000-0000](https://orcid.org/0000-0000-0000-0000) <!-- TODO: Update -->

## Download

<!-- TODO: Optionally add a PDF link: [Download CV (PDF)](/assets/docs/cv.pdf) -->
