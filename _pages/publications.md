---
layout: page
permalink: /publications/
title: Research
description: Ongoing projects and published work.
nav: true
nav_order: 3
---

<!-- _pages/publications.md -->

<h2 class="research-heading">Ongoing research</h2>

<div class="research-card">
  <div class="research-title">Catastrophic Forgetting and Capability Recovery in LLMs</div>
  <div class="research-meta">with <a href="https://www.sfu.ca/fas/computing/people/faculty/faculty-members/linyi-li.html" target="_blank" rel="noopener">Prof. Linyi Li</a>, Simon Fraser University &middot; 2026&ndash;present</div>
  <ul>
    <li>Comparing how SFT and GRPO affect previously learned capabilities in Qwen2.5-3B-Instruct.</li>
    <li>Testing whether lost capabilities are erased or only harder to elicit, using checkpoint-specific perturbations, Pass@k, and retraining recovery.</li>
  </ul>
</div>

<div class="research-card">
  <div class="research-title">AI for Query Optimization</div>
  <div class="research-meta">IBM Db2 Query Optimization &middot; 2026&ndash;present</div>
  <ul>
    <li>Designing graph-based representations of SQL query structure for attention-based query optimization models.</li>
    <li>Using Bayesian optimization to pick query-specific rewrite rules from up to 2<sup>164</sup> configurations, cutting query execution time by 10% on average in a prototype.</li>
  </ul>
</div>

<h2 class="research-heading">Publications</h2>

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>
<div class="caption">
    Interested in trustworthy and reliable ML: continual learning and unlearning, interpretability, and algorithmic fairness. If you'd like to collaborate, please reach out!
</div>

<style>
.research-heading {
  font-size: 0.75rem; font-weight: 600; letter-spacing: 0.08em;
  text-transform: uppercase; color: var(--global-text-color-light);
  padding-bottom: 0.6rem; margin: 1.5rem 0 0.85rem;
  border-bottom: 1px solid var(--global-divider-color);
}
.research-card {
  border: 1px solid var(--global-divider-color); border-radius: 10px;
  padding: 1rem 1.25rem; margin-bottom: 0.85rem;
}
.research-title { font-weight: 600; margin-bottom: 0.25rem; }
.research-meta { font-size: 0.82rem; color: var(--global-text-color-light); margin-bottom: 0.5rem; }
.research-card ul { padding-left: 1.1rem; margin: 0; font-size: 0.9rem; }
.research-card li { margin-bottom: 0.3rem; }
</style>
