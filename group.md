---
layout: default
title: Group
permalink: /group/
---
<style>
.group-title {font-size:32px;font-weight:400;}
.group-section {padding:24px 0;border-bottom:1px solid var(--line);}
.group-section:last-child {border-bottom:0;}
.group-section h2 {font-size:22px;font-weight:400;margin:0 0 20px;}
.group-grid {display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,320px),1fr));gap:24px;}
.group-member {display:flex;align-items:center;gap:24px;}
.group-member img {width:125px;aspect-ratio:4/5;object-fit:cover;border-radius:5px;}
.group-member h3 {font-size:18px;font-weight:400;margin:0 0 6px;}
.group-member p {font-size:15px;color:var(--muted);margin:0;}
.group-member .member-links {margin-top:10px;}
.group-section .recruiting {font-size:15px;color:var(--muted);font-style:italic;margin:0;}
@media(max-width:480px){.group-member{align-items:flex-start;gap:16px;}.group-member img{width:100px;}}
</style>
<h1 class="group-title">Group</h1>
{% assign categories = "Principal Investigator|Postdoctoral Researchers|Ph.D. Students|Master's Students|Undergraduate Researchers|Visiting Students and Collaborators|Alumni" | split: "|" %}
{% for category in categories %}
{% assign members = site.data.group | where: "category", category %}
{% if members.size > 0 or category == "Ph.D. Students" %}
<section class="group-section">
  <h2>{{ category }}</h2>
  {% if members.size > 0 %}
  <div class="group-grid">
    {% for member in members %}
    <article class="group-member">
      {% if member.photo %}<img src="{{ member.photo | relative_url }}" alt="Portrait of {{ member.name | escape }}">{% endif %}
      <div>
        <h3>{{ member.name | escape }}</h3>
        <p>{{ member.role | escape }}{% if member.department %}<br>{{ member.department | escape }}{% endif %}{% if member.institution %}<br>{{ member.institution | escape }}{% endif %}</p>
        <p class="member-links">{% if member.homepage %}<a href="{{ member.homepage | relative_url }}">Homepage</a>{% endif %}{% if member.scholar %} · <a href="{{ member.scholar | escape }}">Google Scholar</a>{% endif %}{% if member.cv %} · <a href="{{ member.cv | relative_url }}">CV</a>{% endif %}</p>
      </div>
    </article>
    {% endfor %}
  </div>
  {% else %}
  <p class="recruiting">Recruiting</p>
  {% endif %}
</section>
{% endif %}
{% endfor %}
<section class="group-section">
  <h2>Join Us</h2>
  <p>We are looking for motivated students interested in classical and quantum error correction. Please visit the <a href="{{ '/opening/' | relative_url }}">Opening</a> page for more information.</p>
</section>
