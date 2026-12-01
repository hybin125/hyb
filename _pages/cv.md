---
title: "教育与荣誉"
permalink: /cv/
author_profile: true
---

## 教育背景

{% include education.html %}

## 科研成果

{% include publications-list.html %}

## 荣誉

{% for honor in site.data.honors %}
- {{ honor }}
{% endfor %}

## 证书

{% for certificate in site.data.certificates %}
- {{ certificate }}
{% endfor %}
