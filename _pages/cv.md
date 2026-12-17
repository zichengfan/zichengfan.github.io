---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

<p class="cv-download"><a href="{{ "/files/Zicheng_Fan_CV.pdf" | relative_url }}" class="btn btn--primary"><i class="fas fa-file-pdf" aria-hidden="true"></i> Download full CV (PDF)</a></p>

## Research Areas

- Representation learning, computer vision and geospatial artificial intelligence (GeoAI)
- Street view imagery as spatial data infrastructure
- Measuring crime, safety and inequality in urban environments

## Positions

<ul class="cv-list">
  <li><span><strong>PhD Candidate</strong>, Urban Analytics Lab, National University of Singapore</span><span class="cv-when">2023–present</span></li>
  <li><span><strong>Research Assistant</strong>, Institute of Space and Earth Information Science, The Chinese University of Hong Kong</span><span class="cv-when">Oct 2026–Mar 2027</span></li>
  <li><span><strong>Graduate Research Assistant</strong>, Centre for Advanced Spatial Analysis, University College London</span><span class="cv-when">Aug–Dec 2022</span></li>
  <li><span><strong>Undergraduate Research Assistant</strong>, School of Architecture, Soochow University</span><span class="cv-when">2018–2020</span></li>
</ul>

## Education

<ul class="cv-list">
  <li><span><strong>PhD in GeoAI and Urban Analytics</strong>, National University of Singapore<br>Advisor: Prof. Filip Biljecki</span><span class="cv-when">2023–present</span></li>
  <li><span><strong>MRes in Spatial Data Science and Visualisation</strong>, University College London, with Distinction<br>Advisor: Dr. Valerio Signorelli</span><span class="cv-when">2021–2022</span></li>
  <li><span><strong>MSc in Space Syntax: Architecture and Cities</strong>, University College London, with Distinction<br>Advisor: Prof. Kayvan Karimi</span><span class="cv-when">2020–2021</span></li>
  <li><span><strong>BEng in Urban and Rural Planning</strong>, Soochow University</span><span class="cv-when">2015–2020</span></li>
</ul>

## Publications

{% assign n_journal = site.publications | where: "category", "manuscripts" | size %}
{% assign n_conf = site.publications | where: "category", "conferences" | size %}
{% assign n_pre = site.publications | where: "category", "preprints" | size %}
{% assign n_book = site.publications | where: "category", "books" | size %}
{{ n_journal }} journal articles, {{ n_conf }} conference papers, {{ n_book }} book chapter{% if n_book != 1 %}s{% endif %} and {{ n_pre }} {% if n_pre == 1 %}preprint{% else %}preprints or manuscripts under review{% endif %}. The full list is on the [Publications](/publications/) page. Selected first-author work:

- **Fan, Z.**, Feng, C.-C., Biljecki, F., 2025. [Coverage and bias of street view imagery in mapping the urban environment](/publication/2025-01-svi-coverage). *Computers, Environment and Urban Systems*.
- **Fan, Z.**, Biljecki, F., 2024. [Nighttime Street View Imagery: A new perspective for sensing urban lighting landscape](/publication/2024-12-nighttime-svi). *Sustainable Cities and Society*.
- **Fan, Z.**, Fujiwara, K., Liu, P., Zhang, F., Biljecki, F., 2027. [From Street View to Visual Networks: Image-based Mapping of Landmark Visibility and Urban Visual Connections](/publication/2025-05-landmark-visibility). *Cities*.
- **Fan, Z.**, Signorelli, V., 2024. [Is the noise still going on? Predicting repeat noise complaints with historical time course and random forest classifiers](/publication/2024-02-noise-complaints). *Environment and Planning B: Urban Analytics and City Science*.

## Teaching

Teaching assistant at the National University of Singapore. Details are on the [Teaching](/teaching/) page.

<ul class="cv-list">
  <li><span>DEP5111 Advanced Urban Data Science</span><span class="cv-when">Jan–May 2026</span></li>
  <li><span>AR5301 Introduction to Geographic Information Systems</span><span class="cv-when">Aug–Dec 2025</span></li>
  <li><span>DEP5111 Planning Technologies</span><span class="cv-when">Jan–May 2025</span></li>
  <li><span>CDE2212 Artificial Intelligence for Design</span><span class="cv-when">Aug–Dec 2024</span></li>
</ul>

## Presentations

Conference presentations at Geoinformatics 2026 (CPGIS), the 15th International Space Syntax Symposium (SSS15) and CUPUM 2025, and invited talks and seminars at Tsinghua University, Guangzhou University, the University of Cambridge and NUS. The full list is on the [Talks](/talks/) page.

## Honors and Awards

<ul class="cv-list">
  <li><span>Tan Cheng Siong Research Scholarship, National University of Singapore</span><span class="cv-when">2026</span></li>
  <li><span>NUS President's Graduate Fellowship, National University of Singapore</span><span class="cv-when">2023–2026</span></li>
  <li><span>Second Prize, 6th "Chengyuan Cup" Planning Decision Support Model Design Competition, Beijing Municipal Institute of City Planning &amp; Design</span><span class="cv-when">2021</span></li>
  <li><span>Best Undergraduate Thesis Award, Soochow University</span><span class="cv-when">2020</span></li>
  <li><span>Undergraduate Overseas Exchange Scholarship, Soochow University</span><span class="cv-when">2017</span></li>
</ul>

## Professional Service

Reviewer for *Computers, Environment and Urban Systems*; *Environment and Planning B: Urban Analytics and City Science*; *International Journal of Applied Earth Observation and Geoinformation*; *npj Urban Sustainability*; *Scientific Data*; *Transactions in Urban Data, Science, and Technology*; and *Urban Informatics*.

## Media

- The Straits Times, December 2026. *What Singapore loses to the light?* Interactive graphics story on light pollution in Singapore, featuring our nighttime street view imagery work. [Link](https://www.straitstimes.com/multimedia/graphics/2026/12/light-pollution-singapore/index.html)
- Lianhe Zaobao, November 2025. Front-page coverage of our work mapping Singapore's nighttime lighting with street view imagery. [Link](https://zb.sg/g/yxBq)

## Skills

- **Programming:** Python, R, JavaScript
- **Machine learning and data science:** PyTorch, PyTorch Geometric, TensorFlow, Open3D
