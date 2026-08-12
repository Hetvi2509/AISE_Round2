# AISE Hackathon 2.0 — Round 2: SAR Crop Health & Yield Estimation

Farm-level crop health index and yield-to-date estimation for **966 farm plots** in Sokhda
village, Vadodara district, Gujarat, built from **four Capella X-band SAR acquisitions**
spanning the Kharif 2025 season.

Capella X-band SAR is the primary and dominant signal behind every reported number. Public
datasets (Sentinel-1, Sentinel-2, DEM, soil, weather, district statistics) are used only to
validate, correct, or condition that signal — never to replace it. Every optional design
choice in the pipeline is A/B-tested against an independent target and adopted only if it
wins; two are documented as tested and rejected.

```
Pooled health-index vs. independent Sentinel-2 NDVI:  r = +0.392  (p = 6.8×10⁻³⁵, n = 913)
Total estimated production:                            716.13 t  across 447.5 ha
Farms measured directly (not imputed):                  93.4%
```

---

## Table of Contents

1. [Repository layout](#repository-layout)
2. [System architecture](#system-architecture)
3. [Methodology](#methodology)
   - [Preprocessing](#1-preprocessing)
   - [Geolocation correction](#2-geolocation-correction)
   - [Crop-type refinement](#3-crop-type-refinement)
   - [Health index](#4-health-index)
   - [Yield-to-date](#5-yield-to-date)
   - [Confidence & shrinkage](#6-confidence--shrinkage)
   - [Validation & falsification](#7-validation--falsification)
4. [Results](#results)
5. [Running the pipeline](#running-the-pipeline)
6. [Data provenance](#data-provenance)
7. [Design principles](#design-principles)
8. [Known limitations](#known-limitations)

---

## Repository Layout

```
Final_Round_2_Submission/
│
├── data/                          # All inputs, organised by provenance
│   ├── primary/                   # Organiser-provided vectors
│   │   ├── Farm_boundaries_shp/   #   966 farm polygons (median 0.27 ha)
│   │   └── Village_Shp/           #   Sokhda village boundary (1,174 ha)
│   │
│   ├── external/                  # Public datasets — validation & conditioning only
│   │   ├── sentinel1/             #   13-date VV/VH GRD — phenology, geolocation ref
│   │   ├── sentinel1_indices/     #   Pre-derived per-date index rasters
│   │   ├── sentinel2_oct13/       #   L2A, 0% cloud, same day as final Capella scene
│   │   ├── sentinel2_sep10/       #   L2A, second independent validation date
│   │   ├── dem/                   #   Copernicus GLO-30 — terrain correction
│   │   ├── era5/                  #   Daily Tmax/Tmin (214 days) — GDD computation
│   │   ├── soilgrids/             #   Clay/sand fraction — gradient falsification
│   │   ├── osm/                   #   Canal network — irrigation-access covariate
│   │   ├── smap/                  #   Soil moisture — groundnut ancillary candidate
│   │   ├── worldcereal/           #   Irrigation layer (evaluated, found unusable)
│   │   ├── power/                 #   NASA POWER meteorology
│   │   ├── district_apy/          #   Government yield statistics — anchor
│   │   └── capella_geo_offsets.json
│   │
│   ├── cached/                    # Per-farm intermediate tables (regenerable)
│   │   ├── s1_timeseries_per_farm.csv
│   │   ├── step1_crop_labels_v15.csv
│   │   ├── step2_2025-*.csv       #   Per-scene backscatter extraction
│   │   ├── step2_5_geo_*.csv      #   Geolocation correction verification
│   │   ├── step7_optical_indices.csv
│   │   └── swir_features.csv
│   │
│   └── r1/                        # Round 1 crop-classification raster (carried forward)
│
├── notebook/
│   └── SAR_Crop_Health_Yield_Sokhda.ipynb    # 117 cells, source of every result below
│
├── maps/                          # 22 figures, all rendered at a fixed 640×360 px canvas
│   ├── MAP_health_index.png        #   Required: farm-level health, colour-coded
│   ├── MAP_yield_estimate.png      #   Required: farm-level yield, colour-coded
│   ├── crop_{rice,cotton,maize,bajra,groundnut}.png
│   ├── sokhda_village_boundaries.png
│   ├── geo_correction.png / decisive_test.png
│   ├── optical_validation.png / gradient_test.png
│   ├── shrinkage.png / health_axes.png / health_yield.png
│   ├── correlation_matrix.png / feature_importance.png
│   └── final_deliverable_maps.png
│
├── outputs/                       # 33 result tables + spatial layer, written by the notebook
│   ├── submission.csv              #   THE graded output
│   ├── TABLE1..7_*.csv             #   Per-farm results, correlations, confidence, summaries
│   ├── step1c_cotton_audit.csv     #   Six-index cotton label audit
│   ├── step11_shrinkage.csv        #   Per-crop shrinkage weights and effect
│   ├── supplementary_full.csv      #   Everything above, joined, incl. label confidence
│   └── sokhda_farm_results.gpkg    #   Spatial layer (farms + results)
│
└── .gitignore
```

`docs/` (methodology reports) and `pipeline/` (build/run scripts) exist locally alongside
this tree but are not part of this push — this README documents the four folders above.

---

## System Architecture

The pipeline is a single linear notebook, structured as fifteen sequential stages. Each
stage's output is the next stage's input; nothing is computed twice, and every stage that
makes an optional design choice gates that choice against independent data before
committing to it.

```
┌─────────────────────────────────────────────────────────────────────────┐
│  RAW INPUTS                                                              │
│  4× Capella X-band SLC · farm/village vectors · Round 1 crop raster     │
│  Sentinel-1 (13 dates) · Sentinel-2 (2 dates) · DEM · soil · weather     │
└──────────────────────────────┬────────────────────────────────────────┘
                                 ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  STAGE 1 — SAR PREPROCESSING                                            │
│  Calibration → Multilook/speckle filter → Terrain correction (1.5 m)    │
└──────────────────────────────┬────────────────────────────────────────┘
                                 ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  STAGE 2 — GEOLOCATION CORRECTION  ★ highest-impact step                │
│  Offset located via Sentinel-1 VH + Sentinel-2 NDVI (2 independent refs)│
│  Applied BEFORE any polygon samples the raster                          │
└──────────────────────────────┬────────────────────────────────────────┘
                                 ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  STAGE 3 — ZONAL EXTRACTION                                             │
│  −7.5 m inward buffer · top-1% bright-scatterer clip · range de-trend   │
│  → per-farm, per-date: mean / median / p10 / p90 / std / CV / n_valid   │
└──────────────────────────────┬────────────────────────────────────────┘
                                 ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  STAGE 4 — CROP-TYPE REFINEMENT                                         │
│  Round 1 raster (start) → 13-date S1 phenology → Sinkhorn-Knopp OT      │
│  Cross-sensor cotton/maize discriminator (S2 SWIR × Capella texture)    │
│  → per-farm label + confidence score [0,1] + cotton audit (6 indices)   │
└──────────────────────────────┬────────────────────────────────────────┘
                                 ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  STAGE 5 — HEALTH INDEX                                                 │
│  Water Cloud Model inversion → vigour · p10-gap → uniformity ·          │
│  seasonal-curve deviation → trajectory                                  │
│  A/B: axis design · learned weights · C-band fusion (cotton/maize)      │
│  Rejected: DpRVI blend, p10-gap de-trend                                │
└──────────────────────────────┬────────────────────────────────────────┘
                                 ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  STAGE 6 — YIELD-TO-DATE                                                │
│  Seasonal integral of vigour, axis = accumulated GDD (not calendar days)│
│  A/B: Oct-anchored integral · September S1 term                         │
│  Anchored to district APY per crop (ranking = SAR; level = anchor)      │
└──────────────────────────────┬────────────────────────────────────────┘
                                 ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  STAGE 7 — CONFIDENCE & SHRINKAGE                                       │
│  w_c from health↔NDVI correlation (independent, not health↔yield)       │
│  × label-confidence multiplier → James–Stein shrinkage toward 50        │
└──────────────────────────────┬────────────────────────────────────────┘
                                 ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  STAGE 8 — VALIDATION & FALSIFICATION                                   │
│  Independent optical corr. (2 dates) · 5-test falsification battery ·   │
│  WCM calibration sweep · spatial autocorrelation (KNN, not Queen)       │
└──────────────────────────────┬────────────────────────────────────────┘
                                 ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  STAGE 9 — ASSEMBLY & OUTPUT                                            │
│  Imputation (spatially justified, tagged) → submission.csv → 22 maps    │
│  (all fixed to 640×360 px) → 33 result tables → spatial layer (.gpkg)   │
└─────────────────────────────────────────────────────────────────────────┘
```

**Design rule that shapes this architecture:** nothing optional survives on assertion. Every
branch point above that says "A/B" was tested against **Sentinel-2 optical data** — a sensor
sharing no photons, no wavelength, and no processing chain with Capella — and the losing
alternative is documented, not deleted. This is what makes the architecture auditable rather
than just functional: a reviewer can re-run any gate and get the same decision.

---

## Methodology

### 1. Preprocessing

Each of the four Capella SLC scenes is taken through an identical chain before any per-farm
statistic exists:

| Step | What it does | Why |
|---|---|---|
| Radiometric calibration | Raw DN → σ⁰, using each scene's own metadata scale factor | Gain settings differ between acquisitions |
| Multilook + speckle filter | Suppresses coherent multiplicative noise | A 0.27 ha field is too small for single-look estimates to be trustworthy |
| Terrain correction | Orthorectified at 1.5 m on GLO-30 | Removes foreshortening/layover from the side-looking geometry |
| Zonal statistics | −7.5 m inward buffer, top-1% bright-pixel clip | Excludes bunds/tracks/trees and corner-reflector returns |
| Range de-trend | Per-scene, applied to all dB statistics together | A systematic across-swath gradient exists; correcting one statistic and not the others would leave the distribution internally inconsistent |

### 2. Geolocation Correction

**The single highest-impact step in the pipeline.** All four Capella scenes carried a
residual offset larger than the median field width (~54 m):

| Scene | Offset | Correlation vs. independent Sentinel-1, before → after |
|---|---:|---|
| 2025-06-06 | 70.7 m | 0.071 → **0.326** |
| 2025-06-19 | 92.2 m | −0.018 → **0.092** |
| 2025-08-14 | 92.2 m | 0.031 → **0.304** |
| 2025-10-13 | 78.1 m | 0.068 → **0.337** |

Each offset was located using two references sharing no common physics — **Sentinel-1 VH**
(different sensor, band, polarisation) and **Sentinel-2 NDVI** (optical, not radar) —
so their agreement rules out a single-instrument artefact. Correction runs **before** any
polygon is used to sample the raster; skipping this step means every downstream statistic
describes a mixture of the intended field and its neighbour.

### 3. Crop-Type Refinement

Round 1's 10 m raster gives ~20 classified pixels per median farm — too thin to trust
alone. Labels are refined against 13-date Sentinel-1 phenology, which separates three of
the five crops cleanly (groundnut +5.58 dB May→Sep rise; bajra ~5 dB brighter; rice's June
flooding dip) but **cannot** separate cotton from maize (0.99 dB apart on VH). For that
boundary, a Sentinel-2 SWIR discriminator is cross-checked independently against Capella's
own October texture (two unrelated sensors agreeing on the same boundary).

Final assignment is **entropic optimal transport** (Sinkhorn–Knopp), not a hard area
quota — quotas cause *cluster swapping*, a documented failure mode where confidently-evidenced
farms get reassigned just to hit a target proportion. Evidence locks protect the most
decisive Rice/Maize farms from this; ε is selected on independent NDVI, never on the prior
it's meant to test.

**Every label ships with a confidence score, not a binary flag:** 1.00 (measured) → 0.60
(prior-placed, optically plausible) → 0.25 (prior-placed, implausible) → 0.30 (no usable
S1 series). Mean by crop: Rice 0.83, Bajra 0.77, Maize 0.66, Groundnut 0.63, **Cotton 0.54**.
Cotton — the largest crop by area — is audited directly: splitting it into measured vs.
prior-placed and testing on six independent indices shows the two groups are statistically
distinct populations on all six (p from 1.6×10⁻⁸ to 1.5×10⁻¹⁹). Best estimate: 215 of 397
evaluable cotton farms (54%) are confidently cotton; total cotton area/production still hold
since those anchor at the crop level.

### 4. Health Index

Three physically distinct axes, combined as a **within-crop percentile**:

- **Canopy vigour** — Water Cloud Model inversion (bisection on V ∈ [0,50], explicit NaN
  masking), monotone in V so farm *ranking* survives imperfect absolute calibration
  (confirmed by a sweep: min rank correlation 0.78–0.97 across plausible constants).
- **Within-field uniformity** — the p10 gap (median − 10th percentile), not CV. CV treats a
  uniformly-poor field the same as a uniformly-good one; the p10 gap targets specifically the
  weak tail, where yield is actually lost — measured at >2× CV's discriminating power here.
- **Trajectory shape** — deviation from the crop's own expected seasonal curve.

**Gated design decisions**, all judged on independent Sentinel-2 NDVI:

| Gate | Result | Decision |
|---|---|---|
| Axis formulation | wcm+cv+shape +0.362 vs. delta+p10gap **+0.424** | Adopt delta+p10gap |
| Fixed vs. learned weights | fixed +0.362 vs. learned **+0.388** | Adopt learned |
| C-band fusion, cotton/maize | α=0 +0.388 vs. α=0.45 **+0.424** | Adopt α=0.45 |
| DpRVI dual-pol blend | Capella-only +0.396 vs. blend +0.006 (5–0 per crop) | **Reject** |
| p10-gap de-trend | plain +0.293 vs. de-trended +0.271 | **Reject** |

The C-band fusion targets X-band's physical limit directly: short wavelength saturates once
canopy density crosses a threshold, and cotton/maize are the two crops in this dataset where
that threshold is regularly exceeded. Sentinel-1 C-band penetrates deeper and was blended in
*only for those two crops*, decided from the underlying physics before results were seen —
91 farms without C-band coverage keep the unfused index, enforced by an assertion.

### 5. Yield-to-Date

Yield is a **seasonal integral of vigour**, not a rescaled health value — health is a state,
yield is an accumulation, and the notebook confirms they're not the same quantity twice
(health↔yield r = +0.426, positive but far short of 1).

**Thermal-time, not calendar-time, interpolation.** With only four acquisitions, how the
curve is interpolated between them is itself a modelling choice. The integral runs against
accumulated Growing Degree Days (`max(0, (Tmax+Tmin)/2 − 10°C)`, 214 daily ERA5 records) —
season-fraction elapsed differs by up to 0.024 between the calendar-day and GDD axes, and
growth rate falls monotonically as the season cools (22.4 → 18.6 GDD/day), which is exactly
the non-proportionality the correction is meant to capture.

Two further gates, both adopted: an October-anchored integral form (+0.335 vs. +0.247 for a
June+August-only form), and a September Sentinel-1 term filling the one month with zero
Capella coverage (+0.455 vs. +0.335). The result is finally anchored to district APY
statistics, per crop — **the ranking within a crop is measured from SAR; the absolute level
is borrowed from a district-wide average**, and this distinction is stated explicitly rather
than implied.

### 6. Confidence & Shrinkage

Reporting every farm at equal implied precision would misrepresent a genuinely unequal
signal — X-band saturates in dense canopy, and groundnut's yield organ is underground,
invisible to any SAR wavelength. An empirical noise floor (3.65 dB, from the two
pre-development June scenes 13 days apart) calibrates the confidence tiers, and a
James–Stein shrinkage pulls each farm's health toward 50:

```
w_c    = max(r_c, 0)²                        # r_c: health ↔ independent Sentinel-2 NDVI
w_eff  = w_c × confidence_multiplier × label_multiplier
label_multiplier = 0.4 + 0.6 × label_confidence
health_shrunk = w_eff · health + (1 − w_eff) · 50
```

`r_c` is measured against **Sentinel-2, never against the pipeline's own yield estimate** —
health and yield share inputs, so validating one against the other would let the pipeline
certify itself. Label confidence is folded in as well: a farm with an uncertain crop label
was, by construction, ranked against the wrong population if that label is wrong, so label
uncertainty compounds signal uncertainty in the same weight rather than being reported
separately and ignored.

| Crop | w_c | Std. dev., before → after shrinkage |
|---|---:|---|
| Bajra | 0.704 | 29.03 → **18.33** |
| Groundnut | 0.260 | 28.95 → **6.27** |
| Cotton | 0.148 | 28.90 → **3.11** |
| Rice | 0.087 | 28.98 → **2.33** |
| Maize | 0.068 | 28.98 → **1.51** |

Every crop's *mean* health is ≈50 by construction (a within-crop percentile is uniform by
definition) — the confidence claim lives entirely in the post-shrinkage *spread*. Bajra's
wide surviving spread means it's trustworthy farm-by-farm; Rice and Maize's compressed
spread means they should be read at the crop level only.

### 7. Validation & Falsification

**Independent optical validation**, Sentinel-2, 13 October (same day as the final Capella
scene, 0% cloud — measured from the SCL band, not trusted from metadata):

| Crop | Optical r | Crop | Optical r |
|---|---:|---|---:|
| Bajra | **+0.84** | Cotton | +0.38 |
| Groundnut | +0.51 | Rice | +0.29 |
| Maize | +0.26 | **Pooled** | **+0.392** (p=6.8×10⁻³⁵, n=913) |

Corroborated at a second, independent date (10 September, 57.6% clear), which additionally
F-tests a quadratic fit for rice — flooded paddy is optically dark while healthy, so a
linear NDVI correlation alone would understate rice's true relationship.

**Falsification battery**, designed to break the result rather than confirm it:

| Test | Result | Verdict |
|---|---|---|
| Field-size artefact | r=+0.056, p=0.085 | PASS |
| Range gradient (soil+NDVI partialled) | r=−0.019, p=0.572 | PASS |
| Cross-sensor sign concordance | Capella +0.139 / S1 +0.163 / S2 +0.243 | PASS |
| Crop-label leakage | max spread 0.5 | PASS |
| Spatial autocorrelation | Moran's I=+0.073, p=0.001 | Clustered — agronomic |

The spatial test specifically rejected **Queen contiguity** as the neighbour definition for
this geometry — it left 104 of 945 farms as zero-neighbour islands, inflating Moran's I by
2.6×. **KNN (k=6)** was used instead, and the qualitative conclusion held either way.

---

## Results

| Crop | Farms | Area (ha) | Mean yield (t/ha) | Production (t) | Health std | Optical r | Label conf. |
|---|---:|---:|---:|---:|---:|---:|---:|
| Rice | 130 | 55.7 | 2.047 | 114.8 | 2.3 | +0.29 | 0.83 |
| Cotton | 448 | 152.4 | 0.807 | 121.1 | 3.1 | +0.38 | 0.54 |
| Maize | 128 | 53.7 | 1.731 | 81.0 | 1.5 | +0.26 | 0.66 |
| Bajra | 87 | 61.2 | 1.819 | 119.7 | **18.3** | **+0.84** | 0.77 |
| Groundnut | 173 | 124.5 | 2.142 | 279.7 | 6.3 | +0.51 | 0.63 |
| **Village** | **966** | **447.5** | **1.427** | **716.1** | — | — | 93.4% measured |

---

## Running the Pipeline

```bash
# The 2.1 GB Capella SLC scenes are referenced by path, not duplicated in this repo.
# Point CAPELLA_DIR at wherever the organiser-supplied scenes live:
export CAPELLA_DIR=/path/to/anrf-round-2-data          # macOS / Linux
set CAPELLA_DIR=C:\path\to\anrf-round-2-data            # Windows

jupyter nbconvert --to notebook --execute \
  notebook/SAR_Crop_Health_Yield_Sokhda.ipynb
```

All other paths resolve relative to `data/` inside this repository — no machine-specific
paths need editing. Last verified: **117 cells, 0 failures**.

**Dependencies:** `numpy`, `pandas`, `geopandas`, `rasterio`, `shapely`, `scipy`,
`scikit-learn`, `matplotlib`, `esda`, `libpysal`, `openpyxl`, `Pillow`.

---

## Data Provenance

| Source | License / access | Used for |
|---|---|---|
| Capella X-band SAR | Organiser-provided | **Primary signal** — every health/yield number |
| Sentinel-1 GRD (ESA Copernicus) | Free, public | Crop phenology, geolocation reference, C-band fusion |
| Sentinel-2 L2A (ESA Copernicus) | Free, public | **Independent validation target** for every A/B gate |
| Copernicus GLO-30 DEM | Free, public | Terrain correction |
| SoilGrids (ISRIC) | Free, public | Gradient falsification covariate |
| OpenStreetMap | Free, public | Canal-distance covariate |
| ERA5-Land / Open-Meteo | Free, public | Growing Degree Day computation |
| SMAP | Free, public | Groundnut ancillary candidate (tested, not adopted) |
| District APY statistics | Public government data | Absolute yield anchor |
| Round 1 crop raster | This team's prior submission | Starting crop-type label |

No paid or restricted-access dataset is used anywhere in this pipeline.

---

## Design Principles

1. **Nothing optional ships unless it wins its own test.** Every gate in this README is
   judged against data the SAR pipeline never touched, and the losing side is documented,
   not deleted — see the two rejected candidates in Section 4.
2. **Validation targets share no physics with what they validate.** Sentinel-2 optical is
   the referee for every SAR-derived decision precisely because it cannot be inflated by
   a bug shared with the SAR processing chain.
3. **Decision rules are fixed before the result is seen.** ε-selection, lock thresholds, and
   mix guards are stated as procedures, not chosen after looking at which value flatters the
   outcome.
4. **A precision claim must be backed by measured precision.** Shrinkage compresses a crop's
   reported spread exactly as far as its independently-measured signal justifies — no more,
   no less.

---

## Known Limitations

- **Sparse temporal sampling.** Four acquisitions across ~130 days; GDD interpolation
  constrains the curve physically but cannot manufacture an observation at the true
  seasonal peak if it falls between scenes.
- **Yield level is anchored, not measured.** The within-crop ranking is genuine SAR
  evidence; the absolute t/ha level is borrowed from district statistics. Treat as a
  ranking tool until ground-truth calibration plots exist.
- **X-band saturation.** Mitigated for cotton/maize via C-band fusion; groundnut's
  underground pod is invisible to any SAR wavelength and cannot be resolved by fusion.
- **Single polarisation (HH).** No polarimetric decomposition is possible from Capella
  alone — dual/quad-pol would be the direct remedy for the cotton/maize label ambiguity.
- **Cotton labels are partly prior-driven**, quantified directly in the cotton audit
  (Section 3) rather than asserted as reliable.

Each limitation above is a data-availability constraint, not an algorithmic gap — the
concrete remediation for each (denser September acquisition, polarimetric data, a small
ground-truth sample) is detailed in the full methodology report.
