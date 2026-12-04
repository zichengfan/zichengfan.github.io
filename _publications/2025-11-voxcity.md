---
title: 'VoxCity: A seamless framework for open geospatial data integration, grid-based semantic 3D city model generation, and urban environment simulation'
collection: publications
category: manuscripts
permalink: /publication/2025-11-voxcity
date: 2026-01-01
venue: 'Computers, Environment and Urban Systems'
excerpt: 'A Python package for 3D city model generation and environment simulations worldwide.'
citation: 'Fujiwara, K., Tsurumi, R., Kiyono, T., <strong>Fan, Z.</strong>, Liang, X., Lei, B., Yap, W., Ito, K., Biljecki, F., 2026. VoxCity: A seamless framework for open geospatial data integration, grid-based semantic 3D city model generation, and urban environment simulation. Computers, Environment and Urban Systems 123, 102366.'
doi: '10.1016/j.compenvurbsys.2025.102366'
paperurl: '/files/paper4.pdf'
codeurl: 'https://github.com/kunifujiwara/VoxCity'
bibtexurl: '/files/bib/fujiwara_voxcity_2026.bib'
thumbnail: '/images/publications/voxcity.jpg'
---

<img src="{{ "/images/publications/voxcity_large.jpg" | relative_url }}" alt="" style="width: 90%; max-width: 100%; height: auto;">

Three-dimensional urban environment simulation is a powerful tool for informed urban planning. However, the intensive manual effort required to prepare input 3D city models has hindered its widespread adoption. To address this challenge, we present VoxCity, an open-source Python package that provides a one-stop solution for grid-based 3D city model generation and urban environment simulation for cities worldwide. VoxCity’s ‘generator’ subpackage automatically downloads building heights, tree canopy heights, land cover, and terrain elevation within a specified target area, and voxelizes buildings, trees, land cover, and terrain to generate an integrated voxel city model. The ‘simulator’ subpackage enables users to conduct environmental simulations, including solar radiation and view index analyses. Users can export the generated models using several file formats compatible with external software, such as ENVI-met (INX), Blender, and Rhino (OBJ). We generated 3D city models for eight global cities, and demonstrated the calculation of solar irradiance, sky view index, and green view index. We also showcased microclimate simulation and 3D rendering visualization through ENVI-met and Rhino, respectively, through the file export function. Additionally, we reviewed openly available geospatial data to create guidelines to help users choose appropriate data sources depending on their target areas and purposes. VoxCity can significantly reduce the effort and time required for 3D city model preparation and promote the utilization of urban environment simulations. This contributes to more informed urban and architectural design that considers environmental impacts, and in turn, fosters sustainable and livable cities. VoxCity is released openly at https://github.com/kunifujiwara/VoxCity.
