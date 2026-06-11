---
layout: default
permalink: /resources/
title: resources
nav: true
nav_order: 3
---

<style>
thead.thead-light th,
thead.table-light th {
  background-color: transparent !important;
  color: inherit !important;
}
</style>

<div class="post">
  <header class="post-header">
    <h1 class="post-title">{{ page.title }}</h1>
  </header>
  <article class="post-content clearfix">

    <h2>Coursepack</h2>
    <p><a href="/assets/pdf/coursepack.pdf">Coursepack PDF</a></p>

<h2>Homework Keys</h2>
<div style="display: flex; flex-wrap: wrap; gap: 0.25rem 1.5rem;">
  {% for i in (1..13) %}
  {% assign num = i | prepend: "0" | slice: -2, 2 %}
  <a href="/assets/pdf/hw_{{ num }}_key.pdf">HW {{ i }}</a>
  {% endfor %}
</div>

<h2>Past Exams</h2>
<table class="table table-hover">
  <thead class="thead-light">
    <tr>
      <th>Year</th>
      <th>Exam 1</th>
      <th>Exam 2</th>
      <th>Exam 3</th>
      <th>Exam 4</th>
    </tr>
  </thead>
  <tbody>
    {% for row in site.data.past_exams %}
    <tr>
      <td>{{ row.year }}</td>
      {% assign exams = "exam1,exam2,exam3,exam4" | split: "," %}
      {% for e in exams %}
      <td>
        {% if row[e].blank %}<a href="{{ row[e].blank }}">Blank</a>{% endif %}
        {% if row[e].blank and row[e].key %} / {% endif %}
        {% if row[e].key %}<a href="{{ row[e].key }}">Key</a>{% endif %}
        {% if row[e].video %}{% if row[e].blank or row[e].key %} / {% endif %}<a href="{{ row[e].video }}">Video</a>{% endif %}
      </td>
      {% endfor %}
    </tr>
    {% endfor %}
  </tbody>
</table>
  </article>
</div>