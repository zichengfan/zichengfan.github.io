---
title: 'Vision2Slope: estimating urban road slopes with street view imagery'
collection: publications
category: manuscripts
permalink: /publication/2026-04-vision2slope
date: 2026-04-16
venue: 'International Journal of Geographical Information Science'
excerpt: 'Estimating urban road slopes from street view imagery.'
citation: 'Chen, Y., <strong>Fan, Z.</strong>, Li, H., Zhao, W., Yang, X., Tang, G., Biljecki, F., 2026. Vision2Slope: estimating urban road slopes with street view imagery. International Journal of Geographical Information Science 40, 3955–3999.'
doi: '10.1080/13658816.2026.2656269'
bibtexurl: '/files/bib/chen_vision2slope_2026.bib'
thumbnail: '/images/publications/vision2slope.jpg'
---

<figure class="figure figure--medium">
  <img src="{{ "/images/publications/vision2slope.jpg" | relative_url }}" alt="Workflow of Vision2Slope: data collection, image deskewing and two-level road slope estimation">
  <figcaption>The Vision2Slope workflow, from street view imagery to road slope estimates</figcaption>
</figure>

Road slopes shape mobility patterns and drive the reliability of urban simulations. Yet in most cities, road-level slope information remains scarce. We introduce Vision2Slope, a framework that leverages panoramic street view imagery to estimate road slopes using computer vision techniques. The workflow consists of three steps: (i) projecting panoramic images into road-aligned views; (ii) semantic-prompted image deskewing to correct geometric distortion induced by camera orientation; and (iii) a two-level slope estimation strategy that extracts point- and segment-level slope and relief characteristics from road-edge geometry and iterative regression to reduce outliers. Using Google Street View images from San Francisco and New York City, the framework estimates slopes for over 60,000 locations and 17,000 street segments. Point- and segment-level MAEs are 0.81°/0.57° and 0.72°/0.78°, respectively, with segment relief errors of 1.70 and 1.66 m. Conditional bias analysis reveals the influence of street-level environmental features on estimation accuracy. The proposed framework significantly outperforms the omnipresent 30 m digital elevation models and maintains robustness under simulated changes in camera orientation and imaging conditions. As an open and scalable workflow, Vision2Slope emphasizes the potential of street view imagery for cost-effective, detailed urban road slope mapping, enriching foundational data for vertical-aware urban analytics.
