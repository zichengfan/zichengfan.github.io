---
permalink: /
title: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am a PhD candidate in GeoAI and Urban Analytics at the **Urban Analytics Lab**, National University of Singapore, advised by Prof. Filip Biljecki. My research interests lie at the intersection of urban morphology, spatial perception, and deep learning, with a special focus on **Street View Imagery (SVI)**, its usability and uncertainty as a research tool. I am currently engaged in investigating and simulating the complexity of human visual perception in 3D built environments.

News
------
{% include news-list.html limit=6 %}

[All news](/news/)

Education
------
- PhD in GeoAI and Urban Analytics, National University of Singapore, 2023–present
- Master of Research in Spatial Data Science and Visualisation, University College London, 2021–2022
- Master of Science in Space Syntax: Architecture and Cities, University College London, 2020–2021
- Bachelor of Engineering in Urban and Rural Planning, Soochow University, 2015–2020

Research Interests
------
- Representation learning, computer vision and geospatial artificial intelligence (GeoAI)
- Street view imagery as spatial data infrastructure
- Measuring crime, safety and inequality in urban environments

**Uncertainty and Reliability of Street View Imagery**

Street view imagery is now a common source for mapping cities, but each panorama sees only part of its surroundings. In a study published in [*Computers, Environment and Urban Systems*](/publication/2025-01-svi-coverage), I estimate how much of every building facade Google Street View covers in central London, by tracing lines of sight from panoramas to building outlines. About 62% of buildings are covered, at 12% of their facades on average, and non-residential buildings are over-represented. The publication page has an interactive sketch of the method.

<figure class="figure">
  <img src="{{ "/images/about/svi_coverage_map.jpg" | relative_url }}" alt="Map of central London buildings coloured by the share of their facade covered by street view imagery">
  <figcaption>Share of each building facade covered by Google Street View in central London. Blue buildings are not covered. Basemap © OpenStreetMap contributors</figcaption>
</figure>

I also contribute to open tools for this work, [ZenSVI](https://github.com/koito19960406/ZenSVI) for collecting and analysing street view imagery, and [VoxCity](https://github.com/kunifujiwara/VoxCity) for 3D city models and urban simulation.

**Multimodal Sensing of Urban Environments**

I have led and developed the Nighttime SVI project, to broadly collect day-night paired SVI across Singapore, and apply the data to map street-level lighting conditions across the city. The project was [reported in Nanyang Sin-Chew Lianhe Zaobao](https://zb.sg/g/yxBq), the largest Chinese newspaper in Singapore, and was featured on the front page. It was also featured in *[What Singapore loses to the light?](https://www.straitstimes.com/multimedia/graphics/2026/12/light-pollution-singapore/index.html)*, a graphics story on light pollution by The Straits Times. The open dataset now supports work comparing street-level and satellite nighttime light, published in [*Remote Sensing of Environment*](/publication/2027-01-sdgsat-nightlight), and I have contributed to a study using [street view video](/publication/2027-01-street-view-video), which adds movement and sound to street-level sensing.

<figure class="figure">
  <img src="{{ "/images/about/nighttime_svi_example.jpg" | relative_url }}" alt="Nighttime SVI example">
  <figcaption>Example of nighttime Street View Imagery collected in Singapore</figcaption>
</figure>

**Visual Connections in Cities**

Visibility is usually simulated from 3D models along lines of sight. In a study published in [*Cities*](/publication/2025-05-landmark-visibility), I instead map where landmarks can be seen by detecting them in street view imagery, and link these viewpoints into a network that shows how landmarks are visually connected through the streets.

<figure class="figure">
  <video controls playsinline preload="none" poster="{{ "/images/publications/landmark_visibility_video_poster.jpg" | relative_url }}" aria-label="Short video introducing the landmark visibility study">
    <source src="{{ "/images/publications/landmark_visibility_video.mp4" | relative_url }}" type="video/mp4">
  </video>
  <figcaption>A short video introducing the study. Music "Deliberate Thought" by Kevin MacLeod (incompetech.com), CC BY 4.0</figcaption>
</figure>
