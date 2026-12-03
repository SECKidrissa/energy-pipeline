# energy-pipeline

Builds one hourly table that joins the electricity consumption and production of
Provence-Alpes-Côte d'Azur with the weather in Marseille.

## Data sources

Frozen copies are stored in `data/frozen/` (committed, so everyone works on the same data):

| File | Content | Source |
|---|---|---|
| `consumption_paca.csv` | Consumption and production in PACA, every 15 or 30 min, since November 2024 (MW), `;` separator | ODRÉ, éCO2mix regional open data |
| `weather_marseille.csv` | Temperature, wind speed and humidity in Marseille, every hour | Open-Meteo |

## Installation

Requires Python 3.11 or newer.

**With uv (recommended)**

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh   # Windows: see https://docs.astral.sh/uv/
uv sync
uv run python check_setup.py
```

**With conda**

```bash
conda create -n mlops python=3.12 -y
conda activate mlops
python -m pip install --upgrade pip
pip install -e . --group dev
python check_setup.py
```

Conda users: drop the `uv run` prefix in the commands below.

## Usage

```python
import pandas as pd
from energy_pipeline.config import load_config
from energy_pipeline.transform import clean_consumption, clean_weather, build_hourly_table

config = load_config()
consumption = pd.read_csv(config.data_dir / "frozen" / "consumption_paca.csv", sep=";")
weather = pd.read_csv(config.data_dir / "frozen" / "weather_marseille.csv")
hourly = build_hourly_table(clean_consumption(consumption), clean_weather(weather))
```

Settings (data folder, region, coordinates) are in `config.toml`. The data folder can be
overridden with the `DATA_DIR` environment variable.

## Checks

```bash
uv run ruff check   # static analysis
uv run pytest       # tests
```

## Output columns

One row per hour, times in UTC.

| Column | Meaning | Unit |
|---|---|---|
| `timestamp` | Start of the hour, UTC | datetime |
| `consumption_mw` | Mean electricity consumption in PACA over the hour | MW |
| `solar_mw` | Mean solar production | MW |
| `wind_mw` | Mean wind production | MW |
| `hydro_mw` | Mean hydroelectric production | MW |
| `thermal_mw` | Mean thermal (fossil) production | MW |
| `temperature_c` | Air temperature at 2 m in Marseille | °C |
| `wind_kmh` | Wind speed at 10 m in Marseille | km/h |
| `humidity_pct` | Relative humidity at 2 m in Marseille | % |

## Project structure

```
config.toml              settings
src/energy_pipeline/     code (config.py, transform.py)
tests/                   automatic checks
notebooks/               exploration only (archive)
data/frozen/             frozen copy of the data
```
