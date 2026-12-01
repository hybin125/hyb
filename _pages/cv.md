---
title: "Education & Honors"
permalink: /cv/
author_profile: true
---

## Education

{% include education.html %}

## Research

{% include publications-list.html %}

## Honors

{% for honor in site.data.honors %}
- {{ honor }}
{% endfor %}

## Certifications

{% for certificate in site.data.certificates %}
- {{ certificate }}
{% endfor %}
