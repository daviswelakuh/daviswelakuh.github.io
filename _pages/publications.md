---
layout: page
permalink: /publications/
title: Publications
description: Publications in reversed chronological order.
nav: true
nav_order: 3
---

{% include bib_search.liquid %}

{% capture publication_count %}{% bibliography_count --query @article[author ~= Welakuh] %}{% endcapture %}

<div class="publications publications-numbered" style="counter-reset: publication {{ publication_count | plus: 1 }};">

{% bibliography --query @article[author ~= Welakuh] %}

</div>

## Doctoral thesis

<div class="publications">

{% bibliography --query @phdthesis[author ~= Welakuh] %}

</div>
