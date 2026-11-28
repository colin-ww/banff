# banff (R)

R interface to [Banff](https://github.com/StatCan/gensol-banff), software developed at Statistics Canada for data editing and imputation.

> **Status: very initial and untested prototype.** Not an official Statistics Canada product. It was written and tested by an LLM (Claude Code), as an initial prototype and feasibility exercise. It still needs to be critically reviewed and tested by a human.

How it works: It calls the same C libraries as the official [Python `banff`](https://github.com/StatCan/gensol-banff) package, directly from R (no Python/reticulate).

Validation: output is identical to Python banff on all sample programs (all 9 procedures). See [tests/](tests/).

its tests?


- Install is ~30 MB, against ~340 MB for a Python banff environment.
- [Speed](bench/) is on par with Python banff and 2–10× faster than calling Python banff from R via reticulate. The C log shows up in RStudio.


## Install (prototype)

```r
pak::pak("colin-ww/r-banff")



# needs a C compiler (tiny shim); The Zone's images have gcc
# pak::pak("git::https://github.com/colin-ww/r-banff.git")         # tested
# GitLab mirror: pak::pak("git::https://<gitlab-host>/<group>/r-banff.git")

# The Zone: nothing more to do. The image's pip-installed banff 3.2.0 is found automatically.
# Elsewhere, once (official Banff 3.2.0 C libraries, sha256-pinned, no Python needed):
banff::banff_install_binaries()
# other sources: banff_install_binaries(wheel = "<path-or-url>.whl"); Artifactory/PyPI via `index =`
```


## Use

```r
res <- indata |>
  banff::donorimp(instatus = instatus, unit_id = "IDENT", by = "PROV",
           edits = "Q1 + Q2 + Q3 + Q4 - TOTAL = 0", post_edits = "Q1 + Q2 + Q3 + Q4 - TOTAL <= 0",
           min_donors = 1, percent_donors = 1, n = 1, seed = 1)

res              # <banff_result: donorimp> + dims of each output
res$outdata      # tibbles, same names as Python (`banff_call.outdata`)
res$outstatus
res$log          # C log, also echoed via message() unless options(banff::banff.quiet = TRUE)
```

- All 9 procedures are available, under Python's names and aliases: `verifyedits`, `editstats`, `outlier`, `errorloc`,
  `deterministic`, `donorimp`, `estimator`, `prorate`, `massimp`.
- Arguments and docs mirror Python (`?donorimp`). Upstream guides: <https://statcan.github.io/gensol-banff/>.
- Vectors are fine: `edits = c("Q1 >= 0", "Q2 >= 0")`, `by = c("PROV", "NAICS")`.


## Design docs

| | |
|---|---|
| [design/feasibility.md](design/feasibility.md) | findings, options (reticulate / bash / direct C / port), recommendation |
| [design/spec.md](design/spec.md) | API spec, Python → R mapping |
| [design/decisions.md](design/decisions.md) | decision log |
| [design/plan.md](design/plan.md) | phases, open questions, risks |
| [design/benchmarks.md](design/benchmarks.md) | R vs Python performance |
| [design/adoption.md](design/adoption.md) | trust, production bar, reticulate vs bindings, paths to approval, bilingual |
| [design/upstream-issues.md](design/upstream-issues.md) | draft issues for gensol-banff |


## Dev workflow

```sh
# regenerate wrappers/docs after an upstream release (reads upstream source; no import)
python3 tools/gen_procs.py <banff source or unzipped wheel>/banff/proc --version 3.2.0
Rscript -e 'roxygen2::roxygenise()'
# re-record golden fixtures (needs Python banff)
(cd <gensol-banff>/Python/sample_programs/conversion_examples && python <r-banff>/tools/make_fixtures.py .)
Rscript -e 'devtools::test()'
# benchmarks
Rscript bench/make_data.R && python bench/bench_python.py && Rscript bench/bench_r.R
```

`R/procs-generated.R` is generated. Don't hand-edit it. `src/shim.c` is hand-maintained: its `CALL_1..CALL_32` dispatch macros are mechanical, one per argument count.


## License

GPL (>= 3), same as Banff.

