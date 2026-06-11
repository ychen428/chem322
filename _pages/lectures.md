---
layout: default
permalink: /lectures/
title: lectures
nav: true
nav_order: 1
---
<h2>Lectures</h2>
<style>
thead.thead-light th,
thead.table-light th {
  background-color: transparent !important;
  color: inherit !important;
}
td { vertical-align: middle !important; }
a { text-decoration: underline !important; }
</style>
<table class="table table-hover" id="lectures-table">
  <thead class="thead-light">
    <tr>
      <th style="width: 5%">#</th>
      <th style="width: 25%">Topic</th>
      <th style="width: 30%">Lecture</th>
      <th style="width: 25%">Activity</th>
      <th style="width: 15%">QSR</th>
    </tr>
  </thead>
  <tbody>
    {% for item in site.data.lectures %}
    <tr>
      <td>{{ item.date }}</td>
      <td>{{ item.title }}</td>
      <td>
        {% if item.slides %}<a href="{{ item.slides }}">Slides</a>{% endif %}
        {% if item.slides and item.recording %} / {% endif %}
        {% if item.recording %}<a href="{{ item.recording }}">Recording</a>{% endif %}
      </td>
      <td>
        {% if item.activity %}<a href="{{ item.activity }}">Blank</a>{% endif %}
        {% if item.activity and item.activity_key %} / {% endif %}
        {% if item.activity_key %}<a href="{{ item.activity_key }}">Key</a>{% endif %}
      </td>
      <td>
        {% if item.qsr_blank %}<a href="{{ item.qsr_blank }}">Blank</a>{% endif %}
        {% if item.qsr_blank and item.qsr_key %} / {% endif %}
        {% if item.qsr_key %}<a href="{{ item.qsr_key }}">Key</a>{% endif %}
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>
<script>
  const rows = document.querySelectorAll('#lectures-table tbody tr');
  const col = 4;
  let i = rows.length - 1;
  while (i > 0) {
    const cell = rows[i].cells[col];
    const prevCell = rows[i - 1].cells[col];
    if (cell.innerHTML.trim() === prevCell.innerHTML.trim()) {
      prevCell.rowSpan = (cell.rowSpan || 1) + 1;
      cell.remove();
    }
    i--;
  }
</script>