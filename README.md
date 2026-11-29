# 🪐 Exoplanet Transit Light Curve Analysis: WASP-19b

An end-to-end astrophysics data analysis pipeline built in Python using NASA's TESS space telescope observations to detect and characterize the ultra-short-period hot Jupiter **WASP-19b**.

## 🔬 Key Findings
* **Target Star:** WASP-19 (TIC 35516889)
* **Detected Orbital Period:** `0.7888 days` (~18.9 hours)
* **Orbital Distance:** `~0.016 AU` (~60x closer to its host star than Earth is to the Sun)
* **Calculated Planet Radius:** `~1.3–1.4 R_Jup` (using custom transit-masked detrending to prevent flux dilution)

## 🛠️ Tools & Methodology
* **Data Ingestion:** `lightkurve` & `astropy` (MAST / TESS SPOC light curves)
* **Signal Processing:** Savitzky-Golay detrending with custom phase-based transit masking & sigma-clipping outlier removal


* **Transit Detection:** Box Least Squares (BLS) periodogram & phase-folding
# 🪐 Exoplanet Transit Light Curve Analysis: Hot Jupiter vs. Super-Earth

A comparative computational astrophysics pipeline built in Python using NASA's **TESS** and **Kepler** space telescope observations to detect, characterize, and test detection limits across two vastly different exoplanet regimes.

---

## 📊 Comparative Findings

| Target Planet | Mission | Planet Class | Orbital Period | Transit Depth | Key Scientific Takeaway |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[WASP-19b](WASP%2019b.ipynb)** | NASA TESS | Ultra-Short-Period Hot Jupiter | `0.7888 days` (~18.9 hrs) | `~18,000 ppm` (~1.8%) | **High-SNR Detection:** Unmistakable transit profile (`~1.35 R_Jup`) orbiting at `~0.016 AU` after transit-masked detrending. |
| **[Kepler-452b](Kepler%20452b.ipynb)** | NASA Kepler | Temperate Super-Earth ("Earth Cousin") | `384.843 days` (~1.05 yrs) | `~180 ppm` (~0.018%) | **Detection-Limit Challenge:** Across 17 stitched quarters, the shallow signal approaches Kepler's correlated red-noise floor—illustrating why long-period Earth analogs remain on the razor's edge of transit photometry. |

---

## 🛠️ Tools & Methodology
* **Data Ingestion:** `lightkurve` & `astropy` (MAST TESS SPOC & 4-year Kepler long-cadence light curves)
* **Signal Processing:** Savitzky-Golay detrending, phase-based transit masking (to prevent flux dilution), multi-quarter stitching, and sigma-clipping outlier removal
* **Transit Detection & Analysis:** Box Least Squares (BLS) periodograms, phase-folding, time-binning, and Signal-to-Noise Ratio (SNR) noise-floor modeling
