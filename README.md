<p align="center">
  <img src="assets/banner.svg" alt="AI-driven sub-daily prediction of temperature and wind at 24 U.S. interior stations" width="100%">
</p>

<h1 align="center">Artificial Intelligence Driven Prediction of Sub-Daily Temperature and Wind</h1>
<p align="center"><em>A 20-Year Multi-Model Comparison Across 24 U.S. Interior Stations</em></p>

<p align="center">
  <a href="https://doi.org/10.1186/s12302-026-01621-3"><img src="https://img.shields.io/badge/paper-Environmental%20Sciences%20Europe-FFCD00?labelColor=000000" alt="Paper: Environmental Sciences Europe"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-FFCD00?labelColor=000000" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/forecast-3%20h%20ahead-FFCD00?labelColor=000000" alt="3-hour forecasts">
  <img src="https://img.shields.io/badge/stations-24-FFCD00?labelColor=000000" alt="24 stations">
  <img src="https://img.shields.io/badge/data-NOAA%20ISD%20%C2%B7%20HRRR-FFCD00?labelColor=000000" alt="Data: NOAA ISD and HRRR">
</p>

<p align="center">
  <strong>Mirza Md Tasnim Mukarram</strong><sup>1,2*</sup>, Quazi Umme Rukiya<sup>2</sup>, Marc Linderman<sup>2</sup>, Abdulla Al Kafy<sup>3*</sup>, Hamad Ahmed Altuwaijri<sup>4</sup>, Tekalign Ketema Bahiru<sup>5*</sup>, Mofareh D. Qoradi<sup>4</sup>
</p>

<p align="center"><sub>
<sup>1</sup> Informatics, Department of Computer Science, The University of Iowa, Iowa City, IA 52242, USA ·
<sup>2</sup> School of Earth, Environment and Sustainability, The University of Iowa, Iowa City, IA 52242, USA ·
<sup>3</sup> Department of Geography and the Environment, The University of Texas at Austin, Austin, TX 78712, USA ·
<sup>4</sup> Department of Geography, College of Humanities and Social Sciences, King Saud University, 11451 Riyadh, Saudi Arabia ·
<sup>5</sup> Department of Geographic Information Science, Oda Bultum University, Chiro, Ethiopia ·
<sup>*</sup> Corresponding authors
</sub></p>

---

<p align="center"><strong>Published in <em>Environmental Sciences Europe</em></strong> (Article in Press) · <a href="https://doi.org/10.1186/s12302-026-01621-3">https://doi.org/10.1186/s12302-026-01621-3</a></p>

## Overview

Can machine learning trained on a single airport station's own history forecast temperature and wind **3 hours ahead** better than simple baselines, and can it add value next to an operational weather model?

We trained four models (**Ridge**, **Random forest**, **gradient-boosted trees (XGB)** and an **MLP**) on ASOS observations from 24 airport stations across **Kansas, Nebraska, Iowa and Arkansas**, using 51 physically grounded predictors (PhyGFE). The 20-year record spans 2003–2022: models were trained on **2003–2018** and tested on **2019–2022** against persistence, climatology and the 3 km **HRRR** model.

<p align="center">
  <img src="assets/forecast_showdown.gif" alt="Animated bar chart: forecast errors of persistence, Ridge, RF, MLP and XGB, then persistence, HRRR, XGB and the XGB plus HRRR blend" width="100%">
</p>
<p align="center"><sub>Forecast error for every model, XGB in gold. The second scene compares against HRRR at matched times: averaging XGB with HRRR (Blend) gives the lowest error.</sub></p>

## Highlights

| | Best model | Error (RMSE) | Better than persistence |
|:--|:--:|:--:|:--:|
| 🌡️ **Air temperature** | MLP (XGB 1.43 °C) | **1.41 °C** | **58.5 %** |
| 💨 **Wind speed** | XGB | **1.28 m/s** | **21.2 %** |
| 🧭 **Wind direction** | XGB and MLP | **37.7°** | **14.9 %** |
| 🤝 **XGB + HRRR blend** | 50/50 mean | | **9.0 %** temperature · **9.2 %** wind, vs HRRR alone |

- All gains over persistence are statistically significant (Diebold–Mariano tests with Holm correction).
- Models trained on the other 23 stations still work at an unseen station. Temperature error rises by a median of only **5.5 %**.
- Errors nearly **double in convective storm windows**, and strong winds are **underpredicted by 2.07 m/s**.
- HRRR beats station ML at the 1,952 matched times, but a simple **50/50 blend of XGB and HRRR beats HRRR**: the temperature gain is significant at all 24 stations and the wind-speed gain at 23 of 24 (Diebold–Mariano, Holm-corrected).

## Study area

<p align="center"><img src="Figures/Figure1.png" alt="Study area: 24 ASOS stations in Kansas, Nebraska, Iowa and Arkansas" width="100%"></p>
<p align="center"><sub><b>Figure 1.</b> The 24 ASOS stations on shaded relief, their thermal and wind gradient, and the annual and diurnal cycles by state.</sub></p>

## Workflow

<p align="center"><img src="Figures/Figure3.png" alt="Five-stage workflow from data acquisition to verification" width="100%"></p>
<p align="center"><sub><b>Figure 3.</b> Acquire, clean, engineer 51 physics-guided predictors, learn, then verify within station, at unseen stations and against HRRR.</sub></p>

## How well the models forecast

<p align="center"><img src="Figures/Figure5.png" alt="Skill over persistence for four models and pooled forecast versus observed scatter" width="100%"></p>
<p align="center"><sub><b>Figure 5.</b> Skill over persistence at every station for each model, and pooled XGB forecasts against observations (R² = 0.986 for temperature).</sub></p>

## The models in real weather

<p align="center"><img src="Figures/Figure11.png" alt="Case studies: Wichita heat, Omaha cold outbreak, Garden City wind storm" width="100%"></p>
<p align="center"><sub><b>Figure 11.</b> A heat wave, a cold outbreak and a wind storm. XGB follows the daily cycle closely but clips the strongest wind peaks.</sub></p>

## Machine learning plus HRRR

<p align="center"><img src="Figures/Figure14.png" alt="Station forecasts relative to HRRR and the gain of the XGB and HRRR mean" width="100%"></p>
<p align="center"><sub><b>Figure 14.</b> HRRR alone beats station ML, but averaging XGB and HRRR reduces temperature error at all 24 stations and wind-speed error at 23 of 24 stations by the Diebold–Mariano test.</sub></p>

<p align="center"><img src="assets/blend_vs_hrrr.gif" alt="Animated maps: stations beating HRRR rise from 2 to 24 for temperature and from 5 to 24 for wind speed when XGB is blended with HRRR" width="100%"></p>
<p align="center"><sub>Station by station: XGB alone beats HRRR at 2 of 24 stations for temperature and 5 for wind speed. The XGB + HRRR blend beats HRRR at all 24 for both.</sub></p>

## Forecast replay

<p align="center"><img src="assets/hrrr_forecast_replay.gif" alt="Animated map of HRRR 3-hour forecasts of temperature and wind at 24 stations on 16 December 2021" width="100%"></p>
<p align="center"><sub>HRRR 3-hour forecasts, the benchmark model, at the 24 stations through 16 December 2021 as a cold front sweeps the region. Disc colour is forecast temperature; arrows are forecast wind.</sub></p>

## More figures

<details>
<summary><b>Click to see all other figures (10)</b></summary>
<br>

<table>
  <tr>
    <td width="50%" align="center"><a href="Figures/Figure6.png"><img src="Figures/Figure6.png" alt="Figure 6"></a><br><sub><b>Fig. 6</b> Where ML adds skill: skill maps and elevation</sub></td>
    <td width="50%" align="center"><a href="Figures/Figure7.png"><img src="Figures/Figure7.png" alt="Figure 7"></a><br><sub><b>Fig. 7</b> Transfer to unseen stations</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="Figures/Figure8.png"><img src="Figures/Figure8.png" alt="Figure 8"></a><br><sub><b>Fig. 8</b> Training length, predictor families and lag window</sub></td>
    <td align="center"><a href="Figures/Figure9.png"><img src="Figures/Figure9.png" alt="Figure 9"></a><br><sub><b>Fig. 9</b> What the models rely on: permutation importance</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="Figures/Figure10.png"><img src="Figures/Figure10.png" alt="Figure 10"></a><br><sub><b>Fig. 10</b> Error by hour of day and month</sub></td>
    <td align="center"><a href="Figures/Figure12.png"><img src="Figures/Figure12.png" alt="Figure 12"></a><br><sub><b>Fig. 12</b> Error and bias in hazard windows</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="Figures/Figure13.png"><img src="Figures/Figure13.png" alt="Figure 13"></a><br><sub><b>Fig. 13</b> Wind direction error and wind roses</sub></td>
    <td align="center"><a href="Figures/Figure15.png"><img src="Figures/Figure15.png" alt="Figure 15"></a><br><sub><b>Fig. 15</b> Extremes: station ML against HRRR</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="Figures/Figure2.png"><img src="Figures/Figure2.png" alt="Figure 2"></a><br><sub><b>Fig. 2</b> Storm report climatology, 2019–2022</sub></td>
    <td align="center"><a href="Figures/Figure4.png"><img src="Figures/Figure4.png" alt="Figure 4"></a><br><sub><b>Fig. 4</b> Data completeness, wind distributions and calms</sub></td>
  </tr>
</table>

</details>

## Data sources

| Dataset | Use | Period |
|:--|:--|:--|
| [NOAA Integrated Surface Database](https://www.ncei.noaa.gov/products/land-based-station/integrated-surface-database) (ASOS) | Hourly temperature, dew point, wind and pressure at 24 stations | 2003–2022 |
| [NOAA HRRR archive on AWS](https://registry.opendata.aws/noaa-hrrr-pds) | 3 km, 3 h lead forecasts of 2 m temperature and 10 m wind | 2019–2022 |
| [NOAA NCEI Storm Events Database](https://www.ncei.noaa.gov/stormevents) | Convective, high wind, winter storm and heat reports | 2019–2022 |
| NOAA ETOPO1 and U.S. Census boundaries | Relief and state and county outlines for maps | — |

## Code and data archive

The code that downloads the public input data and reproduces the paper figures and tables, together with the derived verification tables, is deposited in Zenodo: [https://zenodo.org/records/24492005](https://zenodo.org/records/24492005). This repository presents the published figures and animations.

## Citation

If you use this work, please cite:

```bibtex
@article{mukarram_subdaily_ai,
  title   = {Artificial Intelligence Driven Prediction of Sub-Daily Temperature and Wind
             Using a 20-Year Multi-Model Comparison Across 24 U.S. Interior Stations},
  author  = {Mukarram, Mirza Md Tasnim and Rukiya, Quazi Umme and Linderman, Marc and
             Al Kafy, Abdulla and Altuwaijri, Hamad Ahmed and Bahiru, Tekalign Ketema and
             Qoradi, Mofareh D.},
  journal = {Environmental Sciences Europe},
  year    = {2026},
  doi     = {10.1186/s12302-026-01621-3},
  url     = {https://doi.org/10.1186/s12302-026-01621-3}
}
```

## License

This project is released under the [MIT License](LICENSE).
