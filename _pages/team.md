---
title: "GVD Lab - People"
layout: gridlay
excerpt: "Members of the Graphics and Virtual Dynamics Lab."
sitemap: false
permalink: /team/
---

<div class="lab-page" markdown="0">

<header class="lab-page-title">
<h1>People</h1>
</header>

<p>
We are looking for new PhD and Master's students to join the lab.
<a href="{{ '/open-positions' | relative_url }}">See open positions.</a>
</p>

<nav class="lab-inline-nav" aria-label="People sections">
<a href="#principal-investigator">Principal Investigator</a>
<a href="#current-students">Current Students</a>
<a href="#alumni">Alumni</a>
<a href="#external-collaborators">External Collaborators</a>
<a href="#administrative-support">Administrative Support</a>
</nav>

<section class="lab-section" id="principal-investigator">

<h2>Principal Investigator</h2>

<div class="lab-pi">

{% for person in site.data.pi_members %}

{% include member-profile.html member=person kind="pi" %}

{% endfor %}

</div>

</section>

<section class="lab-section" id="current-students">

<h2>Current Students</h2>

{% assign student_categories = "PhD|Masters|Undergrad|Visiting" | split: "|" %}

{% for category in student_categories %}

{% assign category_members = site.data.current_members | where: "category", category %}

<h3 class="lab-category-title" id="students-{{ category | downcase }}">

{% case category %}
{% when "PhD" %}
PhD Students
{% when "Masters" %}
Master's Students
{% when "Undergrad" %}
Undergraduate Students
{% when "Visiting" %}
Visiting Students
{% endcase %}

</h3>

{% if category_members.size > 0 %}

<div class="lab-people-grid">

{% for person in category_members %}

{% include member-profile.html member=person kind="student" %}

{% endfor %}

</div>

{% else %}

<p class="lab-muted" style="margin-top:12px;">
No students currently listed in this category.
</p>

{% endif %}

{% endfor %}

</section>

<section class="lab-section" id="alumni">

<h2>Alumni</h2>

<div class="lab-people-grid">

{% for person in site.data.alumni_members %}

{% include member-profile.html member=person kind="alumni" %}

{% endfor %}

</div>

</section>

<section class="lab-section" id="external-collaborators">

<h2>External Collaborators</h2>

<div class="lab-people-grid">

{% for person in site.data.external_collaborators %}

{% include member-profile.html member=person kind="collaborator" %}

{% endfor %}

</div>

</section>

<section class="lab-section" id="administrative-support">

<h2>Administrative Support</h2>

<p>
For administrative inquiries, please contact
<a href="mailto:muhammad.usman8@ontariotechu.ca">
muhammad.usman8@ontariotechu.ca</a>.
</p>

</section>

</div>
