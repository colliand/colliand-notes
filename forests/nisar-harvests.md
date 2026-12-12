---
title: Seeing Whatcom and Skagit harvests through the clouds
subtitle: NISAR radar from the AGU 2026 hackathon, checked against every harvest permit in both counties
date: 2026-12-11
thumbnail: img/nisar-example.png
description: NISAR's L-band radar caught every 2026 clearcut in 1,077 harvest polygons across Whatcom and Skagit counties, and the drop stops at the permit line. Its false alarms came from bare ground that changes with the seasons, and they turned up mistakes in my optical record. A second radar signal, coherence, rejects nearly all of them.
tags: [NISAR, radar, SAR, forest harvest, whatcom.land]
draft: false
kernelspec:
  name: python3
  display_name: Python 3
---

:::{note} Machine-drafted
Drafted with help from AI language models, working from my analysis code and its outputs. An exploration started at a
hackathon, not peer reviewed. The radar data are early releases (beta, provisional and validated) from a mission that
launched in 2025.
:::

On [whatcom.land](https://whatcom.land/harvests) I show every timber harvest permit in Whatcom County with a status:
has it been cut yet? That status comes from optical satellites (Landsat and the OPERA disturbance alerts made from
Landsat and Sentinel-2). Optical satellites cannot see through cloud, and here the clouds win from October to April.

NISAR is a radar satellite built by NASA and ISRO and launched in July 2025. Radar sees through cloud and works at
night. At the AGU 2026 earthaccess hackathon in San Francisco I asked whether NISAR agrees with my optical status, and
whether it could see a cut sooner. By the end of the day I had a hunch: where the radar said trees were gone, the
change often lined up with the edges of the permit polygons. This note checks that hunch on every harvest polygon in
Whatcom and Skagit counties.

:::{tip} In short
- NISAR caught **every 2026 clearcut** in a held-out test set: 9 of 9 in Whatcom, 21 of 21 in Skagit.
- The drop in radar **stops at the permit line**. It is clearest in late summer, about 3 dB inside the polygon
  against nothing just outside.
- Standing forest gives a steady radar signal all year. **Bare ground does not**: it is brighter when wet in winter and
  darker when dry in summer. That made false alarms, and half of the "standing" false alarms I checked had already
  been cut before 2024. My optical record had them wrong.
- A second radar signal, **coherence**, also steps at the permit line, and it throws out nearly all of those false
  alarms. It costs some real cuts, so for now radar flags and coherence confirms.
:::

```{code-cell} python
:tags: [remove-cell]
import pandas as pd
import matplotlib.pyplot as plt

D = "data/nisar"
auc = pd.read_csv(f"{D}/auc.csv")
val = pd.read_csv(f"{D}/validation.csv")
month = pd.read_csv(f"{D}/polygon_month.csv")
edge = pd.read_csv(f"{D}/edge_month.csv")
blind = pd.read_csv(f"{D}/blind_check.csv")

INK, MUTED = "#1f2a24", "#5b6760"
COL = {"cleared 2026": "#c0392b", "before": "#8e6bb8", "standing": "#16805f"}
plt.rcParams.update({"figure.dpi": 130, "axes.spines.top": False, "axes.spines.right": False,
                     "axes.edgecolor": MUTED, "axes.labelcolor": INK, "xtick.color": MUTED, "ytick.color": MUTED,
                     "font.size": 9})
```

## What NISAR measures

NISAR carries two radars. I used the NASA one, an L-band radar with a 24 cm wavelength. That is long enough to pass
through needles and small branches and bounce off the large branches and trunks. (The ISRO radar is S-band, about
10 cm, and sees more of the canopy top. Its data are distributed by ISRO and I have not used them.)

The radar sends a pulse polarized one way and listens for the echo. I used the **HV** channel: send horizontal, listen
for vertical. Trunks and branches scramble the polarization, so a forest sends back a strong HV echo. Cut the trees and
the HV echo falls. I measure the change in decibels (dB). A drop of 3 dB is half the echo.

The product is NASA's geocoded backscatter (GCOV), on a 10 m grid, in three releases: beta (October 2025 to January
2026, [doi:10.5067/NIL2GCOV-B1](https://doi.org/10.5067/NIL2GCOV-B1)), provisional (June to October 2026,
[doi:10.5067/NIL2GCOV-P1](https://doi.org/10.5067/NIL2GCOV-P1)) and validated (October to December 2026,
[doi:10.5067/NIL2GCOV-V1](https://doi.org/10.5067/NIL2GCOV-V1)). There are no passes between February and May 2026.
Four tracks cover the two counties. I read only the pixels inside and around each polygon, by range requests to the
NASA archive, so no 7 GB file was ever downloaded.

If you are new to NISAR, as I am, start with the [NISAR Cookbook](https://asfopensarlab.github.io/NISAR_Cookbook/)
from the Alaska Satellite Facility (Alex Lewandowski and Julia White). It shows how to find, load and plot GCOV data.

## How I tested it

1. Every harvest polygon on whatcom.land: 335 in Whatcom and 742 in Skagit, from the Washington DNR Forest Practices
   applications. A permit can have several polygons.
2. Before reading any radar I split the polygons in half at random. I tuned on one half and report the other.
3. The three releases disagree by about 1 dB on the same forest (beta lowest). I removed that offset per track using
   standing forest in the tuning half.
4. For each polygon I took the median of its first three passes on each track as a baseline, and called it cut when HV
   fell below a threshold on two passes in a row. The threshold is set by how much standing forest wobbles (2.5 dB in
   Whatcom, 2.1 dB in Skagit).
5. For the edge test I compared a band 0 to 30 m inside each polygon with a band 10 to 60 m outside it (leaving out any
   other harvest polygon).

## Does the radar agree with the optical status?

```{code-cell} python
:tags: [remove-input]
t = auc[auc.split == "test"].set_index("county")
show = pd.DataFrame({
    "cleared vs standing (AUC)": t.auc_cleared_vs_standing.round(2),
    "cut in 2026, caught": [f"{a} of {b}" for a, b in zip(t.flagged_2026, t.n_2026)],
})
v = val[(val.split == "test") & (val.status == "standing")].set_index("county")
show["standing, flagged"] = [f"{a} of {b}" for a, b in zip(v.radar_flagged, v.polygons)]
show.index = show.index.str.title()
show
```

The AUC is the chance that a cleared polygon shows a bigger drop than a standing one (1 is perfect, 0.5 is a coin).
It is 0.91 in both counties. Every polygon the optical record says was cut in 2026 was caught. The radar misses older
cuts, because a polygon that was bare before NISAR's first look in October 2025 has nothing left to lose.

## Does the drop stop at the permit line?

:::{figure} img/nisar-example.png
:label: fig-example
One 2026 clearcut on Washington DNR state trust land in Skagit County (three polygons of one permit, outlined in yellow).
Left and middle: Sentinel-2 before and after. Right: NISAR HV change from autumn 2025 to autumn 2026 (one track,
four passes each autumn), relative to the forest in the frame outside any filed harvest. Inside the polygons the echo
fell a median 2.6 dB. The other large red patches in the frame all lie inside other harvests filed with DNR. The dark
one at lower left still looks forested in mid-September, so I think it was cut later that autumn.
:::

Here is one example, picked from state land because it is typical rather than dramatic. The radar change fills the
permit polygons and stops at their edges. Across all the polygons, month by month:


```{code-cell} python
:tags: [remove-input]
fig, ax = plt.subplots(figsize=(7.5, 3.2))
for g in ["cleared 2026", "before", "standing"]:
    s = edge[edge.group == g]
    x = pd.PeriodIndex(s.month, freq="M").to_timestamp()
    ax.plot(x, s.edge_step_median, "o-", color=COL[g], label=g, ms=4)
ax.axhline(0, color=MUTED, lw=0.7)
ax.axvspan(pd.Timestamp("2026-01-20"), pd.Timestamp("2026-06-10"), color="#eeeeee", lw=0)
ax.text(pd.Timestamp("2026-03-30"), -1.4, "no passes", ha="center", color=MUTED, fontsize=8)
ax.set_ylabel("inside minus outside (dB)")
ax.legend(frameon=False, loc="lower left")
plt.show()
```

Median difference in HV change between the band just inside each polygon and the band just outside it, by month, both
counties together. For polygons cut in 2026 the inside falls about 3 dB below the outside by August. Standing polygons
stay at zero all year. Polygons that were already bare ("before") also step down in summer, which they should
not. The next section explains why.

So the hunch from the hackathon holds. The change stops at the permit line, and the forest just outside works as a
weather reference: rain and snow fall on both sides of the line. The step is smaller in December (about 1 dB). I come
back to why below.

## Where the false alarms came from

```{code-cell} python
:tags: [remove-input]
m = month.groupby(["group", "month"]).dhv_median.mean().reset_index()
fig, ax = plt.subplots(figsize=(7.5, 3.2))
for g in ["cleared 2026", "before", "standing"]:
    s = m[m.group == g]
    x = pd.PeriodIndex(s.month, freq="M").to_timestamp()
    ax.plot(x, s.dhv_median, "o-", color=COL[g], label=g, ms=4)
ax.axhline(0, color=MUTED, lw=0.7)
ax.axvspan(pd.Timestamp("2026-01-20"), pd.Timestamp("2026-06-10"), color="#eeeeee", lw=0)
ax.set_ylabel("HV change from baseline (dB)")
ax.legend(frameon=False, loc="lower left")
plt.show()
```

HV change inside each polygon against its own winter baseline, median by month (average of the two counties).
"before" means the optical record says the ground was already cleared under an earlier permit.

Ground that was already bare should not change. It does. It falls 1 to 2 dB from winter to summer and comes back by
December. Wet soil sends back more radar echo than dry soil, and my baseline was set in the wet months of the first
winter. Standing forest hardly moves. A forest canopy hides the soil.

The radar flagged many of these "before" polygons (11 of 14 in Whatcom, 24 of 29 in Skagit). To see what was going on
I made sheets of Sentinel-2 images (summer 2024, 2025 and 2026) for 36 polygons, with only a number on each. I wrote down
what I saw on each before opening the key.

```{code-cell} python
:tags: [remove-input]
b = blind.set_index("group")
b = b.loc[["before, flagged", "standing, flagged", "control: cleared 2026, flagged", "control: standing, quiet"]]
b.columns = [c.replace("before", "bare by 2024") for c in b.columns]
b
```

- The "before" polygons were bare in 2024, as the optical record says (9 of 10). Their radar flags were the seasons.
- Of 14 "standing" polygons the radar flagged, **7 were already bare in summer 2024**. The optical record had them
  as standing. The other 7 look like forest: true false alarms, mostly small polygons (under 5 acres, a few dozen
  pixels).
- None of the flagged polygons turned out to be a fresh cut that optical had missed.
- The controls came out as expected.

## A second signal: coherence

NISAR also delivers interferograms (the GUNW product): two passes over the same ground, 12 days apart. **Coherence**
says how alike the two passes look, from 0 (nothing in common) to 1 (identical). It is a different measurement from
the strength of the echo, so it is a fair second opinion. I used 136 pairs over the two counties. They come only in
HH (send and listen horizontal) on a 20 m grid, so the band just inside a polygon is about one and a half pixels wide.

The textbook says bare ground stays coherent and a forest, its branches moving, does not. That held in winter: bare
ground 0.57 to 0.70, standing forest 0.34 to 0.42. **By August it had flipped**: standing forest 0.71, cut ground
0.55. I don't know why yet. My guess is that dry bare ground sends back so little echo that noise wins. Either way
it is the same lesson as before: compare a season with the same season.

The permit line shows up again. In winter, older cuts sit 0.11 to 0.14 above the forest just outside; standing
polygons stay within 0.01 of zero all year. That is my hackathon hunch holding for a second, independent signal.

Then I asked coherence to check the radar flags. Coherence change is autumn 2026 against autumn 2025, and the rule is:
keep a flag only if coherence also rose by at least 0.14 (set on the tuning half). On the test half:

| test polygons | flagged by HV | HV and coherence |
|---|---|---|
| cut in 2026 | 30 of 30 | 16 of 30 |
| standing | 28 of 307 | 6 of 307 |
| cut in 2025 | 38 of 50 | 0 of 50 |
| cut before 2025 | 14 of 19 | 0 of 19 |

Coherence throws out every flag on ground that was already bare, the seasonal false alarms from above, and most of
the flags on standing forest. It is too strict on real cuts: it keeps only 16 of 30. A lower bar of 0.05 keeps 26 of
30 with 10 standing flagged, but I chose that bar after looking at the test half, so it needs a fresh check next
autumn.

## What I think this means

Comparing winter with summer was the wrong test for radar. Comparing a month with the same month a year earlier
fixes most of it. In December 2026 against December 2025, the "before" polygons sit at zero and the 2026 cuts still
show a step of about 1 dB at the permit line.

The seasonal swing is also useful on its own. Forest is flat through the year. Bare ground and young stands swing by a
few dB. That could check every status on whatcom.land without one clear day, and it would have caught the seven
polygons my optical record got wrong.

My working plan is a sequence of looks:

1. Once a year, a clear summer optical look sets each polygon's status.
2. The radar's seasonal swing checks it.
3. Every radar pass watches for a drop against the same month last year and against the forest just outside the
   polygon, with two tracks agreeing, and coherence confirms it.
4. A drop in the cloudy months marks a polygon as possibly cut, and the next clear optical look confirms it or not.

I have not yet tested whether radar sees a cut sooner than the optical alerts. That needs the alert dates and the
radar dates side by side for each polygon. That is the next experiment. Everything here is one year of data, with the
early beta release on one side of every comparison, so I will repeat it next autumn with validated data on both sides.

Is this a good way to use NISAR, or do you see problems?
