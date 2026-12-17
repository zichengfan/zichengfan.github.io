---
title: 'Coverage and bias of street view imagery in mapping the urban environment'
collection: publications
category: manuscripts
permalink: /publication/2025-01-svi-coverage
date: 2025-01-23
venue: 'Computers, Environment and Urban Systems'
excerpt: 'Frequency and completeness of SVI coverage on building facades.'
citation: '<strong>Fan, Z.</strong>, Feng, C.-C., Biljecki, F., 2025. Coverage and bias of street view imagery in mapping the urban environment. Computers, Environment and Urban Systems 117, 102253.'
doi: '10.1016/j.compenvurbsys.2025.102253'
paperurl: '/files/paper2.pdf'
bibtexurl: '/files/bib/fan_coverage_2025.bib'
thumbnail: '/images/publications/svi_coverage_updated.jpeg'
---

<figure class="figure">
  <img src="{{ "/images/publications/svi_coverage_updated.jpeg" | relative_url }}" alt="Overview of the study on coverage and bias of street view imagery">
</figure>

Street View Imagery (SVI) has emerged as a valuable data form in urban studies, enabling new ways to map and sense urban environments. However, fundamental concerns regarding the representativeness, quality, and reliability of SVI remain underexplored, e.g. to what extent can cities be captured by such data and do data gaps result in bias. This research, positioned at the intersection of spatial data quality and urban analytics, addresses these concerns by proposing a novel and effective method to estimate SVI's element-level coverage in the urban environment. The method integrates the positional relationships between SVI and target elements, as well as the impact of physical obstructions. Expanding the domain of data quality to SVI, we introduce an indicator system that evaluates the extent of coverage, focusing on the completeness and frequency dimensions. Taking London as a case study, three experiments are conducted to identify potential biases in SVI's ability to cover and represent urban environmental elements, using building facades as an example. It is found that despite their high availability along urban road networks, Google Street View covers only 62.4 % of buildings in the case study area. The average facade coverage per building is 12.4 %. SVI tends to over-represent non-residential buildings, thus possibly resulting in biased analyses, and its coverage of environmental elements is position-dependent. The research also highlights the variability of SVI coverage under different data acquisition practices and proposes an optimal sampling interval range of 50–60 m for SVI collection. The findings suggest that while SVI offers valuable insights, it is no panacea – its application in urban research requires careful consideration of data coverage and element-level representativeness to ensure reliable results.

{% include demo-embed.html src="/demos/svi-coverage/" title="Interactive sketch of street view coverage on building facades" height=560 caption="Interactive sketch of the coverage method on an illustrative street. Move the slider to change the sampling interval between panoramas" %}
