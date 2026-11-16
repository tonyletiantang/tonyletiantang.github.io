---
permalink: /
title: "Tony's Research Page"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% comment %} Cover panel: the live quantum-sde-viz scene as a decoration. Clicking it opens the visualization.
   The live site loads the page from GitHub Pages; the local preview loads the copy in /viz-preview/. {% endcomment %}
{% if jekyll.environment == "production" %}{% assign viz_url = "https://tonyletiantang.github.io/quantum-sde-viz/" %}{% else %}{% assign viz_url = "/viz-preview/" %}{% endif %}
<style>
.viz-cover { position: relative; aspect-ratio: 2.2 / 1; margin: 0 0 1.5em; border-radius: 10px; overflow: hidden; }
.viz-cover iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; display: block; pointer-events: none; }
.viz-cover a { position: absolute; inset: 0; }
</style>
<div class="viz-cover"><iframe id="viz-cover-frame" src="{{ viz_url }}?ambient" title="Quantum Advantage from Noise, an interactive visualization" tabindex="-1" aria-hidden="true"></iframe><a href="{{ viz_url }}" aria-label="Open the interactive visualization Quantum Advantage from Noise"></a></div>
<script>
(function () {
  // Tell the scene the site's light or dark theme, and pause it while it is scrolled out of view.
  var frame = document.getElementById('viz-cover-frame');
  var theme = function () { return document.documentElement.getAttribute('data-theme') === 'dark' ? 'dark' : 'light'; };
  var send = function (message) { if (frame.contentWindow) frame.contentWindow.postMessage(message, '*'); };
  frame.addEventListener('load', function () { send({ type: 'qsv-theme', theme: theme() }); });
  new MutationObserver(function () { send({ type: 'qsv-theme', theme: theme() }); })
    .observe(document.documentElement, { attributes: true, attributeFilter: ['data-theme'] });
  if ('IntersectionObserver' in window) {
    new IntersectionObserver(function (entries) { send({ type: 'qsv-visible', visible: entries[0].isIntersecting }); }).observe(frame);
  }
})();
</script>

I am Tony (Letian) Tang (汤乐天), a PhD student at University of Maryland in Physics. I am interested in quantum information in the interdisciplinary areas of field theory, quantum algorithms, and condensed matter physics. I wish to build efficient quantum algorithms inspired by mathematical structures in theoretical physics, and understand information dynamics in quantum matter and black holes.

<p class="doodle"><img src="{{ site.baseurl }}/images/meow.png" alt="Doodle of two fluffy friends with a heart"></p>
