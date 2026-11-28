# Star Simulator

An interactive stellar simulator built for **teaching and beauty**: pick a
star's mass and metallicity and watch it live — an HR diagram tracks where it
is, a composition panel shows its changing interior, and a real-time 3D
rendering shows a plausible stellar surface and corona.

Guiding value: **real data and real science, with approximation only where
necessary.** See [`STAR_SIM_SPEC.md`](./STAR_SIM_SPEC.md) for the full design;
[`CLAUDE.md`](./CLAUDE.md) for the short operational notes.

> **Status: feature-complete for the current scope (Phases 1–5).**
> The data layer is the live `MISTProvider`: real MESA/MIST v2.5 tracks over a 2D
> **(mass × [Fe/H])** grid, interpolated **at fixed evolutionary point** (EEP, not
> age — spec §6). Drag mass or [Fe/H], or scrub age, and the star evolves. The 3D
> star is a fragment shader where every visual is a real number from the state
> (spec §7): blackbody color, granulation, limb darkening and a corona (the
> corona is evocative, not predictive). Around it sit the HR diagram, a
> composition panel, real MESA interior profiles, synthetic spectra and SED,
> endgames (white dwarf, Wolf-Rayet, supernova and remnant), binary and
> co-evolution views, cluster isochrones, an observer's CMD, asteroseismology and
> a habitable-zone band. Most extra panels need an optional dataset (see
> *Optional: additional datasets*) and show an honest "no data" note without it.
> `StubProvider` remains a data-free fallback. Detail: `CLAUDE.md` and
> `docs/plans/ROADMAP.md`.

## Architecture in one sentence

Everything the user sees is a function of a single `StellarState`, produced only
through a `StellarStateProvider`. Swapping the data source (Stub → MIST → live
solver) changes nothing downstream. This boundary is non-negotiable (spec §3).

```
controls ─▶ FastAPI /state ─▶ Provider.state_at() ─▶ StellarState ──┐
         └▶ FastAPI /track ─▶ Provider.track()    ─▶ [StellarState] ─┤
                                                                     ├─▶ HR diagram (track + marker)
                                                                     ├─▶ 3D star
                                                                     └─▶ composition panel
```

Both endpoints emit the *same* `StellarState` shape; `/track` is just the whole
evolutionary curve (age-independent), so the HR diagram and composition panel
fetch it once per (mass, [Fe/H]) and move their marker as age scrubs.

## Run it

Requires **Python 3.11+** ([python.org/downloads](https://www.python.org/downloads/);
on Windows tick "Add Python to PATH" in the installer), a browser, and internet on
the first run.

### Get the code

Either `git clone https://github.com/BoykoNeov/star-sim` and `cd star-sim`, or on
the GitHub page use **Code → Download ZIP** and unzip it. All commands below run
from that folder.

### One click (easiest)

- **Windows:** double-click **`start.bat`**.
- **macOS / Linux:** run **`./start.sh`** from the repo root.

That's it. The first run creates the Python environment, installs the
dependencies, and downloads the MIST stellar grids (~180 MB) — so it takes a
couple of minutes and needs internet. If MIST's site has moved and that download
fails, the launcher automatically falls back to the pre-baked copy hosted on this
repo's GitHub Releases (~450 MB). Every run after that starts in a second or
two. Your browser opens to the app automatically; **close the launcher window
(or press Ctrl+C) to stop the server.** Double-clicking again while it's already
running just reopens the browser tab.

### Manual (if you prefer the terminal)

From the repo root:

```bash
cd backend
python -m venv .venv
. .venv/Scripts/activate          # Windows;  on macOS/Linux: . .venv/bin/activate
pip install -e ".[dev]"
python -m star_sim.fetch_mist     # one-time: discover + fetch MIST grids (~180 MB) into data/
uvicorn star_sim.api:app --reload
```

Either way, open **http://127.0.0.1:8000**. FastAPI serves both the JSON API and
the frontend. Drag the **mass** slider — color and size should transform
dramatically (cool red dwarf → hot blue giant) — and scrub **age** to walk the
star along its evolutionary track.

The `fetch_mist` step *discovers* the current MIST download location rather than
hard-coding it (spec §6 — the host and version have already drifted). Without
the grids, `/state` answers `503` pointing back at that command and `/health`
still reports liveness; swap `PROVIDER` to `StubProvider()` in `backend/star_sim/api/__init__.py` for a
fully data-free run. Prefer a faster download over discovery? Run
`python -m star_sim.fetch_mist_baked` instead — see below.

### Optional: additional datasets

The MIST fetch above is all the core app needs. Several extra panels use their
own datasets, fetched separately (each panel degrades to an honest "no data"
placeholder if you skip it — nothing crashes). Most have a **pre-baked fast
path** — a plain HTTPS download of a small, sha256-verified derived artifact
from this repo's [GitHub Releases](https://github.com/BoykoNeov/star-sim/releases),
instead of the raw multi-GB source grids each feature is built from:

```bash
python -m star_sim.fetch_mist_baked      # the full MIST [Fe/H]×rotation axis (~450 MB) — an alternative to fetch_mist
python -m star_sim.fetch_posydon_baked   # co-evolving binary tracks (/binary_track) — the full 8-metallicity axis
python -m star_sim.fetch_koester_baked   # white-dwarf spectra (/wd_spectrum) — Koester DA + TMAP
python -m star_sim.fetch_powr_baked      # Wolf-Rayet wind-emission spectra (/wr_spectrum)
python -m star_sim.fetch_coelho_baked    # [alpha/Fe] spectrum what-if (#alpha-toggle)
python -m star_sim.fetch_gotberg_baked   # binary-stripped-star spectra (/stripped_spectrum)
python -m star_sim.fetch_helium_baked    # initial-helium (Y) HR overlay (/helium, #helium-toggle)
python -m star_sim.fetch_alpha_baked     # alpha-enhanced (equivalent-Z) HR overlay (/alpha, #alpha-track-toggle)
python -m star_sim.fetch_bpass_baked     # coeval-population overlay (/population, /population_hrd)
python -m star_sim.fetch_mist_iso_baked  # cluster-isochrone HR overlay (/isochrone)
```

Each is a **derived artifact** — a compact, resampled/re-serialized cube or cache
built from that source's public data, not a verbatim copy — hosted under this
project's own redistribution call (only POSYDON carries an explicit CC-BY grant;
the others don't have one, see `docs/memory/star-sim-hosted-data-assets.md` and
each module's docstring for the citation to use). MIST's is the one worth
knowing about even if you don't need speed: MIST's raw EEP tracks carry ~80
text columns of which this app reads ~40, so the baked cache is ~27x smaller
than mirroring the raw grid (43-47 MB per [Fe/H]×rotation bucket vs ~1.2 GB) —
see `backend/scripts/bake_mist_standalone.py`'s docstring for how. The last two
(`fetch_helium_baked`/`fetch_alpha_baked`) are the exception to the "derived from
a third party's public data" framing — they're **self-run MESA output**, this
project's own computed tracks (the same class of artifact as MIST, which is
itself published MESA output), so they carry no third-party redistribution
question at all. The MESAProvider *validation* grids (the bearums tracks, cross-
checked against MIST) are the one dataset with **no** pre-baked shortcut — those
are third-party and stay unhosted; regenerate them from the self-run Docker
recipe (`backend/docs/mesa_solar_recipe.md`). The other `fetch_*.py` modules under
`backend/star_sim/` document the from-source recipe if you'd rather not depend
on this repo's releases.

Don't want to remember module names? `pip install -e .` puts a **`star-sim-fetch`**
command on your path; run it with no arguments for the catalogue of all 21 fetchers
(pre-baked and from-source, one line each), then `star-sim-fetch mist-baked --feh p000`
for any of them — each fetcher's own flags are passed straight through, and
`python -m star_sim.fetch_<name>` keeps working exactly as before.

## Test

```bash
cd backend
pytest                              # data-gated tests skip when a grid is absent
ruff check star_sim tests scripts   # the same narrow lint net CI runs
```

The tests encode the spec's §10 sanity checks (the Sun renders at 1 M☉; the
ZAMS luminosity spread covers ~9 orders of magnitude). Keep them when you swap
in a real provider — they become the regression test for that swap.

CI (`.github/workflows/ci.yml`) runs exactly that on a clone with **no data**: the
architecture table, the polytrope/supernova/Roche invariants and the stub anchors
run for real; everything that needs a grid must *skip*, never fail. Tests that read
raw MIST `.track.eep` files as ground truth carry `requires_mist_raw_tracks` — the
hosted `fetch_mist_baked` download is cache-only and skips them. The measured limits
of the physics live in `docs/plans/science-hurdles.md`.

## Layout

```
start.bat              # one-click launcher (Windows)
start.sh               # one-click launcher (macOS / Linux)
backend/
  star_sim/
    state.py           # StellarState dataclass (the §3 spine)
    provider.py        # StellarStateProvider Protocol + ProviderDataMissing (the boundary)
    providers/
      mist/            # live provider (package): real MIST v2.5 tracks, EEP-fixed 2D (mass × [Fe/H]) interp
      mesa.py          # second provider (offline MESA output), used to validate MIST
      stub.py          # data-free fallback: physically-flavored, no external data
      _vendor/         # MIST's own read_mist_models.py parser (vendored, §6)
    api/               # FastAPI routers (spine, interiors, spectra, binaries, ensembles, observer); PROVIDER in __init__.py is the single swap point
    fetch_*.py         # build-time dataset fetchers (see "Optional: additional datasets")
    structure.py spectra.py supernova.py binary.py isochrone.py ...  # sibling modules that bypass the provider (see CLAUDE.md)
  tests/               # §10 sanity checks (data-gated tests skip when grids absent)
frontend/
  index.html
  src/*.js             # no bundler: main.js owns state; star.js = §7 shader; hr/comp/structure/spectrum/sed/cmd/... = panels; color.js = Planck→CIE→sRGB
  tests/               # DOM-free helper tests, run with `node --test`
data/                  # downloaded grids (gitignored; fetched at build time)
docs/                  # plans, roadmap, per-topic notes
```

## License

Star Simulator is licensed under the **Apache License, Version 2.0** — you are
free to use, modify, and redistribute it, including in derivative and commercial
works. The one obligation is **attribution**: keep the [`NOTICE`](./NOTICE) file
(which credits the original author, Boyko Neov) in any redistribution or
derivative work, per Section 4(d) of the license. See [`LICENSE`](./LICENSE) for
the full text.

One bundled third-party file, `read_mist_models.py` (the MIST track parser), is
MIT-licensed by Jieun Choi — see [`NOTICE`](./NOTICE). The stellar-evolution and
spectral data grids the app downloads at build time are **not** part of this
repository and carry their own upstream licenses.
