---
layout: archive
title: "Public engagement"
permalink: /public-engagement/
author_profile: true
---

## Public engagement

<h2>Outreach publications</h2>
<ul class="publication-bullets">

  <li>Casanelles-Abella, J.; Moretti, M., (2025). Eine zu hohe verdichtung der städte kann die anzahl der arten und deren interaktionen reduzieren. N+L Inside 1/25. </li>

  <li>Leimgruber, M.; Casanelles-Abella, J.; Moretti, M., 2020. Bienenschutz in der stadt: more than honey? N+L Inside 1/20. </li>

</ul> 
<div class="publication-list">
  {% for post in site.publications reversed %}
    {% if post.category == 'manuscripts' %}
      {% include archive-single.html %}
    {% endif %}
  {% endfor %}
  </div>

<h2>Documentaries</h2>
<ul class="publication-bullets">

  <li>Fröhlich , B. Das Imkern in der Stadt boomt. NANO. <a href="https://www.3sat.de/wissen/nano/220520-bienen-nano-104.html" class="access-link">Access</a> </li>

</ul> 

<div class="publication-list">
  {% for post in site.publications reversed %}
    {% include archive-single.html %}
  {% endfor %}
  </div>