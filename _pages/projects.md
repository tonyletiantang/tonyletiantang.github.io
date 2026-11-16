---
layout: archive
title: "Projects"
permalink: /projects/
author_profile: true

# One entry per project. The title links to the project; the description is shown under it.
# To add a project, copy an entry and change its three fields.
projects:
  - title: "Quantum Advantage from Noise"
    url: "https://tonyletiantang.github.io/quantum-sde-viz/"
    description: "Simulation of a family of nonlinear stochastic differential equations and its quantum encoding. An interactive visualization of Bravyi et al. ([arXiv:2606.08349](https://arxiv.org/abs/2606.08349))."
---

{% for p in page.projects %}
<div class="list__item">
<article class="archive__item" itemscope itemtype="http://schema.org/CreativeWork">
<h2 class="archive__item-title" itemprop="headline"><a href="{{ p.url }}">{{ p.title }}</a></h2>
{{ p.description | markdownify }}
</article>
</div>
{% endfor %}
