# Rural Know-How Chronicler · ARA 5987

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5987/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5987/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Rural Know-How Chronicler logo">

**Diary of property stories and memory.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Diary of property stories and memory. The demo is offline and deterministic: same input, same output, every time.

- Write the field diary while it is warm: rain, germination, harvest and the fix you will thank yourself for next season.
- Recipes, sayings, weather signs and old photos are the property's memory: write them down before they belong only to whoever remembers.
- Progress is information, not pressure: a slower field week is data for the plan, and the season sets the pace before any deadline. For animal, pest, health or emergency decisions, seek a qualified professional or emergency services.
- Everything stays on this device: export a local JSON backup you control; nothing about your property, animals, customers or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:59870> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Field events to record (rural know-how entries)** = `58.0`
- **Already recorded** = `14.5`
- **Recorded per week** = `3.0`
- **Weeks of the retrospective** = `8.0`

Outputs:

- **Still to record**: `43.5`
- **Needed per week**: `5.44`
- **Projected recorded**: `38.5`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara5987 demo
Rural Know-How Chronicler
{"agent": "ara5987", "name": "Rural Know-How Chronicler", "inputs": [58.0, 14.5, 3.0, 8.0], "result": [43.5, 5.44, 38.5, 25.0]}
$ ./bin/ara5987 calculate 58.0 14.5 3.0 8.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara5987","port":59870}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your property, crops, animals and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. It does not replace a qualified agronomist, veterinarian or emergency services, gives no personalized agronomic or veterinary recommendation and promises no yield or price. Animal handling, pests, health and emergencies are educational only. Recipes, sayings, weather signs and old photos are the property's memory: write them down before they belong only to whoever remembers.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (59xx · Field, Agriculture & Rural Life).
