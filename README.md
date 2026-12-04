# Screening GNSS receiver data for suspected interference (C/N₀)

![Fitted C/N₀ elevation model with GNSS satellite tracks](fitted_elevation_model_gnss_tracks.png)

A worked example of screening archived GNSS observations for radio-frequency interference (RFI): unwanted signals in the GNSS bands that degrade reception. It uses the carrier-to-noise density ratio (C/N₀) that a receiver records for each satellite it tracks. The notebook uses the [EarthScope SDK](https://gitlab.com/earthscope/public/earthscope-sdk) to retrieve observations and satellite positions from the NSF NGF GNSS archive, but the method applies to any fixed receiver that logs C/N₀ for each satellite.

The output is a list of **suspected interference events**, each labeled conservatively. Receiver observations can show that signal quality dropped on many satellites at once. On their own, they cannot identify the transmitter or its cause, or reliably tell RF interference apart from other disturbances.

## The idea

For a fixed receiver in clean conditions, C/N₀ is predictable from satellite elevation and repeats day to day. Interference raises the noise floor at the receiver, so it lowers C/N₀ on **many satellites at the same time**, wherever they are in the sky. Obstructions, multipath and satellite faults usually affect one or a few. The notebook looks for that common drop and then checks it against independent indicators.

## Workflow

| Step | What it does |
|---|---|
| 1. Build a clean baseline | Fit expected C/N₀ against elevation for each station, frequency band and satellite, using a period believed to be free of interference. |
| 2. Detect a common degradation | Summarize the residuals (observed minus expected) across satellites in one-minute epochs, and require several satellites to drop together. |
| 3. Track loss of lock separately | Compare the satellites tracked with the satellites above the elevation mask. |
| 4. Calibrate thresholds | Set the detector thresholds from held-out clean data and a target false-alert rate, instead of fixed dB values. |
| 5. Combine independent indicators | Merge alarms into events, then check for agreement across bands, tracking loss, nearby (neighbor) stations and distant (control) stations. |
| 6. Report with limits | Label each event *suspected RF interference*, *signal-quality anomaly*, *wide-area anomaly* or *no data / total loss of lock*. |

## What the archive data can and cannot support

| Data | Used here | Notes |
|---|---|---|
| C/N₀ for each satellite and frequency | Yes | The main signal. Also affected by receiver type, geometry, multipath and obstructions. |
| Satellites tracked vs. satellites overhead | Yes | An outage alone cannot separate interference from a data gap or receiver fault. |
| Several receivers (neighbor and control) | Yes | Corroborates detections, but does not locate the transmitter. |
| Receiver automatic gain control (AGC) | No | Not in standard observation archives. Useful for corroboration where available. |
| Raw RF or I/Q samples | No | Needed to characterize or classify the interference. |

## Running it

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt jupyterlab
jupyter lab cn0_interference_detection.ipynb
```

You need NSF NGF credentials for the SDK. See the [SDK documentation](https://gitlab.com/earthscope/public/earthscope-sdk) for how to log in.

## Adapting it to your stations

All the settings are in the notebook's **Configuration** cell:

- **`STATIONS`**: each station's coordinates and role. A **target** is screened. A **neighbor** (optional, within tens of km) corroborates a local source. A **control** (hundreds of km away) flags wide-area causes such as space weather.
- **Baseline and analysis windows**: choose a clean baseline close in time to the analysis window, recorded with the same receiver, antenna and firmware. Check the station's equipment history. The last part of the baseline, from `CALIBRATION_START` on, is held out to calibrate the thresholds.
- **`OBS_CODES`**: the signals to screen. The default is GPS L1 C/A (`1C`) and L2 P(Y) (`2W`).
- **`FALSE_ALERT_RATE`**: the fraction of clean epochs allowed to alarm. The detector thresholds are derived from it for each station and band.

The example configuration screens P034 (Albuquerque, New Mexico) against JFWS (Wisconsin) for 20–23 November 2026, using a baseline from 2–16 October 2026. It illustrates the workflow and does not assume interference occurred. To validate the method, use periods of announced interference, such as the US Federal Aviation Administration's notices (NOTAMs) for GPS interference testing. The satellite-position (ephemeris) service currently covers only 1 October 2026 onward, so choose windows within that range.

## Limitations

- Thresholds are specific to the receiver and the setting. Short calibration periods estimate rare false-alert rates only roughly.
- If the baseline contains interference, or the equipment changed between the baseline and the analysis window, the results are biased.
- Regional space weather (ionospheric scintillation) is not fully excluded by a single distant control station.
- There is no terrain or obstruction mask beyond the elevation cutoff.
- The approach is for fixed geodetic receivers. Phones and vehicles need a different approach.
- It detects suspected interference. It does not characterize the interference type, locate the source or determine its cause.

## Notes

- The SDK returns satellite IDs as `u8` from `gnss_observations` and as `i8` from `gnss_ephemeris_positions`. The notebook casts the ephemeris IDs to `u8` before joining. Remove the cast once the SDK makes the types consistent.

## Further reading

- Fors, Stenberg & Nilsson (2021), Using the Swedish CORS network SWEPOS for GNSS interference detection. *ION GNSS+ 2021*. https://doi.org/10.33012/2021.18113
- Bilich, Axelrad & Larson (2007), Scientific utility of the signal-to-noise ratio (SNR) reported by geodetic GPS receivers. *ION GNSS 2007*.
- Groves (2005), GPS signal-to-noise measurement in weak signal and high-interference environments. *NAVIGATION*. https://doi.org/10.1002/j.2161-4296.2005.tb01734.x
