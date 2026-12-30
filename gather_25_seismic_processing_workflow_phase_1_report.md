# Agentic Seismic Processing — Phase 1 Report & Workflow
**Dataset:** Gather 25 (Alberta, Canada) from *Öz Yilmaz – 40 Shot Gathers*  
**Environment:** Windows 11, VS Code, Python 3.14.11 (`.venv`), ObsPy  
**Main Notebook:** `notebooks/gather25_final_pipeline.ipynb` (archived tests: `notebooks/01–07`)  
**Date:** December 30, 2026

---

## 1. Dataset Description & Initial Inspection

Gather 25 is a single raw land field shot gather extracted from the untouched `oz.forty.sgy.tgz` archive into `data/raw/gather25.sgy`.

| Property | Value / Observation |
| :--- | :--- |
| **File Format** | SEG-Y (`3,200`-byte textual header, `400`-byte binary header, `240`-byte trace headers + trace data) |
| **Matrix Shape** | `2,000` time samples $\times$ `96` traces (`(2000, 96)`) |
| **Sampling & Duration** | $\Delta t = 2.0\text{ ms}$, record length $= 4.0\text{ s}$, $f_s = 500\text{ Hz}$, Nyquist $f_N = 250\text{ Hz}$ |
| **Spread Geometry** | Split-spread centered near traces `48–49`, `shot_id = 10025` |
| **Offsets & Coordinates** | Relative `offset`: `-2400` to `+2350` ($\Delta x = 50$); `src_x = rec_x = 0` (stripped/unloaded) |
| **Integrity Check** | `0` missing (`NaN`) values, `0` dead (all-zero) traces |

### Key Raw Observations (Notebooks `01–03` & `07`)
* **Dominant noise:** Unmuted V-shaped direct/refracted arrivals ($0.0\text{–}1.0\text{ s}$), strong low-frequency ground-roll peaks near $\sim 10\text{ Hz}$ and $\sim 15\text{ Hz}$, and rapid amplitude decay below $\sim 1.5\text{ s}$.
* **Signal band:** Primary reflection energy spans roughly $\sim 18\text{–}85\text{ Hz}$.
* **Narrow-band & channel artifacts:** Noisy burst near traces `91–92` ($0.5\text{–}1.0\text{ s}$), high crest factor ($\sim 23.5\text{–}24$) on traces `93–96`, two sharp horizontal noise lines across all wavenumbers on the 2D $f\text{-}k$ spectrum near $\sim 67\text{ Hz}$ and $\sim 83\text{ Hz}$, localized neighbor-correlation dips at traces `9–10` ($\sim -0.37 / -0.32$), and a persistent low/mid-frequency vertical streak around Trace `30` ($2.0\text{–}4.0\text{ s}$).
* **Wavelet reverberation:** Raw autocorrelation displays cyclic ringing at a $\sim 42\text{–}45\text{ ms}$ period (side lobes near $20\text{ ms} / -0.78$, $42\text{ ms} / +0.47$, $65\text{ ms} / -0.34$, $86\text{ ms} / +0.24$).

---

## 2. End-to-End Processing Workflow

### Phase 1 — Implemented Single-Shot Pipeline (`gather25_final_pipeline.ipynb`)

```text
[1. Load Raw SEG-Y & Header QC]  (96x2000, dt=2ms, f_N=250Hz, NaN/dead check)
               │
               ▼
[2. Trace Edit & Polarity QC]    (Mute edges 1-5 & 91-96; 3x median crest; flag 9-10 & 30)
               │
               ▼
[3. Notch + Pre-Gain Bandpass]   (Notch ~67 & ~83 Hz, Q=35; Butterworth 20-70 Hz)
               │
               ▼
[4. Gain Recovery & Top Mute]    (t^2 spherical divergence; linear mute, 60 ms ramp)
               │
               ▼
[5. 2D f-k Velocity Dip Filter]  (v_cut=4500, taper 3500-4500; Difference QC)
               │
               ▼
[6. 2-Gate Predictive Decon]     (0.8-2.2s op=120ms & 2.0-3.6s op=160ms; gap=12ms, WN=2%)
               │
               ▼
[7. Time-Variant Filter (TVF)]   (20-70 / 20-55 / 18-45 Hz with 0.30s blends)
               │
               ▼
[8. Semblance & NMO Correction]  (Smooth V_rms: 2200 -> 4900 m/s; 30% stretch mute)
               │
       ┌───────┴───────┐
       ▼               ▼
[Branch A: No AGC]  [Branch B: 500 ms AGC]
 Amp-preserving      Structural display + 1D Stack
       │               │
       └───────┬───────┘
               ▼
[9. Attributes, Approx. Depth & Export]
 (Hilbert Envelope & Inst. Phase; Uncalibrated Dix Depth; QC CSVs; float32 SEG-Y)
```

---

## 3. Final Parameters & QC Justification

All parameters are stored centrally in the `PARAMS` dictionary inside `gather25_final_pipeline.ipynb`:

| Step | Final Parameter | QC Evidence / Justification |
| :--- | :--- | :--- |
| **1. Trace editing** | Mute edges `1–5`, `91–96`; flag $>3\times$ median crest; flag corr $<-0.3$ | Outer traces `93–96` reached crest $\sim 23.5\text{–}24$. Traces `9–10` show a local kink near $1.65\text{ s}$ and are flagged rather than blindly flipped; Trace `30` streak is logged. |
| **2. Notch filter** | Auto-detected in $65\text{–}69\text{ Hz}$ & $81\text{–}85\text{ Hz}$, $Q=35$ | Surgically removes the two narrow horizontal noise lines seen on the 2D $f\text{-}k$ spectrum. |
| **3. Pre-gain bandpass** | $20\text{–}70\text{ Hz}$, 4th-order zero-phase Butterworth | Stage A panel showed $20\text{ Hz}$ clears ground roll without thinning reflections; Stage B showed $70\text{ Hz}$ keeps shallow detail while rejecting hiss. Applied *before* gain. |
| **4. Gain recovery** | $t^2$ spherical divergence | Restores faint deep reflections ($1.5\text{–}3.5\text{ s}$) while keeping relative horizontal amplitude contrasts. |
| **5. Smooth top mute** | $t_{\text{cut}} = 0.12 + |x|/2500$, $60\text{ ms}$ linear ramp | Removes V-shaped direct/refracted waves without Gibbs ringing artifacts. |
| **6. 2D $f\text{-}k$ filter** | $v_{\text{cut}} = 4500$, taper $= 1000$ ($3500\text{–}4500$) | Difference QC confirmed no flat reflections leaked. With $\Delta x = 50$ ($k_{\max}=0.010$), $v_{\text{cut}}=4500$ extends steep noise rejection up to $45\text{ Hz}$. |
| **7. Predictive decon** | 2-gate (`0.8–2.2 s`, `op=120 ms`; `2.0–3.6 s`, `op=160 ms`), `gap=12 ms`, `WN=2%` | Suppresses $\sim 42\text{ ms}$ reverberation lobes with stronger horizon continuity and SNR than $2\text{ ms}$ spiking decon. |
| **8. TVF** | $20\text{–}70$ / $20\text{–}55$ / $18\text{–}45\text{ Hz}$ ($0.30\text{ s}$ blends) | Preserves shallow highs while trimming attenuated deep high-frequency noise. |
| **9. Velocity & NMO** | $t_0=[0, 0.8, 1.15, 1.74, 2.28, 3.0, 4.0]\text{ s}$; $V_{\text{RMS}}=[2200, 3050, 3300, 3850, 4200, 4550, 4900]\text{ m/s}$; $30\%$ mute | Fixes upward NMO "smiles" from the earlier slow curve. Yields smooth Dix $V_{\text{int}}=3050, 3810, 4742, 5169, 5514, 5825\text{ m/s}$ and avoids the unphysical $\sim 8583\text{ m/s}$ jump at $1.95\text{ s}$. |
| **10. Dual scaling** | Branch A: `No AGC`; Branch B: `500 ms` centered AGC | `250 ms` AGC boosted deep noise below $2.7\text{ s}$; `1000 ms` left a shadow at $0.9\text{–}1.25\text{ s}$. `500 ms` balances horizons cleanly. |

---

## 4. Quantitative QC Metrics

*Copy the 5 rows from `outputs/qc/gather25_metrics.csv` into the bracketed cells after running `gather25_final_pipeline.ipynb` locally:*

| Metric | Before (Raw / Pre-Step) | After (`gather25_final_pipeline.ipynb`) |
| :--- | :--- | :--- |
| Deep/Shallow RMS ratio ($2\text{–}3\text{ s} / 0.5\text{–}1.5\text{ s}$) | `[insert from CSV]` | `[insert AGC & No-AGC from CSV]` |
| Usable $-6\text{ dB}$ bandwidth ($1.0\text{–}3.2\text{ s}$) | `[insert from CSV]` | `[insert Decon & TVF from CSV]` |
| Peak $|\text{autocorr}|$ around $\sim 42\text{ ms}$ | `[insert from CSV]` | `[insert from CSV]` |
| Narrow line reduction ($\sim 67\text{ Hz}$) | Present on 2D $f\text{-}k$ | `[insert -X.X% from CSV]` |
| Narrow line reduction ($\sim 83\text{ Hz}$) | Present on 2D $f\text{-}k$ | `[insert -X.X% from CSV]` |

**Qualitative Highlights:**
* **Envelope** highlights strong continuous packages at $\sim 1.18\text{ s}$, $\sim 1.65\text{–}1.75\text{ s}$ (doublet), $\sim 1.92\text{–}1.96\text{ s}$, and $\sim 2.22\text{–}2.26\text{ s}$.
* **Instantaneous Phase** confirms flat bedding continuity down to $\sim 2.4\text{–}2.5\text{ s}$ (noise floor below $\sim 2.5\text{–}2.6\text{ s}$).
* **Healthy interior traces** exhibit neighbor correlations of $0.75\text{–}0.98$.

---

## 5. Known Limitations & Honest Scope

1. **Missing map coordinates (`src_x = rec_x = 0`):** Relative offsets support single-shot filtering, velocity scanning, and NMO, but elevation/refraction **field statics** require observer coordinates and weathering depths.
2. **Single-shot record (not a continuous 2D line):** **CMP sorting/binning**, **multi-fold CMP stacking**, **residual statics**, **DMO**, and **real 2D migration** cannot be performed on Gather 25 alone. *(Archived Notebook `06`'s Kirchhoff migration plot is a separate **synthetic demo** on a modeled faulted section.)*
3. **Uncalibrated depth & deep velocity smearing:** Without borehole sonic logs or VSP check-shots, the Dix depth axis is approximate. Limited offset aperture lowers deep velocity sensitivity: at $t_0=1.95\text{ s}$ and $x=2150\text{ m}$, changing $4000\to 4600\text{ m/s}$ shifts moveout by only $\sim 17.5\text{ ms}$.
4. **Residual trace anomalies:** Traces `9–10` (localized kink near $1.65\text{ s}$) and Trace `30` (persistent vertical streak below $\sim 2.0\text{ s}$) are logged rather than aggressively altered.

---

## 6. Phase 2 Roadmap (AI-Agent & Multi-Shot Expansion)

1. **Modularize Python tools (`src/`):** Wrap the `PARAMS` dictionary and each processing step into callable tool functions for an LLM/AI agent.
2. **Closed-loop QC agent:** Feed automated QC metrics (`gather25_metrics.csv`, side-lobe ratios, `-6 dB` bandwidth, crest factor, correlation flags) to the agent for iterative parameter tuning.
3. **Multi-shot generalization:** Evaluate the agent across other shots inside `oz.forty.sgy.tgz`.
4. **Multi-shot 2D line expansion:** Add one public 2D SEG-Y line with full geometry headers (e.g., Poland Line 001 or Alaska 31-81) to unlock geometry loading, field statics, CMP stacking, residual statics, post-stack DAS/$f\text{-}x$ decon, and real seismic migration.

---

## References
* Alsadi, H. N. (2017). *Seismic Hydrocarbon Exploration*, Ch. 10 (Processing of Seismic Reflection Data). Springer.
* Dondurur, D. (2018). *Acquisition and Processing of Marine Seismic Data*. Elsevier.
* Yilmaz, Ö. (2001). *Seismic Data Analysis* / *40 Shot Gathers* public teaching dataset.