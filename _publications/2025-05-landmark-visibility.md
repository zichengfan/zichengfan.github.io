---
title: 'From Street View to Visual Networks: Image-based Mapping of Landmark Visibility and Urban Visual Connections'
collection: publications
category: manuscripts
permalink: /publication/2025-05-landmark-visibility
date: 2027-01-03
venue: 'Cities'
excerpt: 'Can images be quantitatively applied to replace traditional LoS-based analysis, to investigate the visibility of urban objects at a large scale?'
citation: '<strong>Fan, Z.</strong>, Fujiwara, K., Liu, P., Zhang, F., Biljecki, F., 2027. From Street View to Visual Networks: Image-based Mapping of Landmark Visibility and Urban Visual Connections. Cities 181, 107928.'
doi: '10.1016/j.cities.2026.107928'
arxivurl: 'https://arxiv.org/abs/2505.11809'
bibtexurl: '/files/bib/fan_landmark_2026.bib'
thumbnail: '/images/publications/landmark_visibility_framework.jpg'
---

<figure class="figure">
  <img src="{{ "/images/publications/landmark_visibility_framework.jpg" | relative_url }}" alt="Research framework: image-based visibility at single locations, visual connections in the street network, and the two case studies">
  <figcaption>Research framework: landmark detection in street view imagery, the visual-spatial graph, and the two case studies.</figcaption>
</figure>

Urban visibility analysis traditionally relies on line-of-sight (LoS) simulations, which capture geometric occlusion. However, these approaches require accurate 3D data that are often unavailable and may not represent how visually distinctive urban landmarks are encountered from everyday street environments. We reformulate landmark visibility assessment as an urban visual search problem in image space by leveraging the widespread availability of street view imagery (SVI). Given a reference image of a target landmark, a Visual-Language Model (VLM) is applied to detect the landmark in direction- and zoom-controlled SVI. A successful detection indicates machine-recognised landmark presence at the corresponding viewpoint. Beyond isolated viewpoints, we construct a heterogeneous visual-spatial graph linking landmarks, street view locations, and the urban spaces that mediate them. It maps the locations and strengths of visual connections and indicates shared visual corridors among multiple landmarks. Using Google Street View panoramas captured during 2008–2024, we conducted two case studies. Across six well-known landmark structures in global cities, the image-based method achieves an overall detection accuracy of 87.1%, with a precision of 68.0% and an F1-score of 77.7% for landmark-visible locations. In a second case study along the River Thames in London, the heterogeneous graph reveals multi-landmark connections and identifies key mediating locations, including bridge decks, which commonly serve as viewpoints. The proposed method complements LoS-based visibility analysis in data-constrained settings. It also offers an early-stage screening tool for identifying visually sensitive urban spaces, with relevance to heritage view management, visual impact assessment, and urban planning.

<figure class="figure">
  <video controls playsinline preload="none" poster="{{ "/images/publications/landmark_visibility_video_poster.jpg" | relative_url }}" aria-label="Short video introducing the landmark visibility study">
    <source src="{{ "/images/publications/landmark_visibility_video.mp4" | relative_url }}" type="video/mp4">
  </video>
  <figcaption>A short video introducing the study. Imagery from Google Street View and Wikimedia Commons. Music "Deliberate Thought" by Kevin MacLeod (incompetech.com), CC BY 4.0</figcaption>
</figure>

<figure class="figure">
  <img src="{{ "/images/publications/landmark_visibility_six_cities.jpg" | relative_url }}" alt="Maps of landmark visibility from street view imagery, 3D simulation and Flickr photos for six landmarks">
  <figcaption>Six landmarks in global cities: locations where the landmark is detected in street view imagery (blue), visible in 3D simulation (red), and where Flickr photos tagged with the landmark were taken (orange). Basemap: © OpenStreetMap contributors.</figcaption>
</figure>

<figure class="figure">
  <img src="{{ "/images/publications/landmark_visibility_thames_paths.jpg" | relative_url }}" alt="Map of visual connection paths between ten landmarks along the River Thames in London">
  <figcaption>Visual connections among ten landmarks along the River Thames, London. (a) Mean number of paths linking two landmarks through street view locations, per street segment. (b) Paths from the London Eye (left) and The Shard (right), with the strongest destinations labelled by connection strength. Basemap: © OpenStreetMap contributors.</figcaption>
</figure>

An earlier version is available on arXiv under the title *Image-based Visibility Analysis Replacing Line-of-Sight Simulation: An Urban Landmark Perspective*.
