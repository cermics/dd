---
layout: page
title: Sustainability at CERMICS
subtitle: Our charter, our annual General Assembly and useful resources
cover-img: /assets/images-cermics/image14.jpg
css:
  - /assets/css/dd.css
---

{% assign charter = site.data.charter | first %}

<p class="dd-note">This page is maintained by the CERMICS working group on sustainable development.
It is a space of free expression for the group: its content does not represent an official position
of the lab's direction.</p>

CERMICS has adopted a **sustainability charter** to reduce the environmental impact of its research
activities (travel, conferences, digital tools) on a trajectory compatible with the IPCC
recommendations. The charter is a collective and living document: it is discussed every year at a
**General Assembly** open to all members of the lab. This page gathers the charter, the minutes of the
Assemblies and the work under way.

<p class="dd-contacts">
<strong>Contacts:</strong>
<a href="https://thebiglouloup.github.io/loucaspillaudvivien/">Loucas Pillaud-Vivien</a> (sustainability officer)
and Damien Le Moël (PhD students' representative).
Questions, suggestions and proposals for the next Assembly are welcome all year round.
</p>

<nav class="dd-toc" aria-label="On this page">
<a href="#our-charter">Charter</a>
<a href="#general-assembly">General Assembly</a>
<a href="#climate-training">Climate training</a>
<a href="#carbon-footprint">Carbon footprint</a>
<a href="#resources">Resources</a>
</nav>

## Our charter

<div class="dd-charter">
<a class="dd-poster" href="{{ charter.pdf | relative_url }}"><img src="{{ charter.thumbnail | relative_url }}" alt="The CERMICS sustainability charter, {{ charter.edition }} edition (A1 poster, in French)"></a>
<div class="dd-charter-text" markdown="1">
The **{{ charter.edition }} edition** of the charter (in French) makes recommendations in three areas:

- **Travel**: avoid flying when the trip takes less than 6 hours by train; limit air travel so that the
  lab's total flight emissions stay on a reduction trajectory; avoid short stays and extend missions to
  distant destinations.
- **Lab life**: vegetarian meals at the lab's conferences and events; an annual climate training; a
  confidential annual individual carbon footprint for every member; a reasoned, energy-efficient use
  of digital tools and AI.
- **Adoption and updates**: an annual discussion at the General Assembly and, every three years, a
  formal vote on its renewal (2/3 majority among both permanent and non-permanent members).

<p class="dd-buttons">
<a href="{{ '/charte/' | relative_url }}">Full text (French)</a>
<a href="{{ charter.pdf | relative_url }}">A1 poster (PDF)</a>
</p>
</div>
</div>

The poster is displayed in the coffee room. The charter is also the lab's answer to the sustainability
strategy of the [École des Ponts](https://ecoledesponts.fr/lecole/une-ecole-engagee/developpement-durable),
whose [schéma directeur DD&RS 2026–2030](https://ecoledesponts.fr/sites/default/files/pages/Ecole/ENPC-Sch%C3%A9ma_directeur_DD%26RS_2026-2030.pdf)
(in French) encourages each of its laboratories to adopt a charter and to appoint a sustainability
correspondent.

{% if site.data.charter.size > 1 %}
Previous editions:
{% for ed in site.data.charter offset: 1 %}[{{ ed.edition }}]({{ ed.pdf | relative_url }}){% unless forloop.last %} · {% endunless %}{% endfor %}
{% endif %}

## General Assembly

Every year, the sustainability General Assembly brings together permanent and non-permanent members of
the lab to discuss the charter and propose new actions. It is a place for debate and proposals rather
than decisions: each consensus is submitted to the lab's direction, which either applies it or calls
for a wider vote. The minutes are published below. The next Assembly will take place in 2027.

{% for ag in site.data.assemblies %}
<div class="dd-ag">
<h3>{{ ag.date | date: "%B %Y" }}</h3>
<p class="dd-meta">{{ ag.date | date: "%A %-d %B %Y" }}{% if ag.participants %} · {{ ag.participants }}{% endif %}</p>
<p class="dd-buttons">
{% if ag.slides %}<a href="{{ ag.slides | relative_url }}">Slides{% if ag.slides_lang %} ({{ ag.slides_lang }}){% endif %}</a>{% endif %}
{% if ag.summary %}<a href="{{ ag.summary | relative_url }}">Summary{% if ag.summary_lang %} ({{ ag.summary_lang }}){% endif %}</a>{% endif %}
</p>
{% if ag.highlights %}
<ul>
{% for h in ag.highlights %}<li>{{ h | markdownify | remove: "<p>" | remove: "</p>" | strip }}</li>
{% endfor %}</ul>
{% endif %}
</div>
{% endfor %}

## Climate training

- Every year, the lab organises a climate workshop, the [Climate Fresk](https://fresqueduclimat.org)
  or the [2 Tonnes workshop](https://www.2tonnes.org) (about 3 hours). It is mandatory for PhD students
  of the EDMH doctoral school and open to all members of the lab.
- **Next session: February–March 2027.** The dates will be announced in January.
- Other workshops (on water, on the economic transition…) can be organised if 5 to 10 people are
  interested: a survey will be sent out.

## Carbon footprint

The lab's greenhouse-gas emissions for 2022–2025 have been recorded with the tools of
[Labos 1point5](https://labos1point5.org). The data are collected; what is missing is their analysis.
A working group is studying them, especially work travel, to build meaningful indicators (by category of
members, by mode of transport…) before any discussion of quantified targets. Results will be posted on
this page.

## Resources

{% for group in site.data.resources %}
<h3 class="dd-res-group">{{ group.group }}</h3>
{% if group.intro %}<p class="dd-res-intro">{{ group.intro }}</p>{% endif %}
<div class="dd-cards">
{% for r in group.links %}<a class="dd-card" href="{{ r.url }}"><span class="dd-card-title">{{ r.name }}{% if r.lang %}<span class="dd-card-lang">{{ r.lang }}</span>{% endif %}</span><span class="dd-card-desc">{{ r.desc }}</span></a>
{% endfor %}</div>
{% endfor %}
