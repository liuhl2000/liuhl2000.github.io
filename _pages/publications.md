---
layout: page
permalink: /publications/
title: publications
description: Publications by category, in reverse chronological order.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

<h2 class="bibliography">Preprints and Technical Reports</h2>
{% bibliography --group_by none --query @*[category=report]* %}

<h2 class="bibliography">Conferences</h2>
{% bibliography --group_by none --query @*[category=conference]* %}

<h2 class="bibliography">Journal Papers</h2>
{% bibliography --group_by none --query @*[category=journal]* %}

<h2 class="bibliography">Workshop Papers</h2>
{% bibliography --group_by none --query @*[category=workshop]* %}

</div>
