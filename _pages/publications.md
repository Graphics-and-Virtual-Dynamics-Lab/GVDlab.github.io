---
title: "GVD Lab - Publications"
layout: gridlay
excerpt: "Research publications and patents of the Graphics and Virtual Dynamics Lab."
sitemap: false
permalink: /publications/
---

<div class="lab-page" markdown="0">

{% assign publications = site.data.publist | concat: site.data.publist_2026 %}

<header class="lab-page-title">

<h1>Publications</h1>

</header>

<nav class="lab-inline-nav" aria-label="Publication sections">

<a href="#research-highlights">Selected Publications</a>

<a href="#full-list-of-publications">Full Publication List</a>

<a href="#patents">Patents</a>

<a href="https://scholar.google.ca/citations?hl=en&amp;user=cTTXR50AAAAJ&amp;view_op=list_works&amp;sortby=pubdate">
Google Scholar &#8599;
</a>

</nav>

<section class="lab-section" id="research-highlights">

<h2>Selected Publications</h2>

<div class="lab-featured-publications">

{% assign seen_highlights = "|" %}

{% for publi in publications %}

{% assign venue_lower = publi.link.display | downcase %}
{% assign url_lower = publi.link.url | downcase %}

{% if venue_lower contains "patent application" or url_lower contains "/patent/" %}
{% continue %}
{% endif %}

{% assign title_key = publi.title | downcase | strip %}
{% assign publication_key = title_key | prepend: "|" | append: "|" %}

{% if seen_highlights contains publication_key %}
{% continue %}
{% endif %}

{% assign seen_highlights = seen_highlights | append: title_key | append: "|" %}

{% assign is_highlight = publi.highlight %}
{% assign image_name = publi.image %}
{% assign paper_description = publi.description %}
{% assign paper_news = publi.news1 %}

{% for original in site.data.publist_2026 %}

{% assign original_title = original.title | downcase | strip %}

{% if original_title == title_key %}

{% if original.highlight == 1 %}
{% assign is_highlight = 1 %}
{% endif %}

{% if image_name == "image.png" or image_name == blank %}
{% if original.image != blank and original.image != "image.png" %}
{% assign image_name = original.image %}
{% endif %}
{% endif %}

{% if paper_description == blank %}
{% assign paper_description = original.description %}
{% endif %}

{% if paper_news == blank %}
{% assign paper_news = original.news1 %}
{% endif %}

{% endif %}

{% endfor %}

{% if is_highlight == 1 %}

<article class="lab-featured-paper">

{% if image_name and image_name != empty and image_name != "image.png" %}

<div class="lab-paper-image">

<img
src="{{ site.baseurl }}/images/pubpic/{{ image_name }}"
alt="Research figure for {{ publi.title | escape }}"
loading="lazy"
onerror="this.parentElement.hidden=true;">

</div>

{% endif %}

<div class="lab-paper-body">

<h3 class="lab-paper-title">

<a href="{{ publi.link.url | escape }}">
{{ publi.title | escape }}
</a>

</h3>

<p class="lab-paper-authors">
{{ publi.authors | escape }}
</p>

<p class="lab-paper-venue">
<em>{{ publi.link.display | escape }}</em>
</p>

{% if paper_description and paper_description != empty %}

<p class="{% if paper_description contains 'Award' %}lab-paper-award{% else %}lab-paper-description{% endif %}">

{{ paper_description }}

</p>

{% endif %}

{% if paper_news and paper_news != empty %}

<p class="lab-paper-award">
{{ paper_news }}
</p>

{% endif %}

<a href="{{ publi.link.url | escape }}">
Read paper &#8599;
</a>

</div>

</article>

{% endif %}

{% endfor %}

</div>

</section>

<section class="lab-section" id="full-list-of-publications">

<h2>Full List of Publications</h2>

<div class="lab-publication-controls"
id="lab-publication-controls" hidden>

<div>

<label for="lab-publication-search">
Search publications
</label>

<input
type="search"
id="lab-publication-search"
placeholder="Title, author or journal">

</div>

<div>

<label for="lab-publication-year">
Publication year
</label>

<select id="lab-publication-year">

<option value="all">All years</option>

</select>

</div>

</div>

<p class="lab-muted"
id="lab-publication-count"
aria-live="polite"></p>

<div id="lab-publication-list">

{% assign seen_publications = "|" %}

{% for publi in publications %}

{% assign venue_lower = publi.link.display | downcase %}
{% assign url_lower = publi.link.url | downcase %}

{% if venue_lower contains "patent application" or url_lower contains "/patent/" %}
{% continue %}
{% endif %}

{% assign title_key = publi.title | downcase | strip %}
{% assign publication_key = title_key | prepend: "|" | append: "|" %}

{% if seen_publications contains publication_key %}
{% continue %}
{% endif %}

{% assign seen_publications = seen_publications | append: title_key | append: "|" %}

<article
class="lab-publication-entry"
data-venue="{{ publi.link.display | escape }}">

<h3 class="lab-paper-title">

<a href="{{ publi.link.url | escape }}">
{{ publi.title | escape }}
</a>

</h3>

<p class="lab-paper-authors">

{{ publi.authors | escape }}

</p>

<p class="lab-paper-venue">

<em>{{ publi.link.display | escape }}</em>

</p>

</article>

{% endfor %}

</div>

<p id="lab-publication-empty" hidden>

No publications match your search.

</p>

</section>

<section class="lab-section" id="patents">

<h2>Patents</h2>

{% assign seen_patents = "|" %}
{% assign patent_count = 0 %}

{% for publi in publications %}

{% assign venue_lower = publi.link.display | downcase %}
{% assign url_lower = publi.link.url | downcase %}

{% if venue_lower contains "patent application" or url_lower contains "/patent/" %}

{% assign patent_title = publi.title | downcase | strip %}
{% assign patent_key = patent_title | prepend: "|" | append: "|" %}

{% if seen_patents contains patent_key %}
{% continue %}
{% endif %}

{% assign seen_patents = seen_patents | append: patent_title | append: "|" %}
{% assign patent_count = patent_count | plus: 1 %}

<article class="lab-patent">

<h3 class="lab-paper-title">

{{ publi.title | escape }}

</h3>

<p class="lab-paper-authors">

{{ publi.authors | escape }}

</p>

{% if publi.link.display contains "18/891,586" %}

<p>Application filed in 2024.</p>

{% endif %}

<p class="lab-paper-venue">

{{ publi.link.display | escape }}

</p>

<a href="{{ publi.link.url | escape }}">

View patent record &#8599;

</a>

</article>

{% endif %}

{% endfor %}

{% if patent_count == 0 %}

<article class="lab-patent">

<h3 class="lab-paper-title">

Selective Multi-View Deep Model for 3D Object Classification

</h3>

<p class="lab-paper-authors">

Mona Alzahrani, Muhammad Usman, Saeed Anwar, Tarek Helmy

</p>

<p>

US Patent Application 18/891,586 — filed in 2024.

</p>

</article>

{% endif %}

</section>

</div>

<script>
(function () {
  'use strict';

  var controls = document.getElementById('lab-publication-controls');
  var search = document.getElementById('lab-publication-search');
  var yearFilter = document.getElementById('lab-publication-year');
  var list = document.getElementById('lab-publication-list');
  var count = document.getElementById('lab-publication-count');
  var empty = document.getElementById('lab-publication-empty');

  if (!controls || !search || !yearFilter ||
      !list || !count || !empty) {
    return;
  }

  var entries = Array.prototype.slice.call(
    list.querySelectorAll('.lab-publication-entry')
  );

  var years = [];

  entries.forEach(function (entry) {

    var venue = entry.getAttribute('data-venue') || '';

    var matches = venue.match(/\b(?:19\d{2}|20\d{2})\b/g);

    var year = matches
      ? matches[matches.length - 1]
      : '';

    entry.setAttribute('data-year', year);

    if (year && years.indexOf(year) === -1) {
      years.push(year);
    }

  });

  years.sort(function (a, b) {
    return Number(b) - Number(a);
  });

  years.forEach(function (year) {

    var option = document.createElement('option');

    option.value = year;
    option.textContent = year;

    yearFilter.appendChild(option);

  });

  function filterPublications() {

    var query = search.value.trim().toLowerCase();
    var selectedYear = yearFilter.value;
    var visible = 0;

    entries.forEach(function (entry) {

      var content = entry.textContent.toLowerCase();

      var year = entry.getAttribute('data-year');

      var matchesSearch =
        !query || content.indexOf(query) !== -1;

      var matchesYear =
        selectedYear === 'all' ||
        selectedYear === year;

      var show = matchesSearch && matchesYear;

      entry.hidden = !show;

      if (show) {
        visible++;
      }

    });

    count.textContent =
      'Showing ' + visible + ' of ' +
      entries.length + ' publications';

    empty.hidden = visible !== 0;

  }

  search.addEventListener('input', filterPublications);

  yearFilter.addEventListener(
    'change',
    filterPublications
  );

  controls.hidden = false;

  filterPublications();

})();
</script>
