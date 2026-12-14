# pv-streetlight-data

Input data for the article *Predictive dimming of standalone photovoltaic streetlights: more light during hours of use at comparable reliability* (submitted to *Renewable Energy*; title subject to change).

The repository contains, for nine Mediterranean sites, hourly series of observed irradiance, air temperature, wind speed and archived ECMWF forecasts, together with the photovoltaic power computed from them for the module described below. It also contains the daily comparison between satellite irradiation (CAMS) and the ground station of the SiAR network in Elche used to validate the irradiance data.

## Contents

```
data/
  <site>_horario.csv        hourly series, one file per site (9 files)
  validacion_cams_siar.csv  daily irradiation, CAMS vs SiAR station Elx EEA (Elche)
README.md
LICENSE
```

## Sites

File names use the Spanish name of each site.

| File prefix | Site | Latitude (°) | Longitude (°) | Time zone |
|---|---|---|---|---|
| `malaga` | Málaga, Spain | 36.7213 | −4.4214 | Europe/Madrid |
| `elche` | Elche, Spain (case study) | 38.2746 | −0.6884 | Europe/Madrid |
| `palma` | Palma, Spain | 39.5696 | 2.6502 | Europe/Madrid |
| `marsella` | Marseille, France | 43.2965 | 5.3698 | Europe/Paris |
| `roma` | Rome, Italy | 41.9028 | 12.4964 | Europe/Rome |
| `palermo` | Palermo, Italy | 38.1157 | 13.3615 | Europe/Rome |
| `atenas` | Athens, Greece | 37.9838 | 23.7275 | Europe/Athens |
| `nicosia` | Nicosia, Cyprus | 35.1856 | 33.3823 | Asia/Nicosia |
| `tunez` | Tunis, Tunisia | 36.8065 | 10.1815 | Africa/Tunis |

The module is integrated in the luminaire head and is horizontal (tilt 0°) at all sites, as in the installed streetlight; its azimuth is therefore irrelevant.

## Hourly files: `<site>_horario.csv`

- Period: 1 August 2024 00:00 to 31 October 2026 23:00 UTC, 19,728 rows per file.
- Time stamps (`t`) are in UTC and mark the **start** of each hourly interval. Irradiance and power values are means over the hour.
- Decimal separator: point. Column separator: comma.

| Column | Unit | Description | Source |
|---|---|---|---|
| `t` | – | Start of the hourly interval, UTC (ISO 8601) | – |
| `ghi_obs` | W m⁻² | Global horizontal irradiance, hourly mean | CAMS Radiation Service, observed cloud conditions |
| `dhi_obs` | W m⁻² | Diffuse horizontal irradiance, hourly mean | CAMS Radiation Service |
| `dni_obs` | W m⁻² | Direct (beam) normal irradiance, hourly mean | CAMS Radiation Service |
| `ghi_cs` | W m⁻² | Clear-sky global horizontal irradiance, hourly mean | CAMS Radiation Service (McClear) |
| `t_air` | °C | Air temperature at 2 m | ERA5 reanalysis, via Open-Meteo historical archive |
| `wind` | m s⁻¹ | Wind speed at 10 m | ERA5 reanalysis, via Open-Meteo historical archive |
| `poa_obs` | W m⁻² | Irradiance on the (horizontal) module plane, computed from the observed irradiance components | Derived (see below) |
| `p_obs` | W | Photovoltaic DC power available from the module, computed from the observed irradiance | Derived (see below) |
| `ghi_f1` … `ghi_f4` | W m⁻² | Forecast global horizontal irradiance for the same hour, from the forecast run issued 1, 2, 3 or 4 days earlier | ECMWF IFS 0.25° (`ecmwf_ifs025`), via Open-Meteo Previous Runs API |
| `p_f1` … `p_f4` | W | Photovoltaic DC power computed from the corresponding forecast | Derived (see below) |

The last hour of each file (31 October 2026 23:00 UTC) has no forecast values (`ghi_f*`, `p_f*` empty). There are no other missing values.

### Processing

- CAMS irradiation (Wh m⁻² per hour) was converted to mean irradiance (W m⁻²).
- The Open-Meteo forecast values, labelled at the end of each hour, were shifted one hour back so that, like CAMS, they are labelled at the start of the interval.
- ERA5 temperature and wind gaps of up to three hours were filled by linear interpolation; any remaining wind gaps were set to 1 m s⁻¹.
- The photovoltaic power was computed with pvlib for a horizontal 65 Wp module: ASHRAE incidence angle modifier for the direct component, Faiman cell temperature model, power temperature coefficient −0.35 % K⁻¹ and 10 % lumped losses. The solar position is evaluated at the centre of each hour.
- For a horizontal module the plane-of-array irradiance is the direct normal irradiance times the cosine of the solar zenith angle plus the diffuse irradiance (the sky view factor is 1 and there is no ground-reflected component). Because the hourly CAMS components are not exactly consistent with the hourly global value when the solar position is taken at the centre of the hour, `poa_obs` differs from `ghi_obs` by up to about 15 W m⁻² in individual hours; over the whole period the two agree within 0.2 %.
- For the forecasts, the diffuse irradiance provided by Open-Meteo for the same run was used, and the direct normal irradiance was obtained from the global and diffuse components.

## Validation file: `validacion_cams_siar.csv`

Daily global horizontal irradiation at the SiAR station Elx EEA (Elche; 38.2482° N, 0.6961° W) and from CAMS at the same coordinates, 1 August 2024 to 31 October 2026 (822 days).

| Column | Unit | Description |
|---|---|---|
| `date` | – | Local civil date (Europe/Madrid) |
| `siar` | kWh m⁻² day⁻¹ | Daily global irradiation measured by the station pyranometer (published in MJ m⁻², divided by 3.6) |
| `cams` | kWh m⁻² day⁻¹ | Daily global irradiation from CAMS, summed over the local civil day |

## Licence and attribution

The data compiled in this repository are distributed under the Creative Commons Attribution 4.0 International licence (CC BY 4.0, see `LICENSE`). Users must also respect the terms of the original sources, which require the following attributions:

- **CAMS Radiation Service** (Copernicus Atmosphere Monitoring Service). Licence to Use Copernicus Products. Contains modified Copernicus Atmosphere Monitoring Service information 2024–2026.
- **ERA5** (Copernicus Climate Change Service), obtained through Open-Meteo. Licence to Use Copernicus Products. Contains modified Copernicus Climate Change Service information 2024–2026.
- **ECMWF IFS forecasts**, obtained through the Open-Meteo Previous Runs API. Weather data by Open-Meteo.com (https://open-meteo.com), licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The data were modified as described above.
- **SiAR** (Sistema de Información Agroclimática para el Regadío). Source: SiAR, Ministerio de Agricultura, Pesca y Alimentación, Spain (https://www.siar.es). Data downloaded in November 2026.

Neither the European Commission nor ECMWF is responsible for any use that may be made of the Copernicus information or data it contains. The inclusion of SiAR data does not imply that SiAR or the Ministry participates in, sponsors or endorses this work.

## Citation

If you use these data, please cite the article (reference to be completed upon publication) and the original data sources listed above.

## Funding

This work was supported by grants PID2024-158672OA-I00 and PID2025-171889OB-I00, funded by MICIU/AEI/10.13039/501100011033 and by ERDF/EU.
