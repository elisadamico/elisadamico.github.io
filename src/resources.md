---
layout: base.njk
title: Student Resources
heading: Student Resources
description: Code templates, data guides, and tools for students working with quantitative and spatial data.
rhelp:
  - name: Installing R and RStudio
    kind: Guide
    about: Step-by-step setup for R, RStudio, and the tidyverse, with older RStudio releases for Macs on macOS 13 or earlier.
    url: /teaching/pol40950/r-help/install/
    link_label: Read the guide
  - name: Common R Errors, Decoded
    kind: Guide
    about: Plain-English translations of the error messages beginners see most, with the fix for each.
    url: /teaching/pol40950/r-help/errors/
    link_label: Read the guide
  - name: Writing and Rendering in Quarto
    kind: Guide
    about: How to write text and R code in one document, render it to HTML or PDF, and fix a render that fails.
    url: /teaching/pol40950/r-help/quarto/
    link_label: Read the guide
  - name: Glossary of Key Terms
    kind: Reference
    about: Short, plain-language definitions of the terms in an introductory statistics course, from residuals to p-values.
    url: /teaching/pol40950/r-help/glossary/
    link_label: Open the glossary
  - name: "Sample Week: Simple Regression"
    kind: Slides and lab
    about: Concept slides and a Quarto lab with data from my graduate statistics course, POL40950 at University College Dublin.
    url: /teaching/pol40950/
    link_label: See the sample week
templates:
  - name: Three-Variable Chart Builder
    kind: Interactive tool
    about: Explore disasters, food prices, and conflict from my research. Map up to three variables to a bar, line, or scatter chart, or to a world map, and switch between the descriptive data and the papers’ estimated results with 95% intervals.
    url: https://www.elisadamico.net/graphs-three-variables/
    link_label: Open the chart builder
    extra_links:
      - label: Slides
        url: https://www.elisadamico.net/graphs-three-variables/lecture_slides.pdf
      - label: GitHub
        url: https://github.com/elisadamico/graphs-three-variables
  - name: "The Analysis Stage: A Difference-in-Differences Lab"
    kind: Interactive lab
    about: Reproduce a published Callaway and Sant’Anna difference-in-differences result on hydropower dams and conflict, build the treatment variable from dam data with dplyr, then make your own analysis choices, all in R running in the browser with nothing to install.
    url: https://www.elisadamico.net/analysis-stage-lab/
    link_label: Open the lab
    extra_links:
      - label: GitHub
        url: https://github.com/elisadamico/analysis-stage-lab
  - name: Difference-in-Differences Project Template
    kind: R template
    about: Sample code and data from my master’s course at the University of Basel, where students built difference-in-differences analyses around their own research questions. A good starting point for a first DID project.
    url: https://github.com/elisadamico/MA-Student-DID-Project-Sample
    link_label: View on GitHub
  - name: OLS Regression with Geographic Data
    kind: Jupyter notebook
    about: A step-by-step OLS template in Python using World Bank agricultural land data and EM-DAT disaster data, with an exported PDF report to follow along.
    url: https://github.com/elisadamico/Geography_OLS_Regression
    link_label: View on GitHub
guides:
  - name: Climate Data Central
    kind: Data resource
    about: A repository to centralize and preserve climate data resources.
    url: https://github.com/elisadamico/climate-data-central
  - name: Nighttime Lights to Country-Year Data
    kind: QGIS and Python guide
    about: Extracting nighttime lights rasters, pulling statistics by country border in QGIS, and exporting country-level data.
    url: https://github.com/elisadamico/Nighttime-Lights-Raster-Data-to-Country-Year-CSV---QGIS-Python
  - name: Shapefile and CSV Merging
    kind: QGIS, Python, and Stata guide
    about: Joining a shapefile to an attribute table by state and county, then cleaning the merged data in Stata.
    url: https://github.com/elisadamico/Location-Data-Merging-Shapefile-and-CSV-Joining-QGIS-Stata-Python---RAINE-and-NRI-Database
  - name: Country Name Standardization
    kind: Stata and Excel tools
    about: Merging datasets on country names despite differences in spelling, abbreviations, codes, and languages.
    url: https://github.com/elisadamico/Country-Name-Standardization-Stata-and-Excel
  - name: Reproducible Projects
    kind: Slides
    about: Setting a project up so it survives you. Covers deposited archives, what journals accept, Dataverse and OSF, data you cannot share, qualitative work, and getting started with git. With Nikita Khokhlov, from the SPIRe ECR Forum (24 November 2026).
    url: /assets/files/ecr-forum-nov2026.pdf
    link_label: View the slides
  - name: Updated GDELT Data Extraction
    kind: SQL guide
    about: A working sample of the query format the current GDELT SQL interface requires.
    url: https://github.com/elisadamico/Updated-GDELT-Data-Extraction
---

<div class="section"><div class="container narrow prose">

These are materials I have put together for my own students and research assistants. Feel free to use and adapt them. If you use one in a course, I’d be glad to hear about it.

</div></div>

<div class="page-title"><h2>Getting Started with R</h2></div>

<div class="section"><div class="container">
<div class="link-cards">
{% for t in rhelp %}<a class="link-card" href="{{ t.url }}"><p class="post-tag">{{ t.kind }}</p><h3>{{ t.name }}</h3><p>{{ t.about }}</p><span class="more">{{ t.link_label }}</span></a>
{% endfor %}</div>
</div></div>

<div class="page-title"><h2>Code Templates</h2></div>

<div class="section"><div class="container">
<div class="link-cards">
{% for t in templates %}{% if t.extra_links %}<div class="link-card"><p class="post-tag">{{ t.kind }}</p><h3><a href="{{ t.url }}">{{ t.name }}</a></h3>{% if t.image %}<a href="{{ t.url }}" tabindex="-1" aria-hidden="true"><img class="card-shot" src="{{ t.image }}" alt="" loading="lazy"></a>{% endif %}<p>{{ t.about }}</p><p class="more"><a href="{{ t.url }}">{{ t.link_label }}</a>{% for x in t.extra_links %} · <a href="{{ x.url }}">{{ x.label }}</a>{% endfor %}</p></div>{% else %}<a class="link-card" href="{{ t.url }}"><p class="post-tag">{{ t.kind }}</p><h3>{{ t.name }}</h3><p>{{ t.about }}</p><span class="more">{{ t.link_label }}</span></a>{% endif %}
{% endfor %}</div>
</div></div>

<div class="page-title"><h2>Data Guides</h2></div>

<div class="section"><div class="container">
<div class="link-cards">
{% for t in guides %}<a class="link-card" href="{{ t.url }}"><p class="post-tag">{{ t.kind }}</p><h3>{{ t.name }}</h3><p>{{ t.about }}</p><span class="more">View on GitHub</span></a>
{% endfor %}</div>
</div></div>

<div class="section"><div class="container narrow prose center">

Getting ready for the academic job market? See my [Job Market Resources](/jobmarket/) for Notion templates to track applications and manage a research pipeline.

</div></div>

<div class="section"><div class="container narrow prose">

<h2 class="no-caps">Advice on Academic Careers</h2>

<p>The <a href="/wicip/sessions/">WICIP Session Library</a> collects talks on publishing, the job market, research agendas, and more. Search the advice from every session.</p>

{% include "wicip-search.njk" %}

</div></div>
<script src="/assets/js/library.js?v={{ buildId }}" defer></script>
