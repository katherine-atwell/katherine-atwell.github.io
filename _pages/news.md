---
layout: archive
title: "News"
permalink: /news/
author_profile: true
redirect_from:
  - /updates
---

{% assign everything = site.publications | concat: site.talks | concat: site.news %}
{% assign sorted = everything | sort: "date" | reverse %}

<div class="news">
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/font-awesome/4.5.0/css/font-awesome.min.css">
{% assign sorted = sorted | where_exp: "post", "post.hide_from_news != true" %}
<ul>{% for post in sorted %}
  <li><b>{% if post.date_label %}{{ post.date_label }}{% else %}{{ post.date | date: "%m.%d.%y" }}{% endif %}</b>: 
  {% if post.collection == "news" %}
    {{post.description}} <br>
  {% endif %}
  {% if post.collection == "publications" %}
    {% if post.news %}{{ post.news }}{% else %}Our work, <a href="{{ post.paperurl | default: post.url }}">"{{post.title}}"</a>, was published at <b>{{post.venueinformal}}</b>{% endif %} <br>
  {% endif %}
  {% if post.collection == "talks" %}
    I gave a talk at {{post.venue}} called "{{post.title}}" <br>
  {% endif %}
  </li>
{% endfor %}</ul>
</div>