# flav-data

A structured, machine-readable database of flavor physics measurements.

## Overview

**flav-data** curates experimental and theoretical results in flavor physics — branching fractions, angular observables, CP asymmetries, lepton flavor universality ratios, form factors, and more — into standardized JSON entries following a consistent naming convention and format specification.

The database covers measurements from **1992** to the present, organized by collaboration/theory group and indexed by year.

## Supported Groups

### Experimental

| Collaboration | Scope |
|---------------|-------|
| **LHCb** | B-physics, charm, electroweak at LHC |
| **ATLAS** | Higgs, B-physics, electroweak |
| **CMS** | Higgs, B-physics, electroweak |
| **Belle** | B-physics, τ physics at KEKB |
| **BaBar** | B-physics at PEP-II |
| **BESIII** | Charm, τ physics at BEPCII |
| **CDF** | B-physics at Tevatron |
| **D0** | B-physics at Tevatron |
| **HFLAV** | Heavy Flavor Averaging Group combinations |
| **LEP** | Electroweak precision at LEP |
| **PDG** | Particle Data Group world averages |

### Theoretical

| Group | Scope |
|-------|-------|
| **CLQCD** | CLQCD lattice QCD |
| **FNAL-MILC** | Fermilab Lattice and MILC lattice QCD |
| **HPQCD** | HPQCD lattice QCD |
| **JLQCD** | JLQCD lattice QCD |
| **RBC-UKQCD** | RBC and UKQCD lattice QCD |
| **LCSR** | Other light-cone sum rule calculations |
| **LQCD** | Other lattice QCD calculations |
| **QCD** | Other QCD-based calculations |

Every group in `THEOGROUP` is exposed in the navigation; the full
experimental folder list is under [Directory Structure](#directory-structure).
The database stores experimental measurements (including published HFLAV/PDG
world averages) and theoretical calculations. Form-factor parametrization
fits (`aN_FF` coefficients plus a group-level `scheme`) are primary theory
data and are imported, even when they combine lattice, LCSR, and experimental
input. Global analyses that reinterpret existing measurements —
Wilson-coefficient fits, CKM/parameter determinations, mass or coupling
bounds — are not ingested. Small calculation
groups are filed under a method folder (`theo-data/LCSR/`,
`theo-data/LQCD/`, `theo-data/QCD/`) instead of their own group folder.

## Data Format

Each paper corresponds to one JSON file with the following structure:

```json
{
    "inspire-hep": "[LHCb:2015svh](https://inspirehep.net/literature/1409497)",
    "author": "Aaij, R. and others",
    "collaboration": "LHCb",
    "title": "Angular analysis of the $B^{0}\\to K^{*0}\\mu^{+}\\mu^{-}$ decay",
    "arxiv": "[hep-ex/1512.04442v1](https://arxiv.org/pdf/1512.04442)",
    "time": "2015.12.14",
    "abstract": "...",
    "transition-mode": "semileptonic-decay",
    "data": [
        {
            "dB_I1?_0-n_0.2.dS_I1?_1-n_0.MU_I??_1+n_0.mu_I??_1+n_0": {
                "obs@1": {
                    "name": "FL",
                    "value": "0.69",
                    "type@1_error": "stat",
                    "type@1_upper": "0.035",
                    "type@1_lower": "0.036",
                    "type@2_error": "syst",
                    "type@2_upper": "0.017",
                    "type@2_lower": "0.017",
                    "q2min": "0.1",
                    "q2max": "1.1"
                },
                "obs@2": { ... }
            },
            "type@1_correlation": [[1.0, 0.06], [0.06, 1.0]]
        }
    ]
}
```

`data` is an array of groups. Each group maps one or more transition
channels to an `obs@N` object and may carry group-level `dataset` /
`scheme` strings plus a matrix whose rows follow the channel
keys, then their `obs@N` order. The channel key alone encodes the
transition; `data` stores no LaTeX. `dataset` records data sources only
(`LQCD`, `LCSR`, `QCDSR`, `pQCD`, `EXPE`, joined with `+` in that order). Groups of
form-factor expansion coefficients (`aN_FF`) must name their expansion in
`scheme` as one of `BK`, `BGL`, `BCL`, `BSZ`, `DLM`, or `MR` (full names and arXiv IDs
in the importer's `references/observable-naming.md`). Add another group for
different kinematic bins, fit choices, or datasets.

### Key Design Principles

| Principle | Rule |
|-----------|------|
| Numeric values | All strings: `"0.69"` not `0.69` |
| Errors | Component-level (`stat`, `syst`) preferred |
| Matrices | Float arrays alongside channel keys in each group, diagonal = 1.0 for correlation |
| LaTeX | Only in `title`/`abstract`; double-backslash escaping: `\\to` in JSON → `\to` in Python |
| Indentation | 4 spaces |
| Empty fields | Omit key entirely (except `arxiv` which uses `null`) |

## Naming Convention

### Channel Key: `.2.` Transitions

Represents $A + B \to C + D$ with `2` replacing the arrow. Particles are
internal pids (`<core>_<ig>_<jpc>_<serial>`); the grammar, registry,
masses, and widths are in the importer's
`references/particle-naming.md`.

| Rule | Example |
|------|---------|
| pid: content core + $I^G$ + $J^{PC}$ + serial | `dB_I1?_0-n_0` ($B^0$) |
| Particle-type order: baryon → meson → charged lepton → neutral lepton | `udb_I0?_1+n_0.2.uud_I1?_1+n_0.cC_I0-_1--_0.Ud_I2-_0-n_0` |
| Mass order within a type: heaviest → lightest | `dB_I1?_0-n_0.2.dS_I1?_1-n_0.TAU_I??_1+n_0.E_I??_1+n_0` |
| Charge order for equal masses: `+` → `-` → `0` | `uB_I1?_0-n_0.2.uS_I1?_0-n_0.MU_I??_1+n_0.mu_I??_1+n_0` |
| Antiparticles: letter case swapped in place | `Db_I1?_0-n_0.2.E_I??_1+n_0.e_I??_1+n_0` |
| Charged states: charge is part of the core | `WB_I??_1??_0.2.mu_I??_1+n_0.VMU_I??_1+n_0` |
| Neutrinos: `ve`/`vmu`/`vtau`, or generic `v`/`vBar` | `ve_I??_1+n_0`, `v` |
| Multi-step: additional `2` separators | `uud_I1?_1+n_0.uud_I1?_1+n_0.2.Z_I??_1??_0.2.MU_I??_1+n_0.mu_I??_1+n_0` |

### Observable Name: `OBS` / `OBS[condition]`

The transition is the `data` key, so `name` carries only the observable
symbol plus optional condition/method tags.

| Component | Description |
|-----------|-------------|
| `OBS` | Symbolic abbreviation (`Br`, `FL`, `ACP`, `R`, ...) |
| `condition` | Optional qualifier for multi-transition observables (`[mu/e]`) |
| `method` | Optional non-transition tag (`Vcb(CLN)`) |

**Special patterns:**
- Differences: `DeltaOBS[condition]` → $\Delta_{OBS}^{condition}$
- Ratios: `ROBS[condition]` → $R_{OBS}^{condition}$
- CKM parameters: `r`, `delta` (under the `Ub_I1?_0-n_0.2.Uc_I1?_0-n_0.Us_I1?_0-n_0` key)

### Observable Categories

| Category | Abbreviations |
|----------|---------------|
| Branching fractions | `Br`, `dBr/dq2`, `Gamma` |
| Lifetimes | `Tau` |
| Masses | `Mass`, `mass`, `DeltaMass` |
| Cross sections | `Sigma`, `dSigma/dpT`, `dSigma/deta` |
| Angular coefficients | `FL`, `S1c`–`S9`, `AFB`, `FS`, `FH`, `SS1re`–`SS5im` |
| CP asymmetries | `ACP`, `DeltaACP`, `AFB_CP`, `AFS`, `A1c`–`A9`, `AS1re`–`AS5im` |
| Optimized (P) | `P1`–`P3`, `P4p`, `P5p`, `P6p`, `P6cp`, `P8p` |
| LFU differences (`Delta`) | `DeltaFL`, `DeltaP1`–`DeltaP3`, `DeltaP4p`, `DeltaP5p`, `DeltaP6p`, `DeltaP8p` |
| Ratios | `R`, `r` |
| CKM parameters | `gammaCKM`, `r`, `delta` |

## Directory Structure

```
flav-data/
├── expe-data/
│   ├── CERN-LHCb/
│   │   └── 2015/
│   │       ├── LHCb@2015.json      # Annual index
│   │       └── 12/LHCb:2015svh.json
│   ├── HFLAV/
│   │   └── 2024/11/HeavyFlavorAveragingGroupHFLAV:2024ctg.json
│   ├── PDG/
│   │   └── 2024/08/ParticleDataGroup:2024cfk.json
│   └── ...                         # Other experimental groups
├── theo-data/
│   ├── HPQCD/                       # Large collaborations: own folder
│   └── LCSR/, LQCD/, QCD/           # Smaller calculation groups, grouped by method
├── obs-info/
│   ├── flavor.py                    # Observable naming guide
│   └── ewpo.py                      # EWPO naming guide
├── tests/
│   ├── test_importer_regressions.py
│   └── test_dashboard_ui.py
├── main.py                          # Streamlit app entry (builds all pages)
├── home.py                          # Homepage
├── flav.py                          # Dashboard renderer
└── defs.py                          # Shared definitions
```

The full Lab-Collaboration folder convention is:

| Folder | Lab | Collaboration | Notes |
|--------|-----|---------------|-------|
| `CERN-LHCb` | CERN | LHCb | |
| `CERN-ATLAS` | CERN | ATLAS | |
| `CERN-CMS` | CERN | CMS | |
| `CERN-DELPHI` | CERN | DELPHI | LEP |
| `CERN-OPAL` | CERN | OPAL | LEP |
| `CERN-LEP` | CERN | LEP | Combined LEP (ALEPH+DELPHI+L3+OPAL) |
| `CERN-NA62` | CERN | NA62 | Kaon rare decays |
| `CERN-CHARM-II` | CERN | CHARM-II | Neutrino experiment |
| `KEK-Belle` | KEK | Belle | |
| `KEK-KOTO` | KEK | KOTO | J-PARC |
| `SLAC-BaBar` | SLAC | BaBar | |
| `SLAC-SLD` | SLAC | SLD | |
| `Fermilab-CDF` | Fermilab | CDF | Tevatron |
| `Fermilab-D0` | Fermilab | D0 | Tevatron |
| `Fermilab-Tevatron` | Fermilab | Tevatron | Combined CDF+D0 |
| `Fermilab-Muong-2` | Fermilab | Muong-2 | |
| `IHEP-BESIII` | IHEP | BESIII | Beijing Spectrometer |
| `IHEP-ISTRA+` | IHEP | ISTRA+ | |
| `INFN-KLOE-2` | INFN | KLOE-2 | LNF Frascati DAΦNE |
| `BNL-E949` | BNL | E949 | K+ rare decays |
| `Cornell-CLEO` | Cornell | CLEO | CESR |
| `TRIUMF-PiENu` | TRIUMF | PiENu | |
| `PSI-SINDRUM-II` | PSI | SINDRUM-II | Mu-e conversion |
| `PSI-nTRV` | PSI | nTRV | Neutron decay electron polarization |
| `LANL-UCNA` | LANL | UCNA | |
| `NIST-aCORN` | NIST | aCORN | |
| `HFLAV` | — | HFLAV | World averages of $b$/$c$/$\tau$ properties |
| `PDG` | — | PDG | World averages of particle properties |

The Experimental registry that drives this lives in `defs.py` (`EXPEGROUP`). Each entry is a 2-tuple `(lab, group)` for the default `<Lab>-<Group>` path. A 3-tuple `(lab, group, folder_override)` is supported for groups that need a non-standard parent directory but is currently unused. To add a new group: (1) add the tuple to `EXPEGROUP`, (2) drop data into `expe-data/<folder>/<year>/<month>/...` with the standard `<group>@<year>.json` index. `main.py` generates the page automatically.

### Index File Format

Annual index files (`LHCb@2025.json`) map months to file IDs:

```json
{
    "03": ["LHCb:2025xyz"],
    "06": ["LHCb:2015svh"],
    "12": ["LHCb:2015abc", "LHCb:2015def"]
}
```

## Streamlit App

Run the interactive database viewer:

```bash
cd flav-data
streamlit run main.py
```

### Pages

| Page | Content |
|------|---------|
| **Home** | Database overview, format specification, statistics |
| **Observable** → Flavor | Channel keys, pid lookup table, observable abbreviations |
| **Observable** → EWPO | Electroweak precision observable definitions |
| **Experimental** → [Lab-Group] | Interactive dashboard with year, month, and transition-mode filters |
| **Theoretical** → [Group] | Theory group results browser |

## Contributing

See [`flav-data-importer/`](flav-data-importer/) for the complete import workflow, format specification, and validation scripts.

### Quick Start for Importing

1. **Search** — Check if the paper already exists in the annual index
2. **Retrieve** — Get metadata from InspireHEP API and arXiv API
3. **Extract** — Get data from HEPData (preferred), CDS, LHCb public pages, or PDF
4. **Build** — Construct JSON following `references/json-meta.md`
5. **Validate** — Run `python3 flav-data-importer/scripts/json-valid.py <file.json>`
6. **Index** — Update the annual index file

### Scope

| Supported | Not Supported |
|-----------|---------------|
| Experimental measurements (LHCb, CMS, ATLAS, Belle, BaBar, BESIII, ...) | Global analyses: Wilson-coefficient fits, CKM/parameter determinations, mass or coupling bounds |
| Published combinations and HFLAV/PDG world averages | Conference papers without arXiv/journal version |
| Theoretical calculations, including form-factor parametrization fits (`aN_FF` + `scheme`) | Informal non-peer-reviewed results |
| arXiv preprints and peer-reviewed papers | |

## License

This database is maintained for research purposes. Please cite the original papers when using data from this repository.
