<h1 id="projects"></h1>

<h2 style="margin: 60px 0px -15px;">Projects</h2>

<div class="publications">
<ol class="bibliography">

{% for link in site.data.projects.main %}

<li>
<div class="pub-row">
  <div class="col-sm-3 abbr" style="position: relative; padding-right: 15px; padding-left: 15px;">

    {% if link.video %}
      <video class="teaser img-fluid z-depth-1"
             style="width:100%; height:auto;"
             autoplay muted loop playsinline>
        <source src="{{ link.video }}" type="video/mp4">
      </video>
    {% else %}
      <img src="{{ link.image }}"
           class="teaser img-fluid z-depth-1"
           style="width:100%; height:auto;">
    {% endif %}

    <abbr class="badge">{{ link.venue_short }}</abbr>
  </div>

  <div class="col-sm-9" style="position: relative; padding-right: 15px; padding-left: 20px;">
    {% if link.pdf %}
      <div class="title"><a href="{{ link.pdf }}">{{ link.title }}</a></div>
    {% elsif link.page %}
      <div class="title"><a href="{{ link.page }}">{{ link.title }}</a></div>
    {% else %}
      <div class="title">{{ link.title }}</div>
    {% endif %}

    <div class="author">{{ link.authors }}</div>
    <div class="periodical"><em>{{ link.venue }}</em></div>
    {% if link.description %}
      <div class="description" style="margin-top: 8px;">
        {{ link.description }}
      </div>
    {% endif %}
    {% if link.tools %}
      <div class="tools">
        <strong>Tools:</strong> {{ link.tools }}
      </div>
    {% endif %}

    <div class="links">
      {% if link.pdf %}
      <a href="{{ link.pdf }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">PDF</a>
      {% endif %}

      {% if link.code %}
      <a href="{{ link.code }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Code</a>
      {% endif %}

      {% if link.page %}
      <a href="{{ link.page }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Project Page</a>
      {% endif %}

      {% if link.data %}
      <a href="{{ link.data }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Dataset</a>
      {% endif %}

      {% if link.bibtex %}
      <a href="{{ link.bibtex }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">BibTex</a>
      {% endif %}

      {% if link.notes %}
      <strong><i style="color:#e74d3c; font-weight:600">{{ link.notes }}</i></strong>
      {% endif %}

      {% if link.others %}
      {{ link.others }}
      {% endif %}
    </div>
  </div>
</div>
</li>

<br>

{% endfor %}

</ol>
</div>