# Statistical inference

The final step turns the merged histograms into **datacards** and runs limits and diagnostics with
[Combine](https://cms-analysis.github.io/HiggsAnalysis-CombinedLimit/), via the `StatInference` and
`inference` submodules. For where this sits in the pipeline see
[FLAF → walkthrough, stage 5](https://cms-flaf.github.io/FLAF/workflow/walkthrough/#stage-5-statistical-inference).

The commands below that call CMSSW/Combine tools directly run inside CMSSW, so prefix them with
`cmsEnv` — or open one Combine subshell and run several commands in it. The `law run` commands run
from the normal FLAF shell (the tasks switch to CMSSW themselves):

```sh
cmsEnv /bin/zsh        # a CMSSW+Combine subshell (or /bin/bash)
```

## 1. Create datacards

```sh
cmsEnv python3 StatInference/dc_make/create_datacards.py \
  --input  PATH_TO_SHAPES \
  --output PATH_TO_CARDS \
  --config PATH_TO_CONFIG
```

Configurations:

- Resonant X→HH→bb̄ττ, Run 2: `x_hh_bbtautau_run2.yaml` in
  [`StatInference/config/`](https://github.com/cms-flaf/StatInference/tree/main/config).
- Non-resonant HH→bb̄ττ, Run 3: `config/Datacards/hh_bbtautau_run3_nonres.yaml` in this repository,
  built through the law chain (`CreateDatacardsTask`) rather than by hand; see
  [`config/Datacards/README.md`](https://github.com/cms-flaf/HH_bbtautau/blob/main/config/Datacards/README.md).

## 2. Run limits

**Resonant** (a scan over mass points):

```sh
law run PlotResonantLimits --version dev --datacards 'PATH_TO_CARDS/*.txt' --xsec fb --y-log
```

Hints:

- add `--workflow htcondor` to submit to the batch system (local by default);
- add `--remove-output 4,a,y` to clear previous outputs;
- add `--print-status 0` to get the workflow status and the output file name;
- background and options: the [cms-hh inference documentation](https://cms-hh.web.cern.ch/tools/inference/).

**Non-resonant** (the HH signal-strength limit `r` at the SM point per era and combined, through the law chain):

```sh
law run NonResonantLimitsTask --version <version> --era Run3_2022EE --workflow local
```

It builds the datacards if needed and writes `limits.json`, blinded unless `--unblinded`; see
`config/Datacards/README.md`. The HH physics model is the card's `hh_model`, dhi's
`hh_model_NNLOFix_13p6` for now (to move to CWS, cms-flaf/StatInference#47). The integration CI's
card sets
`allow_no_background` and `allow_incomplete_limits` (with `allow_zero_integral` on its Asimov
`data_obs`), so a bin left without background, or a fit left unfinished, by its few events does
not stop the chain.

## 3. Pulls & impacts

```sh
PlotPullsAndImpacts --version dev --datacards "PATH_TO_CARDS/<one_card>.txt" \
  --hh-model NO_STR --parameter-values r=1 --parameter-ranges r,-100,100 \
  --method robust --PlotPullsAndImpacts-order-by-impact True --mc-stats True \
  --PullsAndImpacts-custom-args="--expectSignal=1"
```

!!! warning "Do pulls per mass point"
    Run pulls & impacts on a **single** datacard (one mass point) at a time — not on a glob of
    `*.txt`. Add `--remove-output 4,a,y` to clear previous outputs and `--print-status 0` to find
    the output file name.
