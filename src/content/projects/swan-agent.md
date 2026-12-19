---
title: "swan-agent"
seoTitle: "swan-agent: run the SWAN wave model from YAML or an AI assistant"
status: "In progress"
statusNote: "v0.1.0 + active main; usable locally; 444 CI tests, SWAN test bench and offshore altimetry pass; no real-site buoy calibration yet, not for design"
summary: "Python package, CLI and AI-assistant skills that run the SWAN 41.51 spectral wave model from short YAML requests, check the outputs and produce traceable site reports."
updated: 2026-12-16
order: 10
repo: "https://github.com/EinggrauMFW/swan-agent"
doi: "10.5281/zenodo.25283360"
ogImage: "/figures/swan-agent-overview.png"
ogImageAlt: "swan-agent example outputs for Pelabuhan Ratu, West Java: storm wave map, 100-year design waves, seasonal wave power, and longshore drift"
release:
  tag: "v0.1.0"
  date: 2026-12-15
  url: "https://github.com/EinggrauMFW/swan-agent/releases/tag/v0.1.0"
languages: ["Python", "Shell"]
licence: "GPL-3.0-or-later"
commit:
  sha: "ff43b74856d4f8da72817c7b33d9c6196c4b1107f53179c9e7e1739ccd45ed77"
  url: "https://github.com/EinggrauMFW/swan-agent/commit/ff43b74856d4f8da72817c7b33d9c6196c4b1107f53179c9e7e1739ccd45ed77"
verification:
  - "GitHub Actions CI (Ubuntu, Python 3.10 and 3.13) on commit ff43b74: 444 tests pass, 45 skipped (live SWAN and test-bench tests skip when SWAN is absent)."
  - "SWAN 41.51AB test bench (12 runs across 6 cases): 10 PASS, 2 WARN, 0 FAIL; analytical cases match within 0.13-0.30% in Hs, Haringvliet field runs pass within 25% of buoy spectra."
  - "Synthetic coastal structure checks (transmission, reflection, breakwater-tip diffraction vs Fresnel+JONSWAP, wave setup vs 1D Battjes-Janssen): 4/4 PASS."
  - "Offshore satellite altimetry at Pelabuhan Ratu (IMOS Q1 2024, 33 passes, 274 points, >= 15 km from coast): SWAN bias +0.03 m, RMSE 0.24 m, SI 0.14, r = 0.91."
openItems:
  - "Research and demonstration tool, not for engineering design; not calibrated against a wave buoy, tide gauge or bathymetric survey at a real site."
  - "Offshore altimetry covers one site (>= 15 km from coast) and both SWAN and ERA5 underestimated the 8-9 Mar 2024 peak swell by 0.45-0.69 m."
  - "32 paywalled standard clauses in docs/kb/unchecked_clauses.txt (ISO 19901-1:2015 and IEC TS 62600-101) are not yet checked against full text."
  - "Wave setup is not supported on lon/lat grids; setup, diffraction and nests are not supported on unstructured meshes."
  - "main is 10 commits ahead of v0.1.0; live SWAN and test-bench tests are not executed in GitHub Actions CI."
---

## Problem

Setting up a SWAN spectral wave model run by hand takes many steps: fetching bathymetry, wind, boundary
waves and tides, writing a `.swn` command file in SWAN's exact keyword order, checking convergence and
output tables, and tracing every number in a report back to the run that produced it. I wanted a single
local package that handles the pipeline deterministically from a short YAML request, records every
assumption and guessed input, and can be driven either from the command line or by an AI coding assistant.

## Method

Four Python packages form the pipeline:[^readme]

```text
site request (YAML) -> swanagent.request -> swangen (.swn) -> swan_runner (SWAN 41.51)
                    -> swancheck (PASS / WARN / FAIL) -> swanagent.summary (tables & figures)
```

- **Grids and forcing:** supports stationary and time-varying runs on regular, rotated, curvilinear, nested,
  spherical (lon/lat) grids and unstructured triangular meshes (Overture/OSM coastlines via Triangle).
  Built-in fetchers download GMRT/GEBCO bathymetry, ARCO-ERA5 wind and waves (no key), Copernicus CDS ERA5
  2D spectra and GTSM surge (free CDS key), WAVEWATCH III 2D spectra, NOAA STOFS-2D-Global tides/surge,
  currents, vegetation, mud, sea ice, sub-grid breakwaters (`OBSTACLE` with constant, Goda, d'Angremond,
  `TRANS1D` and `TRANS2D` transmission plus reflection), phase-decoupled diffraction and Cartesian wave setup.
- **Coastal and metocean workflows:** extreme design waves and still water levels (GEV/GPD with SWAN storm
  transfer), wave energy resource and WEC yield (IEC TS 62600-101 parameters, SVI, cut-in persistence),
  coastal impact (CERC/Kamphuis longshore drift, closure depth, Dean profile, Kriebel–Dean erosion,
  EurOtop 2018 overtopping, Stockdon run-up), harbour agitation and preliminary breakwater sizing, weather
  windows/downtime, satellite altimetry and in-situ buoy/ADCP validation, and a 13-section site report
  checked by `swanagent.numcheck` and `swanagent.refcheck`.[^readme] [^energy]
- **AI-assistant skills:** seven skills under `.agents/skills/` (`swan-wave-model`, `swan-design-waves`,
  `swan-wave-energy`, `swan-coastal-impact`, `swan-operations`, `swan-validate`, `swan-site-report`) for
  Antigravity, Claude Code and Claude Science. Every input the user omits is filled with a disclosed default
  or global dataset and marked in every output.[^readme]

<details open>
<summary><h2>Verification</h2></summary>

| Check | Against | Result | Source |
|---|---|---|---|
| Automated test suite (CI) | `pytest -q` on Ubuntu, Python 3.10 and 3.13 (`tests.yml`, head `ff43b74`) | 444 passed, 45 skipped (live SWAN and test-bench tests skip without SWAN); includes `numcheck`, `refcheck lint` and skill checks | [^ci] |
| SWAN 41.51AB test bench | 12 official runs across 6 cases (`swanagent bench`, 2026-12-08, serial gfortran) | 10 PASS, 2 WARN, 0 FAIL; analytical cases (`refrac`, `shoal`, `slancur`, `ring`) 0.00% vs ref, 0.13–0.30% vs analytical Hs; Haringvliet field runs WARN vs 41.41 refs (41.45+ default changes) and PASS within 25% of buoy spectra (18.2–19.2% Hs, 12.4–14.1% Tm01) | [^valid] |
| Synthetic coastal structures | `scripts/validate_coastal.py` (2026-12-08, SWAN 41.51AB) | 4/4 PASS: transmission 0.497 vs 0.500; reflection 1.118 vs 1.118; tip diffraction vs Fresnel+JONSWAP RMSE 0.011–0.026 (limit 0.10); 1:50 beach setup 0.111 vs 0.110 m at h = 0.5 m (Hs within 3.3%) | [^coastal] |
| Offshore satellite altimetry | IMOS delayed-mode altimetry, Pelabuhan Ratu Q1 2024 (QC 1, ≥ 15 km from coast, 12 h spin-up) | 33 passes, 274 points: SWAN bias +0.03 m, RMSE 0.24 m, SI 0.14, r = 0.91 (ERA5 bias −0.05 m, SI 0.16) | [^pratu] |
| Unstructured mesh vs nests | Pelabuhan Ratu 8–14 Mar 2024 event (2026-12-12) | 5,529-node mesh (40-min step, 16 min serial vs 61 min nested) matched the nested harbour grid at the 3 coastal stations within 2.4% at peak Hs (0.03–0.04 m RMS) | [^pratu] |

</details>

## Example output

A worked 13-section site report for Pelabuhan Ratu, West Java
([report.md](https://github.com/EinggrauMFW/swan-agent/blob/ff43b74856d4f8da72817c7b33d9c6196c4b1107f53179c9e7e1739ccd45ed77/docs/examples/pelabuhanratu/report.md))
demonstrates wave climate, 47-year ERA5 design waves and water levels, wave energy (19.0 kW/m offshore mean,
167 MWh/m/yr), longshore drift and breakwater overtopping with `[Sn]` source citations. It uses open global
data with no local measurements and guessed breakwater/beach inputs, so it is a demonstration, not a design
study.[^report]

<figure><img src="/figures/swan-agent-overview.png" alt="Four-panel swan-agent example output for Pelabuhan Ratu, West Java: storm wave height map, 100-year design waves at the port, seasonal wave power, and longshore sediment drift" width="1556" height="1236" loading="lazy"><figcaption>Example outputs for Pelabuhan Ratu, West Java from the demonstration site report: storm wave map, 100-year design waves at the port, seasonal wave power, and longshore drift (open global data and guessed coastal inputs; demonstration only).</figcaption></figure>

<details open>
<summary><h2>Limitations and open items</h2></summary>

- **Not for engineering design.** `swan-agent` sets up and checks SWAN runs; it has not been calibrated
  against an in-situ wave buoy, tide gauge or bathymetric survey at any real site, and automated calibration
  is not implemented.[^readme] [^valid]
- **Altimetry scope and swell peak bias.** Satellite validation covers only offshore water (≥ 15 km from
  the coast, where radar echoes are uncontaminated by land) at one site. During the 8–9 Mar 2024 peak swell
  passes (mean altimeter Hs 2.98–3.08 m), SWAN underestimated Hs by 0.45–0.60 m and ERA5 by 0.68–0.69 m.[^pratu]
- **Unchecked paywalled standard clauses.** 32 cited clauses of ISO 19901-1:2015 and IEC TS 62600-101 in
  `docs/kb/unchecked_clauses.txt` were read from public tables of contents and have not yet been verified
  against the full standard texts.[^clauses]
- **SWAN 41.51 model bounds.** Wave setup is not supported on lon/lat grids; setup, diffraction and nests
  are not supported on unstructured meshes; phase-averaged diffraction does not resolve harbour resonance or
  standing waves.[^readme] [^coastal]
- **Active branch ahead of release.** `main` is 10 commits ahead of `v0.1.0` (2026-12-15), and the 45 live
  SWAN and test-bench tests are skipped on GitHub Actions runners where SWAN is not installed.[^ci]

</details>

## How to run

Python 3.10 or newer and Git on Windows, Linux or macOS. SWAN 41.51 is not bundled; `scripts/setup.py`
downloads the official prebuilt binary (and MSYS2 gfortran/OpenMP DLLs on Windows) and runs a short
shoaling benchmark.

```bash
git clone https://github.com/EinggrauMFW/swan-agent
cd swan-agent
python -m venv .venv
python scripts/setup.py
python -m swanagent request examples/sloping_beach.yaml -o runs/beach
```

To install the skills for an assistant: `python scripts/install_skills.py antigravity` (or `claude` /
`claude-science`).

[^readme]: [README.md](https://github.com/EinggrauMFW/swan-agent/blob/ff43b74856d4f8da72817c7b33d9c6196c4b1107f53179c9e7e1739ccd45ed77/README.md).
[^energy]: [docs/kb/wave-energy.md](https://github.com/EinggrauMFW/swan-agent/blob/ff43b74856d4f8da72817c7b33d9c6196c4b1107f53179c9e7e1739ccd45ed77/docs/kb/wave-energy.md).
[^ci]: [.github/workflows/tests.yml](https://github.com/EinggrauMFW/swan-agent/blob/ff43b74856d4f8da72817c7b33d9c6196c4b1107f53179c9e7e1739ccd45ed77/.github/workflows/tests.yml), run on commit `ff43b74` (2026-12-16).
[^valid]: [docs/kb/validation.md](https://github.com/EinggrauMFW/swan-agent/blob/ff43b74856d4f8da72817c7b33d9c6196c4b1107f53179c9e7e1739ccd45ed77/docs/kb/validation.md), "Checks and validation" and "Limitations and open issues".
[^coastal]: [docs/kb/coastal-structures.md](https://github.com/EinggrauMFW/swan-agent/blob/ff43b74856d4f8da72817c7b33d9c6196c4b1107f53179c9e7e1739ccd45ed77/docs/kb/coastal-structures.md), "Checks and validation" and "Limitations and open issues".
[^pratu]: [docs/kb/sites/pelabuhanratu.md](https://github.com/EinggrauMFW/swan-agent/blob/ff43b74856d4f8da72817c7b33d9c6196c4b1107f53179c9e7e1739ccd45ed77/docs/kb/sites/pelabuhanratu.md), "Unstructured mesh run" and "Satellite validation".
[^report]: [docs/examples/pelabuhanratu/report.md](https://github.com/EinggrauMFW/swan-agent/blob/ff43b74856d4f8da72817c7b33d9c6196c4b1107f53179c9e7e1739ccd45ed77/docs/examples/pelabuhanratu/report.md).
[^clauses]: [docs/kb/unchecked_clauses.txt](https://github.com/EinggrauMFW/swan-agent/blob/ff43b74856d4f8da72817c7b33d9c6196c4b1107f53179c9e7e1739ccd45ed77/docs/kb/unchecked_clauses.txt).
