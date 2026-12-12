---
title: How much of the Skagit and Nooksack floodplains went under water in December 2025?
subtitle: Two radar satellites, one storm, and a rule that did not travel
date: 2026-12-11
draft: false
thumbnail: img/flood2025-timeline.png
description: Both rivers crested at major flood stage on 11 and 12 December 2025, under cloud. No satellite passed at the crest. Radar from Sentinel-1 and NASA's new NISAR saw 1,000 to 3,300 acres of open water in each floodplain over the next days, and about 1,000 acres still standing two weeks later.
tags: [NISAR, Sentinel-1, radar, floods, Skagit, Nooksack, whatcom.land]
---

:::{note} Machine-drafted
Drafted with help from AI language models, working from my analysis code and its outputs. First results, not peer
reviewed. The NISAR data are an early (beta) release.
:::

Between 6 and 12 December 2025, 11 to 18 inches of rain fell at the snow stations in the mountains above both rivers,
with little snowmelt. The Nooksack crested at **major** flood stage at North Cedarville at 2:30 am on 11 December, and
at moderate stage at Ferndale that evening. The Skagit crested at major stage near Mount Vernon just after midnight on
12 December, at 37.7 ft. Both rivers rose again around 16 and 17
December. The [Floods tab on whatcom.land](https://whatcom.land/floods) has the gauge record.

I wanted to know how much land went under water. In 2021 I [mapped the Nooksack flood](nooksack-flood-2021.md) from one
Sentinel-1 radar pass. This time there were two radar satellites: Sentinel-1 and NISAR, the new radar satellite built by NASA and ISRO.

:::{tip} In short
- Cloud hid nearly all the ground in every optical satellite image from 8 to 24 December. No satellite of any kind passed at either crest.
- NASA's surface-water product from Sentinel-1 finds about **1,800 acres** of new open water in the Skagit valley and
  **1,300** in the Nooksack valley on the evening of 10 December, a day or so before the crests.
- NISAR on 15 December and Sentinel-1 on 16 December, between the two rises, each see **1,000 to 3,300 acres** in each
  valley. Where they disagree, the passes are a day apart on a rising river.
- About **1,000 acres** in each valley were still open water on 27 and 28 December, with both rivers back in their
  banks. Both radars agree on that. It is mostly cropland and pasture.
- The rule I used for 2021 found almost nothing this time. The rule was too strict, not the radar.
:::

## The rivers

:::{figure} img/flood2025-timeline.png
:label: fig-timeline
:alt: Two panels of river height through December 2025, Skagit above and Nooksack below. Each rises above minor flood stage on 11 and 12 December, falls, and rises a little again around 16 and 17 December. Vertical lines mark radar passes: solid teal for NISAR, dotted purple for Sentinel-1.
River height at four USGS gauges, in feet above minor flood stage. Solid teal lines are NISAR passes, dotted purple
lines Sentinel-1 passes. Times are Pacific Standard Time.
:::

The radars pass at fixed times, not when the river peaks. The closest look to a crest was Sentinel-1 at 5:54 pm on
10 December, about 9 hours before the Nooksack crested at North Cedarville and 30 hours before the Skagit crested at
Mount Vernon. The best NISAR look was at 7:18 pm on 15 December, almost four days after the crests, as the rivers
started their second rise. Sentinel-1 came again 22 hours later, at 5:53 pm on 16 December. By then the Skagit at
Mount Vernon had risen 2.6 ft, to moderate flood stage.

## Why radar?

Radar sends its own pulse and sees through cloud, day or night. Calm open water acts like a mirror: it bounces the pulse
away, so it looks **dark**. Fields scatter some of the pulse back and look grey. A field that was grey on every pass
before the flood and is black on the flood pass has most likely gone under water.

The two radars use different wavelengths. Sentinel-1 is C-band, about 6 cm. NISAR's NASA radar is L-band, about
24 cm. Wind on the water, or stubble poking through shallow water, roughens the surface. A short wave notices that
roughness more than a long one.

## What did NISAR see?

Here is part of the Skagit valley, north at the top. The river runs between its levees (yellow).

:::{figure} img/flood2025-map_skagit.png
:label: fig-skagit
:alt: Three radar images of the Skagit valley. Top: normal, from four autumn passes. Middle: 15 December 2025, with large new dark areas east of the levees. Bottom: the same image with the new open water in teal.
Top: "normal", the middle value of four NISAR passes from 28 October to 3 December. Middle: 15 December at 7:18 pm.
Bottom: new open water (teal): dark on 15 December and at least 3 dB darker than normal. Grey scale from −25 dB
(black) to 0 dB (white).
:::

The same tests as in 2021 turn dark pixels into floodwater. The pixel must be darker than normal by at least 3 dB. It
must not be dark before the flood or in the long-term water record, which rules out lakes and ponds. It must be less
than 10 m above the nearest stream, which rules out hillsides in radar shadow. Patches smaller than half a hectare are
dropped as speckle.

## Two radars, one flood

How dark counts as water? In 2021 I used −18 dB for Sentinel-1. This time that rule found **106 acres** in the Skagit
valley on 16 December and **none** in the Nooksack valley. NASA's own surface-water product (OPERA DSWx), made from
the same Sentinel-1 pass, finds **2,336** and **1,214** acres. So the 2021 rule was too strict for this flood.

The fields NISAR saw as water had darkened in Sentinel-1 too, by about 5 dB, but only to about −14 dB. They were
darker, not black. Wind or stubble in shallow water is the likely reason, and it hurts the shorter wave more.

So I set each radar's threshold the same way: at the darkness that only 1 in 100 dry-field pixels reaches before the
flood. That is −17 dB for NISAR and −13.5 dB for Sentinel-1. Then between 57 and 67% of NISAR's water is Sentinel-1
water too, within 20 m.

:::{figure} img/flood2025-compare_skagit.png
:label: fig-compare-skagit
:alt: Map of the Skagit valley with new open water from NISAR on 15 December in teal, from Sentinel-1 on 16 December in purple, and both in dark blue, over pale grey low ground. Below, a bar chart of acres of new open water by pass.
Skagit. Top: new open water from NISAR (15 December, teal), Sentinel-1 (16 December, purple) and both (dark blue),
each at its own 1-in-100 threshold. Pale grey is ground less than 10 m above a stream. Bottom: acres in the whole
valley box, by pass.
:::

The big purple sheet east of the river, outside the levees, is the main disagreement. Sentinel-1 saw it as water on
16 December. NISAR saw it darken by about 3 dB the evening before, but not to black. The river was 2.6 ft lower when
NISAR passed. The water may still have been spreading, or L-band may see it differently, or both. These two passes
cannot tell them apart.

:::{figure} img/flood2025-compare_nooksack.png
:label: fig-compare-nooksack
:alt: Map of the Nooksack valley with scattered patches of new open water from NISAR and Sentinel-1, mostly overlapping, and a bar chart of acres by pass.
Nooksack, the same comparison. The two radars mostly see the same patches.
:::

## How long did the water stay?

Two weeks after the crests, with both rivers back below flood stage, both radars still saw water in the fields:

| | Skagit valley | Nooksack valley |
|---|---|---|
| NISAR, 27 Dec, 7:18 pm | 1,167 acres | 1,047 acres |
| Sentinel-1, 28 Dec, 5:53 pm | 902 acres | 751 acres |

Between 50 and 69% of one radar's water is the other's too.

Most of it is cropland (55 to 67%) and pasture (29 to 42%). This is water ponded on the fields after the river went
down. Farmers on these floodplains will not be surprised, but it is the part of the flood that the gauges do not show.

## Is it believable?

There is no official map of the flooded area. I tried three checks.

- **NASA's product.** OPERA DSWx, made independently from the Sentinel-1 data, gives acres in the same range as my
  estimates.
- **Flood zones.** In the Nooksack valley, 85 to 96% of every water layer lies inside FEMA's mapped flood zones, though
  those zones cover only 23% of the low ground. FEMA has no digital flood zones for this part of the Skagit valley, so
  there I can only show the levees.
- **A gap in the cloud.** On 22 December, Sentinel-2 saw through to 13% of the Skagit fields. Of the clear fields the
  radar did not call water, 6% looked wet. Of the clear fields NISAR called water on 15 December, 44% still looked wet
  a week later. For NISAR on 27 December the figure is 63%, and for Sentinel-1 on 28 December, 80%. That is support, six
  days off. In the Nooksack valley the clouds never opened.

## What did NISAR add?

Not a different flood. Once the darkness tests are matched, NISAR and Sentinel-1 see much the same water. NISAR added a
look a day earlier on the Skagit, water that Sentinel-1 saw only as dark grey, and a second sensor agreeing that the
water stood for two weeks.

I also looked for flooded forest. Long radar waves reach the ground under trees, and standing water under a canopy can
send a strong echo back. I found nothing above the noise. In this early NISAR release the darkest pixels also level off
at a floor of about −16 to −21 dB. Calm water cannot look any darker than that floor, which makes water harder to tell
apart from fields. Later releases should do better.

## What don't I know?

- How much water there was at the crests. No radar passed then.
- How much was in the towns and under trees. Neither radar sees water among buildings, and I found no flooded-forest
  signal.
- Why the Sentinel-1 pass of 10 December, the closest to the crests, is missing from the archive I use for Sentinel-1
  images. NASA's water product has it, so the numbers for that evening come from NASA's product alone.
- Why NISAR finds 434 acres of "new water" on a dry pass in early November in the Skagit valley. It may be real ponding
  after early-November rain, or the noise floor.

## What did I get wrong?

If you were on the Skagit or Nooksack flats in December 2025, I would like to know what this misses. This is not FEMA's
or the county's map, and it is not for decisions about a property. It is an estimate of open floodwater visible to radar
at the moment each satellite passed.

## Sources

- NISAR L2 geocoded backscatter (GCOV), beta release, NASA/JPL and ISRO,
  [doi:10.5067/NIL2GCOV-B1](https://doi.org/10.5067/NIL2GCOV-B1). New to NISAR? The
  [NISAR Cookbook](https://asfopensarlab.github.io/NISAR_Cookbook/) from the Alaska Satellite Facility is a good start.
- Sentinel-1 radiometric terrain corrected backscatter (contains modified Copernicus Sentinel data, 2025; terrain
  correction by Catalyst), via Microsoft Planetary Computer, CC BY 4.0.
- OPERA Dynamic Surface Water Extent from Sentinel-1 (DSWx-S1), NASA/JPL, via NASA Earthdata.
- Height above nearest drainage: ASF GLO-30 HAND, from the Copernicus DEM GLO-30.
- Permanent water: Global Surface Water, EC Joint Research Centre [@pekelHighresolutionMappingGlobal2016].
- Flood zones: FEMA National Flood Hazard Layer. Levees, gauges and flood history: [whatcom.land](https://whatcom.land/floods).
- River height: USGS gauges, 15-minute data.
- Optical check: Sentinel-2 (contains modified Copernicus Sentinel data, 2025).
