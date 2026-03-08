# Quick Start

## Prerequisites

- Python 3.9+
- Mullvad VPN client with CLI access
- `mtr` installed on your system

## Installation

```bash
pip install -r requirements.txt
```

For development tools:

```bash
pip install -r requirements-dev.txt
```

## First Run

```bash
python mullvad_speed_test.py --help
```

Interactive mode:

```bash
sudo python mullvad_speed_test.py --interactive
```

Non-interactive mode:

```bash
sudo python mullvad_speed_test.py --non-interactive --location "Paris, France" --default-lat 48.8566 --default-lon 2.3522 --no-open-results
```

## Runtime Outputs

Generated files are stored in `runtime/`:
- logs
- SQLite database
- geocoding cache
