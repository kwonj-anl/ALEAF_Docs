# GPU Solvers (cuOpt and MadNLP)

A-LEAF solves with CPLEX or HiGHS on the CPU. Two optional NVIDIA GPU solvers are available for large models:

- **cuOpt**: NVIDIA's PDLP first-order solver, LP only.
- **MadNLP**: GPU interior-point solver, used through ExaModels.

A GPU solver is active only when its Julia packages are loaded with A-LEAF; the default environment is CPU-only and does not download the CUDA stack. Both need Julia 1.12 or later. For batch launch see also [Running on a cluster](../models/Operation/Operation_Execution_and_Run_Modes.md#running-on-a-cluster).

## Selecting the solver

Set `solver_name` (`Simulation Setting`, cell `B13`) to `CPLEX`, `HiGHS`, `cuOpt` or `MadNLP` (bundled `CPLEX`). Parameters come from the matching sheet (`CPLEX Setting`, `HiGHS Setting`, `cuOpt Setting`, `MadNLP Setting`), whose `solver_direct_mode_flag` must stay `FALSE` except for CPLEX ([Solver sheets](./ALEAF_Simulation_Setting_File.md#11-solver-sheets)). CPU solvers need no GPU packages:

```
julia --project=. execute_ALEAF.jl ALEAF_Simulation_Setting_NorthAmerica_Internal
```

## cuOpt

cuOpt solves LPs only. The expansion model has integer builds unless `Integrality = FALSE` is set for those technologies in `Gen Technology`; the operation model is already an LP.

### Setup

Needs an NVIDIA GPU (a GPU node on a cluster), `julia` on the `PATH`, and the cuOpt 26.10 runtime (the folder with `libcuopt_mathopt.so`; a shared cluster runtime is enough). The `cuOpt` Julia package (`0.5`) is an optional dependency outside the default environment and works only with cuOpt 26.10; another release fails at load with "Incompatible cuOpt library version".

1. Set `solver_name = cuOpt` and `Integrality = FALSE` for integer-build technologies.
2. On a GPU node, from the repository root:

   ```
   CUOPT_LIB_DIRS=/path/to/cuopt/lib ALEAF_SETTING=ALEAF_Simulation_Setting_NorthAmerica_Internal bash run_cuopt.sh
   ```

   Both variables are required. The script runs each case in its own process ([below](#running-one-case-per-process)).
3. For a batch job, set `MODE="cuopt"`, `SETTING` and `CUOPT_LIB_DIRS` in `submit_ALEAF.pbs`, use `select=1:ngpus=1`, add `#PBS -q gpu`, and `qsub submit_ALEAF.pbs`.

The first run in a clone builds `env-cuopt/` (a few minutes, once). It is seeded from `Manifest.toml` and keeps every package version, so GPU runs match CPU runs with `cuOpt` added, and `CPLEX_STUDIO_BINARIES` is normally not needed (set it only if building the CPLEX interface fails, for example in a fresh Julia depot). Run `bash run_cuopt.sh` once interactively before a batch to warm it up. `env-cuopt/` is rebuilt when the `cuOpt` compat bound in `Project.toml` changes; `rm -rf env-cuopt` forces a rebuild (it touches nothing else).

Before the cases, `run_cuopt.sh` checks that the cuOpt extension is loaded (needed for the GPU memory reclaim between expansion rounds) and prints free and total GPU memory; `ALEAF_SKIP_PREFLIGHT=1` skips this.

To launch yourself, load `cuOpt` before A-LEAF in the same session with the cuOpt libraries on `LD_LIBRARY_PATH` (`execute_ALEAF.jl` does not load it):

```
using cuOpt
using ALEAF
ALEAF.run_ALEAF(; master_setting_file_name = ENV["ALEAF_SETTING"])
```

### Running one case per process

cuOpt returns GPU memory to the system only when the Julia process exits, so one process running many cases can fail mid-batch with a `cuOptSolve` error. `run_cuopt.sh` lists the `Run_Flag` cases and starts a fresh Julia process per case with `ALEAF_CASE_ID` set to its case number (the `Simulation Configuration` column header). Each case gets the full GPU, a failed case does not stop the rest, and the 1-2 minute start-up per case is small next to the solve. With `ALEAF_CASE_ID` unset (as with CPLEX and HiGHS), all `Run_Flag` cases run in one process; set to a non-`Run_Flag` case, nothing runs.

### `cuOpt Setting` parameters

Bundled: PDLP (`method = 1`), `crossover = FALSE`, and `1e-4` for `absolute_primal_tolerance`, `relative_primal_tolerance`, `absolute_dual_tolerance`, `relative_dual_tolerance`, `absolute_gap_tolerance` and `relative_gap_tolerance`. With `crossover = FALSE` the solution is interior (non-vertex) and duals are approximate; `TRUE` gives accurate prices but solves slower.

### Prices (LMP and reserve clearing prices)

cuOpt runs write `LMP` and `RCP_RU`, `RCP_RD`, `RCP_Spin`, `RCP_NSpin`, `RCP_FU`, `RCP_FD` to `*__market_EXP.csv` and `*__market_OP.csv`:

- **Approximate.** First-order duals at `1e-4` tolerance differ from simplex prices; for price-sensitive work compare with CPLEX or HiGHS and tighten the dual and gap tolerances.
- **LP only.** With any `Integrality` flag set, cuOpt returns no duals.
- **Source.** Duals and reduced costs come from the `cuOpt` package (`0.5`+). Inequality duals are not clipped to their sign, so small wrong-sign values can appear.

## MadNLP

Activates when `ExaModels`, `MadNLP`, `MadNLPGPU`, `CUDA` and `CUDSS` are all loaded. Create an environment once from the repository root (`env-madnlp` is an example name):

```
julia --project=env-madnlp -e 'using Pkg; Pkg.develop(path="."); Pkg.add(["ExaModels","MadNLP","MadNLPGPU","CUDA","CUDSS"])'
```

Set `solver_name = MadNLP`, then load the GPU stack before A-LEAF with `LD_LIBRARY_PATH` unset:

```
unset LD_LIBRARY_PATH
julia --project=env-madnlp -e 'using MadNLP, MadNLPGPU, CUDA, CUDSS, ExaModels; using ALEAF; ALEAF.run_ALEAF(master_setting_file_name="ALEAF_Simulation_Setting_NorthAmerica_Internal")'
```

### `MadNLP Setting` parameters

A row's `Value` is used when its `Flag` is `TRUE`; otherwise the listed solver default applies.

| Parameter | Bundled value | Meaning |
|---|---|---|
| `kkt_system` | `SparseCondensed` | KKT system form: `SparseCondensed` (GPU default, with cuDSS), `DenseCondensed`, `Sparse`, `ScaledSparse`, `SparseUnreduced`, `Dense`. Only `SparseCondensed` and `ScaledSparse` converged in GPU testing. |
| `tol` | `1e-06` | Convergence tolerance. |

## cuOpt and MadNLP cannot share a Julia session

cuOpt ships its own CUDA libraries; on `LD_LIBRARY_PATH` they clash with those of `CUDA.jl` and cuDSS and cause illegal-memory errors. Use separate environments, never load both in one session, put the cuOpt libraries on `LD_LIBRARY_PATH` for cuOpt, and unset it for MadNLP.

## Notes and limitations

- One solve uses one GPU; more GPUs do not speed it up.
- Do not run cases concurrently on GPUs (for example a PBS job array) or enable `run_GTEP_in_parallel_flag` with a GPU solver: concurrent expansion runs sharing `data/<test_system_name>/` write scenario-reduction files to the same place and can overwrite each other.
