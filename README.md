# NASA Space Apps 2022 — Give the Sun a Voice

Python notebooks from the 2022 NASA Space Apps Challenge project **Give the Sun a Voice**. The team built a space-weather display around Parker Solar Probe and GOES data so younger audiences could connect solar activity with effects on Earth.

This repository keeps Nathan Hicks’s notebook work from that project: GOES alert status and X-ray flare time series, a Parker Solar Probe sonification player, and a WISPR FITS → PNG → GIF pipeline.

Original team repository: [gitlab.com/godotuniverse/give-the-sun-a-voice](https://gitlab.com/godotuniverse/give-the-sun-a-voice)

## What is in this repo

| Notebook | Role |
| --- | --- |
| [`notebooks/alert_status_and_time_series.ipynb`](notebooks/alert_status_and_time_series.ipynb) | Loads GOES proton and X-ray flare JSON, plots flare flux ratio over time, and sketches a solar-storm status gauge. |
| [`notebooks/parker_sonification.ipynb`](notebooks/parker_sonification.ipynb) | Plays the stored sonification WAV with PyAudio. |
| [`notebooks/wispr_stream.ipynb`](notebooks/wispr_stream.ipynb) | Scrapes WISPR L3 FITS listings, renders frames as PNG, and writes an animated GIF. |

Saved cell output in these notebooks is from the original 2022 runs. Some cells still show errors from that session (for example a missing flare index, Plotly MIME rendering, PyAudio playback interrupt, and WISPR `vmin`/`vmax` failures). The analysis code is unchanged aside from the path updates below.

## Artifacts

WISPR time-lapse produced by the imaging pipeline:

![Parker Solar Probe WISPR animation](artifacts/parker_animated.gif)

Sonification clip used by the audio player: [artifacts/audio.wav](artifacts/audio.wav)

Pipeline sketches:

- [artifacts/sketch_data_processing_pipeline.pdf](artifacts/sketch_data_processing_pipeline.pdf)
- [artifacts/sketch_parker_solar_app.pdf](artifacts/sketch_parker_solar_app.pdf)

## Repository layout

```
.
├── README.md
├── .gitignore
├── notebooks/
│   ├── alert_status_and_time_series.ipynb
│   ├── parker_sonification.ipynb
│   └── wispr_stream.ipynb
├── data/
│   ├── proton.json
│   ├── xrays-flares.json
│   ├── data.json
│   └── dn_ephe-l2-orb1m_g17_d20220901_v0-0-3.nc
└── artifacts/
    ├── parker_animated.gif
    ├── audio.wav
    ├── sketch_data_processing_pipeline.pdf
    └── sketch_parker_solar_app.pdf
```

- `data/proton.json` and `data/xrays-flares.json` are the GOES JSON files read by the alert notebook.
- `data/data.json` is a 1024×960 numeric grid (about 17.7 MB) stored with the original upload. The notebooks in this repo do not load it.
- `data/dn_ephe-l2-orb1m_g17_d20220901_v0-0-3.nc` is a GOES-17 NetCDF file from the original upload. The notebooks in this repo do not load it.

## Path updates

The notebooks originally assumed a working directory at the repository root. After the move into `notebooks/`, these relative paths were updated so the same files still resolve:

| Notebook | Previous path | Current path |
| --- | --- | --- |
| `alert_status_and_time_series.ipynb` | `./data/` | `../data/` |
| `parker_sonification.ipynb` | `./artifacts/Sonification/audio.wav` | `../artifacts/audio.wav` |
| `wispr_stream.ipynb` | `./artifacts/WISPR/` | `../artifacts/` |

Run the notebooks with `notebooks/` as the working directory (Jupyter’s default when a notebook is opened).

## How to run

Python 3.9 was used for the original notebooks. Install the packages imported in the notebooks:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install pandas matplotlib plotly pyaudio astropy beautifulsoup4 requests imageio numpy jupyter
```

`wave`, `json`, `os`, and `pathlib` are in the Python standard library. PyAudio also needs PortAudio on the host system.

Then start Jupyter and open a notebook from `notebooks/`:

```bash
jupyter notebook notebooks/
```

Notes:

- The alert notebook reads local files under `../data/`.
- The sonification notebook plays `../artifacts/audio.wav` through the default audio device.
- The WISPR notebook downloads FITS files from [wispr.nrl.navy.mil](https://wispr.nrl.navy.mil/data/rel/fits/L3/), writes temporary PNGs into `../artifacts/`, then writes `../artifacts/parker_animated.gif`.

## Credits

Give the Sun a Voice was a 2022 NASA Space Apps team project. Members listed on the original repository:

- Aaren Lai
- Budi Prasetya
- Nathan Hicks
- Shira Rubin
- Sunshine Eversull
- Zach Syver

Team submission page: [Give the Sun a Voice](https://2022.spaceappschallenge.org/challenges/2022-challenges/creative-data-display/teams/give-the-sun-a-voice/project/)

Challenge: [Creative Data Display with the Parker Solar Probe](https://2022.spaceappschallenge.org/challenges/2022-challenges/creative-data-display/)
