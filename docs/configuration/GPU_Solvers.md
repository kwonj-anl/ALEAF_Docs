# GPU Solvers (cuOpt and MadNLP)

A-LEAF solves its optimization models with CPLEX or HiGHS on the CPU. Two optional GPU solvers are available for large models:

- **cuOpt**: NVIDIA's PDLP solver, a first-order method for linear programs (LP only, no integer variables).
- **MadNLP**: a GPU interior-point solver, used through ExaModels.

Both are optional. A standard installation runs entirely on the CPU, and a GPU solver is active only when its Julia packages are loaded together with A-LEAF. GPU solvers require Julia 1.12 or later (as for the CPU installation) and an NVIDIA GPU. For batch and cluster launch, see also [Running on a cluster](../models/Operation/Operation_Execution_and_Run_Modes.md#running-on-a-cluster).

## Selecting the solver

Set `solver_name` in the `Simulation Setting` sheet (cell `B13`) of the setting workbook to `CPLEX`, `HiGHS`, `cuOpt` or `MadNLP`. The bundled workbook uses `CPLEX`. Solver parameters are read from the sheet with the matching name: `CPLEX Setting`, `HiGHS Setting`, `cuOpt Setting` or `MadNLP Setting`. The `solver_direct_mode_flag` row on each of these sheets must stay `FALSE` for HiGHS, cuOpt and MadNLP (direct mode applies to CPLEX only). See the [Simulation Setting File Reference](./ALEAF_Simulation_Setting_File.md#11-solver-sheets).

## CPU solvers (CPLEX and HiGHS)

No GPU packages are needed:

```
julia --project=. execute_ALEAF.jl ALEAF_Simulation_Setting_NorthAmerica_Internal
```

## cuOpt

cuOpt solves linear programs only. The expansion model contains integer build decisions by default, so to run it on cuOpt, set `Integrality = FALSE` for the integer-build technologies in the `Gen Technology` sheet. The operation model is already an LP.

### Setup

Requirements are an NVIDIA GPU (on a cluster, a GPU node), `julia` on the `PATH`, and the cuOpt 26.10 runtime libraries: the folder that contains `libcuopt_mathopt.so`. If your cluster provides a shared cuOpt runtime, no per-user installation is needed. The `cuOpt` Julia package is an optional dependency (version `0.5`) and is not part of the default environment. Each `cuOpt` Julia release works with exactly one cuOpt release: `0.5` requires cuOpt 26.10 and stops at load time with an "Incompatible cuOpt library version" error if `CUOPT_LIB_DIRS` points at another release.

1. In the setting workbook, set `solver_name = cuOpt` (`Simulation Setting`, cell `B13`) and relax the integer build technologies (`Integrality = FALSE` in `Gen Technology`) so that the model is an LP.
2. Run the launcher script from the repository root, on a GPU node. It runs each enabled case in its own process (see [Running one case per process](#running-one-case-per-process)):

   ```
   CUOPT_LIB_DIRS=/path/to/cuopt/lib ALEAF_SETTING=ALEAF_Simulation_Setting_NorthAmerica_Internal bash run_cuopt.sh
   ```

   `run_cuopt.sh` requires both `ALEAF_SETTING` (the setting workbook name, without `.xlsx`) and `CUOPT_LIB_DIRS` (the folder containing `libcuopt_mathopt.so`).
3. To run as a batch job, edit `submit_ALEAF.pbs`: set `MODE="cuopt"`, `SETTING`, and `CUOPT_LIB_DIRS`, use `select=1:ngpus=1`, and add the line `#PBS -q gpu`. Then submit it with `qsub submit_ALEAF.pbs`.

The first run in a clone builds a separate Julia environment in `env-cuopt/` inside the clone. This takes a few minutes and happens once. The environment is seeded from the repository's `Manifest.toml` and keeps every existing package version, so GPU runs use the same package versions as CPU runs, with `cuOpt` added. Because the CPLEX interface then resolves to the version already installed for CPU runs, `CPLEX_STUDIO_BINARIES` is normally not needed; set it only if the setup fails while building the CPLEX interface (for example in a fresh Julia depot). Before submitting a batch of jobs, run `bash run_cuopt.sh` once interactively to warm up the environment.

`env-cuopt/` is also rebuilt automatically when the `cuOpt` compatibility bound in `Project.toml` changes. To rebuild the GPU environment from scratch (for example after a failed first run), run `rm -rf env-cuopt` from the repository root and start the job again. This deletes only that folder; it does not touch downloaded Julia packages or the CPU environment.

Before a batch, `run_cuopt.sh` also checks that the cuOpt extension is loaded and reports the free and total GPU memory, so that the memory reclaim between expansion rounds works. Set `ALEAF_SKIP_PREFLIGHT=1` to skip this check.

If you launch A-LEAF yourself instead of using the script, load `cuOpt` before A-LEAF in the same session, with the cuOpt libraries visible to the loader (see [cuOpt and MadNLP cannot share a Julia session](#cuopt-and-madnlp-cannot-share-a-julia-session)). `execute_ALEAF.jl` does not load `cuOpt` itself. A minimal launch script (as used by `run_cuopt.sh`) is:

```
using cuOpt
using ALEAF
ALEAF.run_ALEAF(; master_setting_file_name = ENV["ALEAF_SETTING"])
```

### Running one case per process

GPU memory used by cuOpt is returned to the operating system only when the Julia process exits. When a workbook enables many cases, a single long-running process accumulates GPU memory and can stop mid-batch with a `cuOptSolve` runtime error, even though each case succeeds when run alone. `run_cuopt.sh` therefore lists the enabled cases (`Run_Flag` set to `TRUE`) and starts one fresh Julia process for each, setting the environment variable `ALEAF_CASE_ID` to the case's column number in the `Simulation Configuration` sheet. Each case gets the full GPU, and a failing case does not stop the remaining ones. The start-up time per case (Julia and cuOpt loading, about 1 to 2 minutes) is small compared with solve time. When `ALEAF_CASE_ID` is unset, all enabled cases run in one process, which is what happens with CPLEX and HiGHS.

### `cuOpt Setting` parameters

The bundled sheet uses the PDLP algorithm (`method = 1`), `crossover = FALSE`, and `1e-4` for the absolute and relative primal, dual and gap tolerances (`absolute_primal_tolerance`, `relative_primal_tolerance`, `absolute_dual_tolerance`, `relative_dual_tolerance`, `absolute_gap_tolerance`, `relative_gap_tolerance`).

With `crossover = FALSE`, cuOpt returns an interior (non-vertex) solution, so dual values and prices are approximate. Set `crossover = TRUE` if accurate prices are needed; the solve is slower.

### Prices (LMP and reserve clearing prices)

With cuOpt, A-LEAF writes the `LMP` column and the reserve clearing price columns (`RCP_RU`, `RCP_RD`, `RCP_Spin`, `RCP_NSpin`, `RCP_FU`, `RCP_FD`) to `*__market_EXP.csv` and `*__market_OP.csv`. Keep these caveats in mind:

- **Approximate values.** The duals come from a first-order method at the default `1e-4` tolerance, so prices are approximate compared with a simplex solve (CPLEX or HiGHS). For price-sensitive work, compare against a CPLEX or HiGHS run, and tighten the dual and gap tolerances in `cuOpt Setting`.
- **LP only.** Duals exist only for pure LP models. If any `Integrality` flag is set, cuOpt returns no duals. Relax the integer build decisions for any run where prices matter.
- **Source of the duals.** Constraint duals and reduced costs come directly from the `cuOpt` Julia package (version `0.5` and later). Inequality duals are not clipped to their theoretical sign, so small values of the wrong sign can appear at an interior solution.

## MadNLP

MadNLP requires an NVIDIA GPU and the MadNLP/CUDA package stack. It activates when `ExaModels`, `MadNLP`, `MadNLPGPU`, `CUDA` and `CUDSS` are all loaded.

### Setup

Create an environment once (from the repository root; `env-madnlp` is an example name):

```
julia --project=env-madnlp -e 'using Pkg; Pkg.develop(path="."); Pkg.add(["ExaModels","MadNLP","MadNLPGPU","CUDA","CUDSS"])'
```

Set `solver_name = MadNLP` in the workbook, then load the GPU stack before A-LEAF and unset `LD_LIBRARY_PATH` (see [cuOpt and MadNLP cannot share a Julia session](#cuopt-and-madnlp-cannot-share-a-julia-session)):

```
unset LD_LIBRARY_PATH
julia --project=env-madnlp -e 'using MadNLP, MadNLPGPU, CUDA, CUDSS, ExaModels; using ALEAF; ALEAF.run_ALEAF(master_setting_file_name="ALEAF_Simulation_Setting_NorthAmerica_Internal")'
```

### `MadNLP Setting` parameters

Set a row's `Flag` to `TRUE` to apply its `Value`; otherwise the solver default is used. The sheet exposes two parameters.

| Parameter | Bundled value | Meaning |
|---|---|---|
| `kkt_system` | `SparseCondensed` | Form of the KKT linear system. Allowed values: `SparseCondensed` (GPU default, used with cuDSS), `DenseCondensed`, `Sparse`, `ScaledSparse`, `SparseUnreduced`, `Dense`. In GPU testing only `SparseCondensed` and `ScaledSparse` converged; the other forms may fail. |
| `tol` | `1e-06` | Interior-point convergence tolerance. |

## cuOpt and MadNLP cannot share a Julia session

cuOpt ships its own CUDA libraries. When they are on `LD_LIBRARY_PATH`, they conflict with the libraries that `CUDA.jl` and `cuDSS` use for MadNLP and cause illegal-memory errors. Therefore:

- Use separate environments for cuOpt and MadNLP, and never load both in one session.
- For cuOpt, set `LD_LIBRARY_PATH` to the cuOpt libraries.
- For MadNLP, unset `LD_LIBRARY_PATH` so `CUDA.jl` uses its own libraries.

## Notes and limitations

- The default environment is CPU-only. Installing A-LEAF does not download the CUDA stack; add the GPU solver packages as shown above.
- A single solve uses one GPU. Requesting more GPUs does not speed up or enlarge one A-LEAF solve.
- Do not run several cases concurrently on GPUs (for example with a PBS job array), and do not enable `run_GTEP_in_parallel_flag` with a GPU solver. Concurrent expansion runs that share one `data/<test_system_name>/` folder write scenario-reduction files to the same location and can overwrite each other.
