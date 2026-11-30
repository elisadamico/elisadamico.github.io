---
layout: base.njk
title: Data Science
heading: Data Work and Experience
# Project cards (pictured ones first). Leave url out for a card with no link.
projects:
  - name: Three-Variable Chart Builder
    kind: Web app
    about: Teaching tool for charting disasters, food prices, and conflict data.
    url: https://www.elisadamico.net/graphs-three-variables/
    link_label: Open the chart builder
    image: /assets/img/chart-builder.jpg
  - name: The Analysis Stage
    kind: Interactive R lab
    about: Reproduce a published difference-in-differences result on dams and conflict, in R that runs in the browser.
    url: https://www.elisadamico.net/analysis-stage-lab/
    link_label: Open the lab
    image: /assets/img/analysis-stage-lab.jpg
  - name: Drivers of Fishery-Related Militarized Disputes
    kind: R Shiny app
    about: Global annual map of temperature anomalies, fish stocks, and fishery MIDs.
    url: https://elisadamico.shinyapps.io/FishyMIDsApp/
    link_label: Open the app
    image: /assets/img/fishy-mids-app.jpg
  - name: CherryBlossom
    kind: RStudio theme
    about: Dark RStudio theme with soft pink and green syntax highlighting.
    url: https://github.com/elisadamico/CherryBlossom-rstheme
    link_label: View on GitHub
    image: /assets/img/theme-cherryblossom.jpg
  - name: Holiday Cheer
    kind: RStudio theme
    about: Dark RStudio theme in holiday reds, greens, and gold.
    url: https://github.com/elisadamico/holiday-cheer-rstudio-theme
    link_label: View on GitHub
    image: /assets/img/theme-holiday-cheer.jpg
  - name: Climate Data Central
    kind: Data repository
    about: A central repository of climate data resources.
    url: https://github.com/elisadamico/climate-data-central
    link_label: View on GitHub
  - name: Nighttime Lights to Country-Year Data
    kind: QGIS · Python
    about: Pulls nighttime lights statistics by country border in QGIS and exports to CSV.
    url: https://github.com/elisadamico/Nighttime-Lights-Raster-Data-to-Country-Year-CSV---QGIS-Python
    link_label: View on GitHub
  - name: Updated GDELT Data Extraction
    kind: SQL guide
    about: A working query sample for the updated GDELT SQL interface.
    url: https://github.com/elisadamico/Updated-GDELT-Data-Extraction
    link_label: View on GitHub
  - name: Country Name Standardization
    kind: Stata · Excel
    about: Merges data on country names across spellings, codes, and languages.
    url: https://github.com/elisadamico/Country-Name-Standardization-Stata-and-Excel
    link_label: View on GitHub
  - name: Peace Agreement Scrape and Filter
    kind: R · BigQuery
    about: Filters peace agreement data scraped through Google BigQuery, for PeaceRep.
    url: https://github.com/elisadamico/Peace-Agreement-Scrape-and-Filter
    link_label: View on GitHub
  - name: PDF Download and Keyword Search
    kind: R · text search
    about: Downloads PDFs from URLs and exports keyword passages to a spreadsheet.
    url: https://github.com/elisadamico/TEXT-SEARCH-PROJECT-Download-PDFs-Search-them
    link_label: View on GitHub
  - name: Shapefile and CSV Merging
    kind: QGIS · Python · Stata
    about: Joins shapefiles to county attribute tables in QGIS, then cleans the result in Stata.
    url: https://github.com/elisadamico/Location-Data-Merging-Shapefile-and-CSV-Joining-QGIS-Stata-Python---RAINE-and-NRI-Database
    link_label: View on GitHub
  - name: Panel Dataset Macros
    kind: Excel VBA
    about: Excel macros that build unit-by-date shells for large panel datasets.
    url: https://github.com/elisadamico/Useful-Macros-for-creating-large-unit-date-Panel-datasets
    link_label: View on GitHub
---

<div class="section"><div class="container split wide-left">
<div class="prose"><div class="plain-heads">

<h3>Research and Data Experience</h3>

{% yearlist %}
2026– | ESOC Lead, [eEarth](https://eearth.io/), Empirical Studies of Conflict (ESOC) and International Crisis Group collaboration<br>*Liaising between Crisis Group’s eEarth team and ESOC researchers on resource-related conflict early warning*
2025– | Data Manager, Global PeaceHub: Mediation and Negotiators Database (MEND)
2023–2024 | Data and Modeling Research Consultant, University of Denver and World Wildlife Fund<br>*Forecasting future fisheries conflict; working with big data and running prediction models*
2023 | Automation Research Consultant, University of St Andrews, School of International Relations<br>*Global Fragmentation and Peacemaking PeaceRep Consultancy and Database Building*
2023 | Data Scientist, Chicago Public Schools, School Counseling and Postsecondary Advising<br>*Data science, empirical modeling, Google Apps Script, SQL, and SAS*
2023 | Quantitative Research Associate, Institute for Racial Justice<br>*Transcribed and coded focus group recordings, synthesizing data on equity in gifted programming*
2018–2023 | Research Assistant, Loyola University Chicago, Department of Political Science<br>*Worked with E. Hansen, K. Camarena, P. Boyle, S. Maxey, T. Maboudi, M. Melin, S. Kang, and J. Kao*
2017 | Special Interest Groups Data Analyst, Project VoteSmart<br>*Web-scraping and cleaning of special interest groups data in R*
2016 | Research Analyst, The Scottish Parliament, Edinburgh<br>*Served under Alex Rowley, Member of the Scottish Parliament. Devolution of powers, taxation, and public well-being*
{% endyearlist %}

</div></div>
<div class="prose"><div class="plain-heads">

<a class="profile-card" href="https://github.com/elisadamico"><img src="/assets/img/github-profile.png" alt="GitHub profile of Elisa D’Amico" width="538" height="822" loading="lazy"><span class="btn btn-outline">View my GitHub</span></a>

<h3>Computer and Technical Skills</h3>

{% yearlist %}
**Data Skills**: Querying (SQL, Google BigQuery); geospatial analysis; web scraping and data mining; machine learning (k-means); text analysis
**Software Proficiency**: R, Python, SQL, Stata, QGIS, SAS, SPSS, JMP, Excel VBA, Google Apps Script, LaTeX
**Statistical Methods**: Difference-in-Differences; Survey Experiments; Granger Causality; OLS; Multilevel Models; Logistic Regression; Survival Analysis (Weibull, Cox-PH); Random Forest; Generalized Additive Models; Change Point Analysis; Principal Component Analysis
{% endyearlist %}

<h3>Certifications</h3>

{% yearlist %}
2023 | DataCamp Data Scientist Professional, R, SQL, and Python
2023 | Qualtrics XM Professional Certification
2022 | Empirical Implications of Theoretical Models (EITM) Certification
{% endyearlist %}

<h3>Ad Hoc Projects</h3>

<ul class="compact-list">
<li>Stata templates for quasi-experimental projects</li>
<li>Chicago crime and census data via R and APIs</li>
<li>Interactive map of climate disasters and migration</li>
<li>Qualtrics quizzes with complex grading schemes</li>
<li>Merging climate law data with Excel VBA and Stata</li>
</ul>

</div></div>
</div></div>

<div class="page-title"><h2>Replication Data</h2></div>

<div class="section"><div class="container narrow prose">

Data and code for my published articles are on Harvard Dataverse. For a walkthrough of how to set up a reproducible project from the start, see the [Reproducible Projects slides](/assets/files/ecr-forum-nov2026.pdf) from the SPIRe ECR Forum (with Nikita Khokhlov).

{% yearlist %}
2026 | [Regional El Niño Patterns Shape Wheat-Flour Price Responses to Climate Disasters](https://doi.org/10.7910/DVN/4QHFA1). Replication data for my article in *Environmental Research Letters*.
2026 | [The Price of Instability: Hydrological Disasters, Food Prices, and Violent Conflict](https://doi.org/10.7910/DVN/917DMH). Replication data for my article in *Humanities and Social Sciences Communications*.
2026 | [Difference-in-Differences Estimation: A Quasi-Experimental Approach to Sustainable Development Interventions](https://doi.org/10.7910/DVN/FGCPNU). Replication data for my article in *Global Environmental Politics*.
2025 | [Private Goods for Peace: Economic Provisions of Peace Agreements and the Durability of Peace](https://doi.org/10.7910/DVN/I4NXPL). Replication data for my article with S. Sosa and M. Melin in the *Journal of Peace Research*.
2025 | [Timing Matters: Analyzing Climate Policies and Adaptive Resilience](https://doi.org/10.7910/DVN/JYHGTF). Replication data for my article with T. Maboudi in *Climate Policy*.
2025 | [Resilient by Design: Isolating Impactful Climate Adaptation Measures in New England](https://doi.org/10.7910/DVN/GBWZEC). Replication data for my article in *npj Climate Action*.
2025 | [From Garments to Grievances: The Dynamics of Urban Growth and Economic Shocks in Rapidly Industrializing Economies](https://doi.org/10.7910/DVN/XE1MQE). Replication data for my article in the *Review of International Political Economy*.
{% endyearlist %}

</div></div>

<div class="page-title"><h2>Selected Projects and Tools</h2></div>

<div class="section"><div class="container">
<div class="link-cards four-up">
{% for project in projects %}{% if project.url %}<a class="link-card" href="{{ project.url }}">{% else %}<div class="link-card">{% endif %}<p class="post-tag">{{ project.kind }}</p><h3>{{ project.name }}</h3>{% if project.image %}<img class="card-shot" src="{{ project.image }}" alt="" loading="lazy">{% endif %}<p>{{ project.about }}</p>{% if project.url %}<span class="more">{{ project.link_label }}</span></a>{% else %}</div>{% endif %}
{% endfor %}</div>
</div></div>
