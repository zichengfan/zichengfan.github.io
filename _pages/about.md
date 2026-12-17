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

**SVI and its 3D Potential**

My research involves developing computational methods for 3D urban environment analysis. The following visualizations demonstrate SVI-based reconstruction techniques used in urban perception studies:

<div class="figure-row">
  <figure class="figure">
    <video autoplay loop muted playsinline preload="metadata" poster="{{ "/images/about/point_cloud_rotation_day_scene_poster.jpg" | relative_url }}" aria-label="Point cloud rotation, day scene">
      <source src="{{ "/images/about/point_cloud_rotation_day_scene.mp4" | relative_url }}" type="video/mp4">
    </video>
    <figcaption>Day scene point cloud reconstruction</figcaption>
  </figure>
  <figure class="figure">
    <video autoplay loop muted playsinline preload="metadata" poster="{{ "/images/about/point_cloud_rotation_night_scene_poster.jpg" | relative_url }}" aria-label="Point cloud rotation, night scene">
      <source src="{{ "/images/about/point_cloud_rotation_night_scene.mp4" | relative_url }}" type="video/mp4">
    </video>
    <figcaption>Night scene point cloud reconstruction</figcaption>
  </figure>
</div>

The method has been added to [ZenSVI](https://github.com/koito19960406/ZenSVI), a powerful toolset for collecting and analyzing SVI for scalable urban research. I am also involved in the development of [VoxCity](https://github.com/kunifujiwara/VoxCity), a Python package that provides a seamless solution for grid-based 3D city model generation and urban simulation for cities worldwide.

**Multi-modality Perception of Urban Environment**

I have led and developed the Nighttime SVI project, to broadly collect day-night paired SVI across Singapore, and apply the data to map street-level lighting conditions across the city. The project was [reported in Nanyang Sin-Chew Lianhe Zaobao](https://zb.sg/g/yxBq), the largest Chinese newspaper in Singapore, and was featured on the front page. It was also featured in *[What Singapore loses to the light?](https://www.straitstimes.com/multimedia/graphics/2026/12/light-pollution-singapore/index.html)*, a graphics story on light pollution by The Straits Times.

<figure class="figure">
  <img src="{{ "/images/about/nighttime_svi_example.jpg" | relative_url }}" alt="Nighttime SVI example">
  <figcaption>Example of nighttime Street View Imagery collected in Singapore</figcaption>
</figure>

**Visual Connections Between Urban Landmarks**

Visibility is usually simulated from 3D models along lines of sight. In a study published in [*Cities*](/publication/2025-05-landmark-visibility), I instead map where landmarks can be seen by detecting them in street view imagery, and link these viewpoints into a network that shows how landmarks are visually connected through the streets.

<figure class="figure">
  <video controls playsinline preload="none" poster="{{ "/images/publications/landmark_visibility_video_poster.jpg" | relative_url }}" aria-label="Short video introducing the landmark visibility study">
    <source src="{{ "/images/publications/landmark_visibility_video.mp4" | relative_url }}" type="video/mp4">
  </video>
  <figcaption>A short video introducing the study. Music "Deliberate Thought" by Kevin MacLeod (incompetech.com), CC BY 4.0</figcaption>
</figure>
