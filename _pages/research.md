---
title: "DNet GT Lab - Research"
layout: textlay
excerpt: "DNet GT Lab -- Research"
sitemap: false
permalink: /research/
---

## Research

The DNet GT Lab conducts research on secure distributed systems, software engineering, privacy-enhancing technologies, artificial intelligence for software development, and decentralized applications.  
The group focuses on building reliable, scalable, and intelligent software systems for modern distributed environments.

### Current Research Themes

{% for theme in site.data.themes %}- {{ theme.title }}
{% endfor %}

---

## Research Projects

{% for group in site.data.projects %}

### {{ group.heading }}

{::nomarkdown}
{% include project-cards.html projects=group.projects %}
{:/nomarkdown}

{% endfor %}

---

## Research Areas

The lab’s research combines techniques from:

- Software Engineering
- Distributed Systems
- Artificial Intelligence
- Cybersecurity
- Privacy Engineering
- Blockchain and Decentralized Systems
- Machine Learning
- Secure Software Development

<!--
![]({{ site.url }}{{ site.baseurl }}/images/respic/SciPost.png)
{: style="width: 70%; float: center; margin: 0px"}
-->
