<h1 align="center">Filter cHPI Artifacts from Raw MEG Data</h1>

<p align="center">
  Removes continuous head-position-indicator (cHPI) and optionally power-line noise from raw MEG data with MNE-Python mne.chpi.filter_chpi, with before/after PSD plots and an HTML report.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.962"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.962-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Removes continuous head-position-indicator (cHPI) and optionally power-line noise from raw MEG data with MNE-Python mne.chpi.filter_chpi, with before/after PSD plots and an HTML report.**

Uses MNE's iterative-fitting cHPI filter (`mne.chpi.filter_chpi`), recommended over notch filtering because cHPI signals are modulated by head movement, to remove the coil frequencies (and line noise when `include_line` is true) from the continuous data. Use it on recordings acquired with cHPI coils active, before further preprocessing. Without cHPI information the App stops with an error message in `product.json`, unless `allow_line_only` is set, in which case only line noise is removed.

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/raw` |
| **Outputs** | `neuro/meeg/mne/raw` · `report/html` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 4 CPUs · 20 GB memory · 2 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.962](https://doi.org/10.25663/brainlife.app.962) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `mne` | `neuro/meeg/mne/raw` | yes | Raw MEG data in MNE FIF format recorded with cHPI coils active. Must contain cHPI information unless `allow_line_only` is true. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/raw` (tag `chpi-filtered`) | Raw MEG data with cHPI (and line) noise removed (`raw.fif`). |
| `out_figs` | — | Power spectral density plots before and after filtering (`psd_before.png`, `psd_after.png`); not archived, shown in `product.json`. |
| `out_report` | `report/html` | HTML report comparing original and filtered data (`report.html`). |

<details>
<summary><b>Parameters</b> (5)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `include_line` | boolean | `true` | If true, also filter line (powerline) noise, in addition to cHPI. The default applies only when the key is absent; a blank value is read as `None` (falsy), which turns line filtering off. |
| `t_step` | number | `0.01` | Time step to use for cHPI amplitude estimation, in seconds. The default applies only when the key is absent; a blank value is not replaced by it and makes the App crash with an uncaught `TypeError`. |
| `t_window` | string | `auto` | Time window to use to estimate the amplitudes, in seconds, or "auto" for MNE's automatic window selection. The default applies only when the key is absent; a blank value makes the App crash with an uncaught `TypeError`. |
| `ext_order` | number | `1` | The external order for SSS-like interference suppression; the SSS bases are used as projection vectors during fitting (integer). The default applies only when the key is absent; a blank value makes the App crash with an uncaught `TypeError`. |
| `allow_line_only` | boolean | `false` | If true, allow filtering line noise only, even when no real cHPI information is present. A blank value is read as `None` (falsy), i.e. the same as `false`. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

Open the App at [doi.org/10.25663/brainlife.app.962](https://doi.org/10.25663/brainlife.app.962), select the raw MEG data (`mne`) from your project, set the parameters and press **Execute**. The results are saved to your project: the filtered data as `neuro/meeg/mne/raw` (tag `chpi-filtered`) and the QC report as `report/html`; the PSD figures are shown on the process page. Review the before/after PSD plots in the report to confirm that the cHPI coil frequencies (and line noise, if enabled) are gone from the filtered spectrum.

### Locally

You need [Singularity/Apptainer](https://apptainer.org/); the App runs in `brainlifemeeg/mne:1.12.1`, which `main` pulls from Docker Hub.

1. Clone this repository with its submodule:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/filter-chpi.git
   cd filter-chpi
   ```

2. Create `config.json` with the path to your input and the parameters:

   ```json
   {
       "mne": "/path/to/sub-01_task-example_raw.fif",
       "include_line": true,
       "t_step": 0.01,
       "t_window": "auto",
       "ext_order": 1,
       "allow_line_only": false
   }
   ```

3. Run the App:

   ```bash
   ./main
   ```

## Configuration Parameters

| key | type | default | description |
|---|---|---|---|
| `mne` | string | required | Path to the input raw MEG data file (`.fif`) recorded with cHPI coils active. Must contain cHPI information unless `allow_line_only` is true. |
| `include_line` | boolean | `true` | If true, also filter line (powerline) noise, in addition to cHPI. The default applies only when the key is absent; a blank value is read as `None` (falsy), which turns line filtering off rather than selecting `true`. |
| `t_step` | number | `0.01` | Time step to use for cHPI amplitude estimation, in seconds (0.01 = 10 ms). The default applies only when the key is absent; a blank value is not replaced by it and makes the App crash with an uncaught `TypeError` (`float(None)`). |
| `t_window` | string | `"auto"` | Time window to use to estimate the amplitudes, in seconds, or `"auto"` for MNE's automatic window selection. The default applies only when the key is absent; a blank value makes the App crash with an uncaught `TypeError` (`float(None)`). |
| `ext_order` | number | `1` | The external order for SSS-like interference suppression; the SSS bases are used as projection vectors during fitting (integer). The default applies only when the key is absent; a blank value makes the App crash with an uncaught `TypeError` (`int(None)`). |
| `allow_line_only` | boolean | `false` | If true, allow filtering line noise only, even when the input has no real cHPI information. If false and no cHPI information is found, the App fails cleanly (with an error in `product.json`, not a crash). A blank value is read as `None` (falsy), i.e. the same as `false`. |

## Local Testing

Outside the container, you need an environment with MNE-Python and matplotlib, and the `brainlife_utils` submodule checked out.

```bash
# Update config.json with your data path
# Then run:
python main.py
```

## Technical Details

### cHPI Filtering

`mne.chpi.filter_chpi` fits and subtracts the cHPI coil signals (and, optionally, line noise)
directly from the continuous data using an iterative method, rather than a fixed notch filter —
this handles the fact that cHPI amplitudes vary over time as the head moves relative to the coils.
Requires the raw data to be preloaded and to carry real cHPI channel/frequency information (present
whenever cHPI coils were switched on during acquisition); operates in place on the loaded data.

### Power Spectral Density (PSD)

The report includes PSD plots for both the original and filtered data — the cHPI coil frequencies
(and line-noise frequency and its harmonics, if `include_line` is set) should be visibly reduced in
the "after" plot.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Filter cHPI Artifacts from Raw MEG Data. brainlife.io App. [doi:10.25663/brainlife.app.962](https://doi.org/10.25663/brainlife.app.962)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Maximilien Chaumon (https://github.com/dnacombo)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
