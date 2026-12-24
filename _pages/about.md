---
permalink: /
title: "Welcome to the Lab of Mobility Optimization and DEcision Science (MODES) at HKUST(GZ)"
author_profile: true
---

<!-- 分段注释: 文字描述部分开始 -->
Led by Dr. Xiaotong Sun, the Lab of **Mobility Optimization and DEcision Science (MODES)** at HKUST (GZ) focuses on the *planning, operation, and regulation of multi-modal transportation systems empowered by emerging technologies*. Drawing on optimization, game theory, and AI-driven approaches, MODES advances research through a **dual lens**: **modeling** to *understand how complex transportation systems operate*, and **optimizing** to *enhance their inter- and intra-compatibilities*.
<!-- 分段注释: 文字描述部分结束 -->


<!-- 分段注释: Research Highlights部分开始 -->
# Research Highlights

![1](../images/research_highlight.gif)<br>
<!-- 分段注释: Research Highlights部分结束 -->

   
<!-- 分段注释: Recent Updates部分开始 -->
# Recent Updates

{% include modes-feed.html %}
<div class="recent-updates">
{% for item in feed %}
  {% if forloop.index == 6 %}
  <details>
    <summary style="cursor:pointer; margin:1em 0">Show earlier updates and publications</summary>
  {% endif %}
  <article style="padding: .8em 0; border-bottom: 1px solid #ddd">
    <small>{{ item.date | date: "%B %d, %Y" }}{% if item.collection == 'publications' and item.newly_accepted != true %} · {% if item.accepted %}Accepted by {% endif %}<em>{{ item.venue | escape }}</em>{% endif %}</small>
    <h3 style="margin: .3em 0; font-size: 1em">
      {% if item.collection == 'publications' %}
        <a href="{{ '/publications/' | relative_url }}#{{ item.url | slugify }}">{% if item.newly_accepted %}Newly accepted by <em>{{ item.venue | escape }}</em> — {% endif %}{{ item.title | escape }}</a>
      {% else %}
        <a href="{{ item.url | relative_url | escape }}">{{ item.title | markdownify | remove: "<p>" | remove: "</p>" | strip }}</a>
      {% endif %}
    </h3>
  </article>
{% endfor %}
{% if feed.size > 5 %}</details>{% endif %}
</div>

[View all updates]({{ '/updates/' | relative_url }}) · [View all publications]({{ '/publications/' | relative_url }})
