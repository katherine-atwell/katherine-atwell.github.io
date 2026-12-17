---
permalink: /
title: "About"
layout: archive
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<div class="retro-window">
<div class="retro-window__bar">About</div>
<div class="about-list">

<div class="about-list__item"><svg width="16" height="16" viewBox="0 0 8 8" shape-rendering="crispEdges" aria-hidden="true"><rect x="1" y="0" width="4" height="1" fill="#00626e"></rect><rect x="0" y="1" width="1" height="4" fill="#00626e"></rect><rect x="5" y="1" width="1" height="4" fill="#00626e"></rect><rect x="1" y="5" width="4" height="1" fill="#00626e"></rect><rect x="5" y="5" width="1" height="1" fill="#00626e"></rect><rect x="6" y="6" width="1" height="1" fill="#00626e"></rect><rect x="7" y="7" width="1" height="1" fill="#00626e"></rect></svg><div>I'm an AI researcher working on how to measure and improve the behavior of large language models. Most recently I was a Founding Research Scientist at Prior Foundry (a16z Speedrun SR006), where I built benchmarks and evaluation tools for AI agents that predict and simulate the results of social science experiments.</div></div>

<div class="about-list__item"><svg width="16" height="16" viewBox="0 0 8 8" shape-rendering="crispEdges" aria-hidden="true"><rect x="3" y="1" width="2" height="1" fill="#9a4a00"></rect><rect x="0" y="2" width="8" height="1" fill="#9a4a00"></rect><rect x="1" y="3" width="6" height="1" fill="#9a4a00"></rect><rect x="2" y="4" width="4" height="2" fill="#9a4a00"></rect><rect x="7" y="3" width="1" height="3" fill="#9a4a00"></rect></svg><div>I earned my PhD in Computer Science, advised by <a href="https://www.malihealikhani.com/">Malihe Alikhani</a>, and graduated from Northeastern in 2026. My dissertation was on responsible NLP systems that understand, enact and critically assess human communicative goals. In spring 2026 I taught Northeastern's undergraduate NLP course as Instructor of Record.</div></div>

<div class="about-list__item"><svg width="16" height="16" viewBox="0 0 10 10" shape-rendering="crispEdges" aria-hidden="true"><rect x="4" y="0" width="2" height="9" fill="#8a0087"></rect><rect x="0" y="2" width="10" height="1" fill="#8a0087"></rect><rect x="0" y="3" width="1" height="3" fill="#8a0087"></rect><rect x="9" y="3" width="1" height="2" fill="#8a0087"></rect><rect x="0" y="6" width="3" height="1" fill="#8a0087"></rect><rect x="8" y="5" width="2" height="1" fill="#8a0087"></rect><rect x="2" y="9" width="6" height="1" fill="#8a0087"></rect></svg><div>My research focuses on LLM evaluation and AI safety: benchmarks and measurement frameworks grounded in decision theory, linguistics and the social sciences, and post-training methods such as SFT and DPO. My recent work <a href="https://arxiv.org/abs/2508.16846">BASIL</a> (ACM FAccT 2026) introduced a Bayesian framework for measuring sycophancy in LLMs and was covered in <a href="https://www.scientificamerican.com/article/ai-chatbots-are-sucking-up-to-you-with-consequences-for-your-relationships/">Scientific American</a>. I've published 15+ papers at venues including ACL, EMNLP, FAccT, NAACL and UAI (Best Paper, UAI 2022), with research funded by Amazon, DARPA and the CDC.</div></div>

<div class="about-list__item"><svg width="16" height="16" viewBox="0 0 8 8" shape-rendering="crispEdges" aria-hidden="true"><rect x="1" y="0" width="1" height="8" fill="#1a1a1a"></rect><rect x="2" y="0" width="5" height="4" fill="#b0001a"></rect></svg><div>I'm looking for research scientist roles in LLM evaluation, AI safety and AI for science, in Boston or remote. Reach me at <a href="mailto:kate.atwell98@gmail.com">kate.atwell98@gmail.com</a>.</div></div>

<!-- TODO(Kate): confirm the Cambridge Chamber Singers line is still current -->
<div class="about-list__item"><svg width="12" height="16" viewBox="0 0 6 8" shape-rendering="crispEdges" aria-hidden="true"><rect x="4" y="0" width="1" height="6" fill="#8a0087"></rect><rect x="5" y="1" width="1" height="2" fill="#8a0087"></rect><rect x="1" y="5" width="3" height="3" fill="#8a0087"></rect><rect x="0" y="6" width="1" height="1" fill="#8a0087"></rect></svg><div>Outside of research I boulder, play piano, sing with the <a href="https://cambridgechambersingers.org/">Cambridge Chamber Singers</a> and spend as much time outdoors as I can.</div></div>

<div class="about-list__interests"><b>Research interests:</b> LLM evaluation and benchmarking · sycophancy and model reliability · AI safety and alignment · AI agents for social science · fair and accessible NLP.</div>

</div>
</div>

<div class="retro-window">
<div class="retro-window__bar">Recent publications</div>
{% assign reversed_pubs = site.publications | reverse %}
{% for post in reversed_pubs limit:8 %}
  {% include archive-single-pub-summary.html %}
{% endfor %}
<p><a href="{{ base_path }}/publications/">All publications</a></p>
</div>
