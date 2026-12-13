# Proxima Centauri: cleaning and correcting 25 years of public photometry

This repository shows, step by step, how I turned public sky-survey data into clean light curves of **Proxima Centauri**, the nearest star to the Sun. It is part of my undergraduate thesis in Physics:

> **On the anticorrelation between optical flux and X-ray emission in the star Proxima Centauri**
> Morgana Mendes, Universidade Federal do Rio Grande do Norte (UFRN), Brazil, 2026
> Advisor: Prof. José Dias do Nascimento Jr.

Proxima is a small, fully convective red dwarf with an activity cycle of about 8 years, during which its optical brightness and its X-ray emission change in opposite directions (Wargelin et al. 2024). The cycle changes the star's brightness by only a few hundredths of a magnitude, so the data must be cleaned carefully before it can be measured. The notebooks here cover that part of the work: reading the raw files, removing bad points and flares, putting different cameras on one scale, and correcting for the light of neighbouring stars.

## The notebooks

| Notebook | What it does |
|---|---|
| [01 · ASAS-3 reading and cleaning](notebooks/01_asas3_reading_and_cleaning.ipynb) | Reads the ASAS-3 file (2000–2009), keeps good-quality data, removes flares with sigma clipping, calibrates the datasets against each other and computes season means. |
| [02 · ASAS-SN reading and cleaning](notebooks/02_asassn_reading_and_cleaning.ipynb) | Reads the ASAS-SN Sky Patrol file (2016–2026), handles the eight cameras and the change from the V to the g filter, removes flares, calibrates the cameras and computes season means. |
| [03 · Contamination correction](notebooks/03_contamination_correction.ipynb) | Uses SkyMapper images to measure how much light from neighbouring stars falls inside the survey apertures as Proxima moves across the sky, and corrects both light curves. |

Each notebook explains the reason for every step, and marks which choices follow the original paper and which ones I had to make myself.

## The main problem in one figure

Proxima moves 3.86″ per year across the sky, so over 25 years it crosses about 100″. The surveys measure it inside circles of 60″ (ASAS) and 32″ (ASAS-SN), and the neighbouring stars that fall inside these circles change with time:

![Proxima's path over a SkyMapper image, with the ASAS and ASAS-SN measuring circles](figures/proxima_path_and_apertures.png)

Without a correction, this creates a slow, false brightening in the light curve, on the same time scale as the activity cycle:

![Season means of ASAS-3 and ASAS-SN before and after the contamination correction](figures/season_means_before_after_correction.png)

## Main results

* **ASAS-3:** 1221 raw measurements → 1068 clean measurements in 9 seasons (2001–2009).
* **ASAS-SN:** 11 578 valid measurements → 5838 clean measurements from four cameras (2016–2026).
* **Contamination:** the correction is nearly constant for ASAS-3 (38–46 mmag) but grows from 29 to 78 mmag for ASAS-SN. In the thesis, the cycle period fitted to both surveys was 7.84 years with the correction, and about 17 years without it.
* The rebuilt contamination correction agrees with the one used in the thesis to better than 0.1 mmag.

## How to run

The notebooks already contain their outputs, so they can be read directly on GitHub. To run them yourself:

```bash
pip install -r requirements.txt
jupyter notebook
```

Open the notebooks in the `notebooks/` folder and run them in order (01, 02, 03): notebook 03 uses the files written by the first two.

## Repository structure

```
├── data/
│   ├── raw/          original files from ASAS-3, ASAS-SN and SkyMapper
│   └── processed/    files written by the notebooks
├── figures/          figures used in this README
├── notebooks/        the three notebooks
└── requirements.txt
```

## Data and acknowledgements

* **ASAS-3:** All Sky Automated Survey (Pojmański 2002, Acta Astronomica, 52, 397).
* **ASAS-SN:** All-Sky Automated Survey for Supernovae, data from Sky Patrol v2.0 (Shappee et al. 2014, ApJ, 788, 48; Kochanek et al. 2017, PASP, 129, 104502; Hart et al. 2023, arXiv:2304.03791).
* **SkyMapper:** SkyMapper Southern Survey Data Release 4 (Onken et al. 2024, PASA, 41, e061).
* **Gaia DR3:** position and proper motion of Proxima (Gaia Collaboration 2023, A&A, 674, A1).
* **Method:** Wargelin, B. J., et al. 2024, ApJ, 977, 144, "X-ray, UV, and optical observations of Proxima Centauri's stellar cycle".

The data belong to their respective surveys and are included here only so that the notebooks can be run. The code is released under the MIT License.
