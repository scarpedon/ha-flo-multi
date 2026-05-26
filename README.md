# Flo (multi-meter fix) — HACS Custom Integration

A drop-in replacement for the built-in Home Assistant **Flo** integration that fixes per-device consumption reporting when multiple Flo meters share a single location.

## The problem

The built-in `flo` integration calls the Flo API's `/water/consumption` endpoint without a `macAddress` filter. When a location has two or more meters, the API returns an **aggregate total for the whole location**, so every device's "Today's water usage" sensor shows the same combined number instead of its own individual usage.

## The fix

This integration passes each device's MAC address when querying consumption data, so each meter reports its own usage independently.

The change is minimal and surgical: a `_PatchedWater` subclass (see `coordinator.py`) overrides `get_consumption_info` to forward the `macAddress` query parameter. The rest of the integration is identical to the upstream built-in.

## Installation via HACS

1. In HACS → **Integrations** → ⋮ menu → **Custom repositories**
2. Add `https://github.com/scarpedon/ha-flo-multi` as category **Integration**
3. Search for **Flo (multi-meter fix)** and install
4. Restart Home Assistant
5. If you have the built-in Flo integration configured, remove it and re-add via **Settings → Devices & Services → Add Integration → Flo** — the custom component takes over the `flo` domain automatically

## Manual installation

Copy `custom_components/flo/` into your `config/custom_components/` directory and restart Home Assistant.

## Compatibility

Requires Home Assistant 2024.1 or later. Uses `aioflo==2021.11.0` (same as the built-in).
