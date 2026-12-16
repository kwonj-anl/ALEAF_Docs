# Getting Started

This page covers installing A-LEAF, running a first case, and finding the results. It also describes how to run on a PBS cluster (single node, multiple nodes, or GPU). For what the settings and outputs mean, see the [Simulation Setting File Reference](./configuration/ALEAF_Simulation_Setting_File.md) and the model pages linked from the [Overview](./README.md).

!!! tip "New to the acronyms?"
    The [Glossary](./Glossary.md) gives short definitions of ELCC, DLOL, PRM, RPS, ATB, ESGC, and the other terms used on this site.

## Requirements
- macOS or Linux (Windows is untested)
- Julia `1.12` or newer (tested with `1.12.5`)
- IBM ILOG CPLEX Studio (licensed; academic licenses are available). CPLEX is required to install A-LEAF, not only to solve with it; see [Solvers](#solvers)
- The A-LEAF repository, which includes the bundled input data (`data/`) and the `setting/` control workbooks
- Access to the internal Argonne GitLab (`git-out.gss.anl.gov`): the `TransmissionModeler` dependency is fetched from there
- Optional: a PBS cluster (`qsub`) for the cluster scripts, and an NVIDIA GPU for the GPU solvers

!!! note "CPLEX is needed at installation time"
    A-LEAF loads the CPLEX interface unconditionally, and that interface must be built against an installed CPLEX Studio. This is true even when the study is solved with `HiGHS` or a GPU solver. Supported CPLEX versions are 12.10, 20.1, and 22.1.x (22.1.x recommended). Install CPLEX Studio first and note the folder that contains its binaries, for example `<CPLEX Studio installation>/cplex/bin/x86-64_linux` on Linux (replace `<CPLEX Studio installation>` with the path to your CPLEX installation).

## Installation
The recommended setup is to clone the repository and use it as the active Julia project. In this mode the entry script `execute_ALEAF.jl` loads the local source, so local edits take effect immediately.

**1. Install Julia.** The simplest way is [juliaup](https://github.com/JuliaLang/juliaup):

```bash
curl -fsSL https://install.julialang.org | sh
juliaup add 1.12
juliaup default 1.12
```

**2. Install CPLEX Studio** and locate its binaries folder (see the note above).

**3. Clone the repository.**

```bash
git clone https://git-out.gss.anl.gov/ceeesa-power-systems-and-market/a-leaf.git
cd a-leaf
```

**4. Install the Julia dependencies.** Set `CPLEX_STUDIO_BINARIES` before this step, because the CPLEX interface is built during it:

```bash
export CPLEX_STUDIO_BINARIES=<folder containing the CPLEX binaries>
julia --project=. -e 'using Pkg; Pkg.instantiate()'
```

This installs the package versions recorded in `Manifest.toml`. The first installation downloads and precompiles a large set of packages (about 260) and takes several minutes. It is needed only once, or after the dependencies change.

**5. Check the installation.**

```bash
julia --project=. -e 'include("src/ALEAF.jl"); println("LOAD OK")'
```

### Alternative: install as a Julia package
The same requirements apply (in particular CPLEX and `CPLEX_STUDIO_BINARIES`).

```julia
using Pkg
Pkg.add(url="https://git-out.gss.anl.gov/ceeesa-power-systems-and-market/a-leaf.git")
```

`using ALEAF` then loads the installed copy of the package, so edits to a clone are not used. Run from a directory that contains the `setting/` and `data/` folders (for example a clone of the repository). To update, run `Pkg.update()` followed by `Pkg.precompile()`.

## Running your first case
A run is controlled by one Excel workbook in `setting/`. The workbook determines which models run, which data they use, and which policy and technology assumptions apply. Its structure is described in the [Simulation Setting File Reference](./configuration/ALEAF_Simulation_Setting_File.md).

### 1. Find the setting workbook
Setting workbooks are the `.xlsx` files in the `setting/` folder of the repository. Pass the file name without the `.xlsx` extension. One workbook is bundled:

| Setting workbook (`setting/`) | Data (`data/`) | Notes |
|---|---|---|
| `ALEAF_Simulation_Setting_NorthAmerica_Internal` | `data/NorthAmerica_Internal/` | North America database with `County` as its finest spatial level. The bundled configuration runs at `BA` resolution; the regions and resolution are selected in the configuration workbook `config_NorthAmerica_Internal_Base.xlsx`. Generators are represented as individual plants (`Individual_Plants`). |

The workbook uses `solver_name = CPLEX` and technology costs for `ATB_Year` 2025, and has six example cases of which only `Test_OP` is enabled (see [step 3](#3-understand-which-cases-run)). It is also the default of `execute_ALEAF.jl`.

The `test_system_name` entry in the `Simulation Setting` sheet selects the data folder under `data/`. To see which spatial resolutions each database can be run at and how `regional_aggregation_resolution_type` selects one, see [Nodal and Multi-Resolution Networks](./database/Nodal_and_Multi_Resolution.md).

### 2. Run it
From the repository root:

```bash
julia --project=. execute_ALEAF.jl ALEAF_Simulation_Setting_NorthAmerica_Internal
```

The workbook can also be chosen in two other ways. In order of precedence:

1. the command-line argument, as above
2. the `ALEAF_SETTING` environment variable, for example `ALEAF_SETTING=ALEAF_Simulation_Setting_NorthAmerica_Internal julia --project=. execute_ALEAF.jl`
3. the `setting` line at the top of `execute_ALEAF.jl`

A-LEAF reads `setting/` and `data/` relative to the current directory, so always start Julia from the repository root (or another directory that contains both folders).

The same run can be started from a Julia session in a clone:

```julia
using Pkg
Pkg.activate(".")
include("src/ALEAF.jl")

ALEAF.run_ALEAF(; master_setting_file_name = "ALEAF_Simulation_Setting_NorthAmerica_Internal")
```

`master_setting_file_name` is the only required argument. When A-LEAF is installed as a package, use `using ALEAF` instead of the `include` line.

### 3. Understand which cases run
A workbook does not define a single scenario. A-LEAF runs every **case** in the `Simulation Configuration` sheet whose `Run_Flag` is `TRUE`. Each case column sets which model families run (`Run_expansion_flag`, `Run_operation_flag`, `Run_RA_flag`) and which data and policy variant it uses. See the [Simulation Configuration Reference](./configuration/Simulation_Configuration_Reference.md).

The bundled workbook defines six example cases. Only `Test_OP` has `Run_Flag` enabled:

| Case_ID | Models |
|---|---|
| `Test_EXP` | Expansion only |
| `Test_OP` | Operation only |
| `Test_RA` | Reliability assessment only |
| `Test_EXP_OP` | Expansion followed by operation |
| `Test_EXP_OP_RA` | Expansion, operation, and reliability assessment |
| `Test_EXP_RA` | Expansion followed by reliability assessment |

To choose which cases run, set `Run_Flag` to `TRUE` for those cases and `FALSE` for the others. To restrict a run to one of the enabled cases, set the `ALEAF_CASE_ID` environment variable to that case's column number (the case must have `Run_Flag` enabled).

!!! warning "Start small"
    Full-size national cases can take hours to solve. For a first run, keep `Run_Flag` enabled for one case only and choose a coarser network resolution before scaling up. Check the `Simulation Configuration` sheet to confirm which cases are enabled before starting.

## Where to find output
Results are written under the `output/` folder of the directory you ran from:

```text
output/<test_system_name>/case_id_<case_id>_<Case_ID>/
```

`test_system_name` comes from the `Simulation Setting` sheet, `<case_id>` is the case column number, and `<Case_ID>` is the case label in the `Simulation Configuration` sheet. For example, the bundled `Test_OP` case (column 2) writes to `output/NorthAmerica_Internal/case_id_2_Test_OP/`.

Each case folder contains the CSV report families (and optional JSON output) that the model pages describe:

- [GTEP Expansion Outputs](./models/GTEP/GTEP_Expansion_Outputs.md)
- [Operation Outputs](./models/Operation/Operation_Outputs.md)
- [RA Execution and Results](./models/RA/RA_Execution_and_Results.md)

Which reports are written is controlled by the `report_*` flags in the `Simulation Setting` sheet.

## Solvers
The solver is chosen by `solver_name` in the `Simulation Setting` sheet (cell `B13` in the bundled workbook). Valid values are `CPLEX`, `HiGHS`, `cuOpt`, and `MadNLP`. Solver parameters are read from the matching solver sheet (`CPLEX Setting`, `HiGHS Setting`, `cuOpt Setting`, or `MadNLP Setting`).

- **`CPLEX`** is the solver set in the bundled workbook. It requires a CPLEX Studio license and the installation steps above.
- **`HiGHS`** is open source and is installed with the Julia dependencies. Set `solver_name = HiGHS` to use it.
- **`cuOpt`** (LP only) and **`MadNLP`** run on NVIDIA GPUs. They are optional packages that are not loaded by default. See [GPU Solvers](./configuration/GPU_Solvers.md).

## Optional: HPC / LCRC execution
For large cases, one PBS submit script, `submit_ALEAF.pbs`, in the repository root covers single-node CPU, multi-node, and GPU runs. It is written for Argonne LCRC systems (Bebop, Improv, Swing) and serves as an example for other PBS clusters. Edit its `#PBS` resource lines and its `USER SETTINGS` block (`SETTING` for the workbook name, `MODE` set to `single`, `multi`, or `cuopt`, and the thread counts), then submit it from the repository root:

```bash
qsub submit_ALEAF.pbs
```

The job log is written to `aleaf_<jobid>.log` in the submission directory. Use this path only after a first case runs correctly on a single machine. The modes, resource examples, and settings are described in [Running on a cluster](./models/Operation/Operation_Execution_and_Run_Modes.md#running-on-a-cluster). For GPU runs (`MODE = cuopt`), also see [GPU Solvers](./configuration/GPU_Solvers.md).

## Environment variables
| Variable | Used by | Purpose |
|---|---|---|
| `ALEAF_SETTING` | `execute_ALEAF.jl`, `execute_ALEAF_hpc.jl`, `run_cuopt.sh` | Setting workbook name (no `.xlsx`). Required by the multi-node and GPU scripts; `submit_ALEAF.pbs` sets it from `SETTING`. |
| `ALEAF_CASE_ID` | All runs; set per case by `run_cuopt.sh` | Restricts the run to this case number, which must have `Run_Flag` enabled (one case per Julia process). |
| `ALEAF_WORKER_THREADS` | `execute_ALEAF_hpc.jl` | Julia threads per remote worker (default 8). |
| `CUOPT_LIB_DIRS` | `run_cuopt.sh` | Folder containing `libcuopt_mathopt.so` from cuOpt 26.10 (cuOpt runs only; required). |
| `ALEAF_SKIP_PREFLIGHT` | `run_cuopt.sh` | Set to `1` to skip the cuOpt extension check before a GPU batch. |
| `CPLEX_STUDIO_BINARIES` | Package build | Path to the CPLEX binaries; needed when the CPLEX interface is built. |

## Troubleshooting
| Symptom | Fix |
|---|---|
| `Unable to install CPLEX.jl` during `instantiate` | `CPLEX_STUDIO_BINARIES` is not set or points to the wrong folder. Set it to the folder containing the CPLEX binaries, then rebuild: `julia --project=. -e 'using Pkg; Pkg.build("CPLEX")'`. In a Julia session, set `ENV["CPLEX_STUDIO_BINARIES"] = "..."` before `Pkg.build("CPLEX")`. |
| `CPLEX not properly installed. Please run Pkg.build("CPLEX")` when loading | Same cause. Set `CPLEX_STUDIO_BINARIES` and rebuild as above. |
| Cannot fetch `TransmissionModeler` | Access to the Argonne GitLab is required (VPN or on-site network, and a GitLab login). |
| `setting/<name>.xlsx not found` | Start Julia from the repository root. A-LEAF reads `setting/` and `data/` relative to the current directory. |
| Very slow first run | The first load precompiles the project. Later runs start quickly. |

## Next steps
- Read the [Overview](./README.md) to see how the three model families (GTEP, Operation, RA) relate.
- Read the [Simulation Setting File Reference](./configuration/ALEAF_Simulation_Setting_File.md) and the [Simulation Configuration Reference](./configuration/Simulation_Configuration_Reference.md) to adapt a bundled case.
- Use the [Glossary](./Glossary.md) for the recurring acronyms and notation.
