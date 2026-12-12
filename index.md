---
title: Notes
description: Quick experiments and first results by Jim Colliander, as notebooks that rebuild their figures from public data.
---

These are notes on questions I am curious about: quick experiments, first results, not papers. Many are notebooks,
so the numbers and figures can be rebuilt from public data. I would like to hear about what I got wrong.

:::{note} Machine-drafted
I draft these notes with help from AI language models, working from analysis code in public repositories.
:::

<!-- BEGIN cards (scripts/build_index.py) -->
## Floods

::::{grid} 1 2 2 3
:::{card} How much of the Skagit and Nooksack floodplains went under water in December 2025?
:link: floods/skagit-nooksack-flood-2025.md
:header: 2026-12-11
:footer: NISAR · Sentinel-1 · radar · floods · Skagit · Nooksack · whatcom.land
![](floods/img/flood2025-timeline.png)
Two radar satellites, one storm, and a rule that did not travel
:::
:::{card} How much of Whatcom was under water on 16 November 2021?
:link: floods/nooksack-flood-2021.md
:header: 2026-10-23
:footer: Sentinel-1 · radar · floods · Nooksack · whatcom.land
![](floods/img/share-nooksack-2021.jpg)
Mapping a flood from radar, through the clouds
:::
::::

## Forests

::::{grid} 1 2 2 3
:::{card} Seeing Whatcom and Skagit harvests through the clouds
:link: forests/nisar-harvests.md
:header: 2026-12-11
:footer: NISAR · radar · SAR · forest harvest · whatcom.land
![](forests/img/nisar-example.png)
NISAR radar from the AGU 2026 hackathon, checked against every harvest permit in both counties
:::
::::

## Law

::::{grid} 1 2 2 3
:::{card} Climate risk scores in court
:link: law/climate-risk-scores-in-court.md
:header: 2026-11-18
:footer: law · climate-risk · flood · data-products
A running record of the lawsuits over First Street's property-level risk scores
:::
::::

## Wildlife

::::{grid} 1 2 2 3
:::{card} Wildlife by month in Whatcom County
:link: wildlife/whatcom-wildlife-by-month.md
:header: 2026-11-17
:footer: wildlife · salmon · eBird · iNaturalist · Nooksack · whatcom.land
![](wildlife/img/share-wildlife.png)
How the data behind whatcom.land's Wildlife page was put together, from sightings, bird checklists and a salmon calendar
:::
::::

## Energy

::::{grid} 1 2 2 3
:::{card} Grant County's load and the Columbia
:link: energy/mid-columbia-load-2026-11-04.md
:header: 2026-11-04
:footer: energy · hydropower · Columbia River · data centers · EIA-930
![](energy/img/share-grant-2026-11-04.jpg)
Grant PUD's load has grown enough since 2019 that an ordinary autumn now needs more power than its own dams make
:::
::::

## Glaciers

::::{grid} 1 2 2 3
:::{card} Mount Baker, 42 summers
:link: glaciers/baker-years.md
:header: 2026-10-24
:footer: Landsat · deck.gl-raster · Mount Baker · whatcom.land
![](glaciers/img/baker-years.jpg)
One Landsat image a late summer since 1984, played in your browser
:::
:::{card} What is happening to Mount Baker's glaciers?
:link: glaciers/mount-baker.md
:header: 2026-10-23
:footer: Sentinel-2 · Landsat · Mount Baker · whatcom.land
![](glaciers/img/share-baker.jpg)
Maps from 1975 and 2015, and satellite images every late summer since
:::
:::{card} Mount Baker's bright ice, computed in your browser
:link: glaciers/baker-bright-ice.md
:header: 2026-10-22
:footer: Sentinel-2 · deck.gl-raster · Mount Baker · cloud-native
![](glaciers/img/baker-s2.jpg)
An experiment with deck.gl-raster and Sentinel-2
:::
:::{card} What is happening to Mount Hood's glaciers?
:link: glaciers/mount-hood.md
:header: 2026-10-21
:footer: Landsat · Mount Hood · Oregon
![](glaciers/img/share-hood-3d.jpg)
Satellite images from 2013 to 2026, checked against maps made on the ground
:::
::::

## Fires

::::{grid} 1 2 2 3
:::{card} How badly did the Perry fire burn?
:link: fires/perry-severity.md
:header: 2026-10-22
:footer: Sentinel-2 · burn severity · North Cascades · whatcom.land
![](fires/img/share-perry.jpg)
Four satellite maps of one fire in the North Cascades, and what they teach my own method
:::
::::
<!-- END cards -->

Related: [whatcom.land](https://whatcom.land/glaciers) maps Mount Baker's glaciers in 1974–75, 2015 and 2025.
