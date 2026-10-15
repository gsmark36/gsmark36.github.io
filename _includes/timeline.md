{% comment %}
  Dated entries with an optional logo, e.g. Education or Work Experience.
  `end`, `details` and `logo` are optional.
  Usage: {% include_relative _includes/timeline.md id="work" title="Work Experience" data="work" %}
{% endcomment %}
{% assign items = site.data[include.data] %}
{% if items and items.size > 0 %}
{% assign logo_count = items | where_exp: "item", "item.logo" | size %}
<h2 id="{{ include.id }}">{{ include.title }}</h2>

<ol class="entry-list{% if logo_count > 0 %} entry-list--logos{% endif %}">
{% for item in items %}
<li class="entry">
  <div class="entry-date">{{ item.start }}{% if item.end %} – {{ item.end }}{% endif %}</div>
  {% if logo_count > 0 %}
  <div class="entry-logo">
    {% if item.logo %}<img src="{{ item.logo }}" alt="" loading="lazy">{% endif %}
  </div>
  {% endif %}
  <div class="entry-body">
    <div class="entry-name">{{ item.name }}</div>
    <div class="entry-role">{{ item.role }}</div>
    {% if item.details %}<div class="entry-details">{{ item.details }}</div>{% endif %}
  </div>
</li>
{% endfor %}
</ol>
{% endif %}
