<h2 id="publications">Publications</h2>

<ol class="pub-list">
{% for link in site.data.publications.main %}
<li class="pub{% unless link.image %} pub--text-only{% endunless %}">
  {% if link.image %}
  <div class="pub-figure">
    <img src="{{ link.image }}" alt="" loading="lazy">
  </div>
  {% endif %}
  <div class="pub-body">
    <div class="pub-title">{{ link.title }}</div>
    {% if link.conference_short or link.notes %}
    <div class="pub-meta">
      {% if link.conference_short %}<span>{{ link.conference_short }}</span>{% endif %}
      {% if link.notes %}<span class="pub-note">{{ link.notes }}</span>{% endif %}
    </div>
    {% endif %}
    <div class="pub-authors">{{ link.authors }}</div>
    <div class="pub-venue">{{ link.conference }}</div>
    <div class="pub-links">
      {% if link.pdf %}<a href="{{ link.pdf }}" target="_blank" rel="noopener">PDF<span class="arrow" aria-hidden="true">↗</span></a>{% endif %}
      {% if link.code %}<a href="{{ link.code }}" target="_blank" rel="noopener">Code<span class="arrow" aria-hidden="true">↗</span></a>{% endif %}
      {% if link.page %}<a href="{{ link.page }}" target="_blank" rel="noopener">Project Page<span class="arrow" aria-hidden="true">↗</span></a>{% endif %}
      {% if link.bibtex %}<a href="{{ link.bibtex }}" target="_blank" rel="noopener">BibTeX<span class="arrow" aria-hidden="true">↗</span></a>{% endif %}
      {% if link.others %}{{ link.others }}{% endif %}
    </div>
  </div>
</li>
{% endfor %}
</ol>
