# banff (R)

R interface to [Banff](https://github.com/StatCan/gensol-banff), software developed at Statistics Canada for statistical data editing and imputation.

> **Status: initial prototype.** Not an official Statistics Canada product. It was fully written and tested by an LLM (Claude Code), as an initial prototype and feasibility exercise. I have begun reviewing and testing it but more work is needed.

How it works: It calls the same C libraries as the official [Python `banff`](https://github.com/StatCan/gensol-banff) package, directly from R using Arrow's C interface. Alternatively, it can be run through Python banff using `reticulate`.

Validation: output is identical to Python banff on all sample programs (all 9 procedures). See [tests/](tests/).


## Install (prototype)

```r
pak::pak("colin-ww/r-banff")

# if Python banff is already installed, point to it;


# without Python banff:

# if your system (ie Windows) does not have a C compiler, install one:
install.packages("RTools")

banff_install_binaries(wheel = how to install from pypi plz!)

# Optional, for using alternate Python/reticulate mode:
system2("pip", "install banff")
install.packages("reticulate")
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

Alternatively, via Python banff/reticulate:
banff <- reticulate::some command()
res <- indata |>
  banff$donorimp(...
```

- All 9 procedures are available, same names (and aliases) as Python banff: `verifyedits`, `editstats`, `outlier`, `errorloc`,
  `deterministic`, `donorimp`, `estimator`, `prorate`, `massimp`.
- Arguments and docs mirror Python (`?donorimp`). Upstream guides: <https://statcan.github.io/gensol-banff/>.
- Vectors are fine: `edits = c("Q1 >= 0", "Q2 >= 0")`, `by = c("PROV", "NAICS")`.


## Performance

- Speed is on par with Python banff and 2–10× faster than calling Python banff from R via reticulate (see [bench/](bench/). The C log shows up in RStudio.


## Development

generation explain briefly

how.many lines r code and now many of those docs.vs actual functioning?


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

GPLv3, same as Python banff.

