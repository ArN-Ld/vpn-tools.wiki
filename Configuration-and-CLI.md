# Configuration and CLI

## Common Options

- `--location`: reference location
- `--protocol`: `WireGuard` or `OpenVPN`
- `--max-servers`: maximum servers to test
- `--max-distance`: distance cap in km
- `--non-interactive`: disable prompts
- `--default-lat` and `--default-lon`: fallback coordinates
- `--db`: database path (default: `runtime/mullvad_results.db`)
- `--no-open-results`: skip end prompt to open report

## Examples

```bash
python mullvad_speed_test.py --location "Tokyo, Japan" --max-servers 15
```

```bash
python mullvad_speed_test.py --protocol OpenVPN --max-servers 10
```

```bash
python mullvad_speed_test.py --non-interactive --location "Berlin, Germany" --default-lat 52.52 --default-lon 13.405
```

## Notes

- Wrapper scripts exist at repo root for compatibility.
- Source code is under `src/vpn_tools/`.
