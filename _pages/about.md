---
layout: about
title: About
permalink: /
subtitle: Undergraduate student · Beijing Foreign Studies University
selected_papers: false
social: false
announcements:
  enabled: false
latest_posts:
  enabled: false
---

{% assign portrait = site.static_files | where: "path", "/assets/img/yiyang-profile.jpg" | first %}
{% if portrait %}
<style>
  .personal-portrait { float: right; width: 29%; max-width: 240px; margin: 0.2rem 0 1.4rem 1.8rem; border-radius: 6px; height: auto; }
  @media (max-width: 576px) { .personal-portrait { float: none; display: block; width: 60%; max-width: 220px; margin: 0 auto 1.5rem; } }
</style>
<img class="personal-portrait" src="{{ '/assets/img/yiyang-profile.jpg' | relative_url }}" alt="Portrait of Yiyang Chen" width="960" height="1280">
{% endif %}

I am an undergraduate student at Beijing Foreign Studies University. My research interests lie in African politics, political thought, and intellectual history.

I previously studied at Lancaster University and attended a summer school at the University of Nairobi.

<div style="clear: both;"></div>
