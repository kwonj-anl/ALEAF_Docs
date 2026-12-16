# Getting Started

Installing A-LEAF, running a first case, finding the results, and running on a PBS cluster. For settings and outputs see the [Simulation Setting File Reference](./configuration/ALEAF_Simulation_Setting_File.md) and the model pages from the [Overview](./README.md); for acronyms, the [Glossary](./Glossary.md).

## Requirements

- macOS or Linux (Windows untested)
- Julia `1.12` or newer (tested with `1.12.5`)
- IBM ILOG CPLEX Studio (licensed; academic licenses exist), needed to **install** A-LEAF, see below
- The A-LEAF repository, with the bundled `data/` and `setting/` workbooks
- Access to the internal Argonne GitLab (`git-out.gss.anl.gov`), from which the `TransmissionModeler` dependency is fetched
- Optional: a PBS cluster (`qsub`) and an NVIDIA GPU for the GPU solvers

!!! note "CPLEX is needed at installation time"
    A-LEAF always loads the CPLEX interface, which is built against an installed CPLEX Studio, even for `HiGHS` or GPU runs. Supported versions: 12.10, 20.1, 22.1.x (22.1.x recommended). Note the binaries folder, for example `<CPLEX Studio installation>/cplex/bin/x86-64_linux` on Linux.

## Installation

Clone the repository and use it as the active Julia project; `execute_ALEAF.jl` loads the local source, so edits take effect immediately.

1. **Install Julia**, for example with [juliaup](https://github.com/JuliaLang/juliaup):

    ```bash
    curl -fsSL https://install.julialang.org | sh
    juliaup add 1.12
    juliaup default 1.12
    ```

2. **Install CPLEX Studio** and locate its binaries folder.
3. **Clone the repository.**

    ```bash
    git clone https://git-out.gss.anl.gov/ceeesa-power-systems-and-market/a-leaf.git
    cd a-leaf
    ```

4. **Install the dependencies** (the CPLEX interface is built here, so set `CPLEX_STUDIO_BINARIES` first):

    ```bash
    export CPLEX_STUDIO_BINARIES=<folder containing the CPLEX binaries>
    julia --project=. -e 'using Pkg; Pkg.instantiate()'
    ```

    This installs the versions in `Manifest.toml` (about 260 packages, several minutes, once).

5. **Check the installation.**

    ```bash
    julia --project=. -e 'include("src/ALEAF.jl"); println("LOAD OK")'
    ```

### Alternative: install as a Julia package

Same requirements, including `CPLEX_STUDIO_BINARIES`:

```julia
using Pkg
Pkg.add(url="https://git-out.gss.anl.gov/ceeesa-power-systems-and-market/a-leaf.git")
```

`using ALEAF` then loads the installed copy (edits to a clone are not used). Run from a folder containing `setting/` and `data/`. Update with `Pkg.update()` and `Pkg.precompile()`.

## Running your first case

### 1. Find the setting workbook

A run is controlled by one workbook in `setting/`, passed by name without `.xlsx`. One is bundled:

| Setting workbook | Data | Notes |
|---|---|---|
| `ALEAF_Simulation_Setting_NorthAmerica_Internal` | `data/NorthAmerica_Internal/` | North America database, finest level `County`. Its config workbook `config_NorthAmerica_Internal_Base.xlsx` models the Western Interconnection at `NERC assessment area` resolution with WECC-California split into counties (96 nodes). Generators are `Individual_Plants`; solver `CPLEX`; `ATB_Year` 2025. |

`test_system_name` (`Simulation Setting`) selects the data folder. Resolution options are explained in [Nodal and Multi-Resolution Networks](./database/Nodal_and_Multi_Resolution.md).

### 2. Run it

From the repository root:

```bash
julia --project=. execute_ALEAF.jl ALEAF_Simulation_Setting_NorthAmerica_Internal
```

The workbook name comes from, in order: the command-line argument, the `ALEAF_SETTING` environment variable (`ALEAF_SETTING=<name> julia --project=. execute_ALEAF.jl`), and the `setting` line at the top of `execute_ALEAF.jl` (the bundled workbook). `setting/` and `data/` are read relative to the current folder, so start from the repository root.

From a Julia session in a clone (with a package install, use `using ALEAF` instead of `include`):

```julia
using Pkg
Pkg.activate(".")
include("src/ALEAF.jl")
ALEAF.run_ALEAF(; master_setting_file_name = "ALEAF_Simulation_Setting_NorthAmerica_Internal")
```

### 3. Understand which cases run

A-LEAF runs every **case** (column of the `Simulation Configuration` sheet) whose `Run_Flag` is `TRUE`; each case selects its models (`Run_expansion_flag`, `Run_operation_flag`, `Run_RA_flag`) and data and policy variants ([Simulation Configuration Reference](./configuration/Simulation_Configuration_Reference.md)). The bundled workbook enables the first three:

| Column | Case_ID | Models | `Run_Flag` |
|---|---|---|---|
| 1 | `Test_EXP` | Expansion | `TRUE` |
| 2 | `Test_OP` | Operation | `TRUE` |
| 3 | `Test_RA` | Reliability assessment | `TRUE` |
| 4 | `Test_EXP_OP` | Expansion, then operation | `FALSE` |
| 5 | `Test_EXP_OP_RA` | Expansion, operation, RA | `FALSE` |
| 6 | `Test_EXP_RA` | Expansion, then RA | `FALSE` |

`ALEAF_CASE_ID=<column>` restricts a run to one `Run_Flag` case.

!!! warning "Start small"
    National cases can take hours. For a first run, enable one case and choose a coarse network resolution.

## Where to find output

```text
output/<test_system_name>/case_id_<column>_<Case_ID>/
```

under the folder you ran from; for example `Test_OP` writes to `output/NorthAmerica_Internal/case_id_2_Test_OP/`. The `report_*` flags on `Simulation Setting` select the CSV families, described in [GTEP Expansion Outputs](./models/GTEP/GTEP_Expansion_Outputs.md), [Operation Outputs](./models/Operation/Operation_Outputs.md) and [RA Execution and Results](./models/RA/RA_Execution_and_Results.md).

## Solvers

`solver_name` (`Simulation Setting`, cell `B13`) selects `CPLEX` (bundled; licensed), `HiGHS` (open source, installed with the dependencies), or the optional GPU solvers `cuOpt` (LP only) and `MadNLP` ([GPU Solvers](./configuration/GPU_Solvers.md)). Parameters come from the matching solver sheet.

## Optional: HPC / LCRC execution

`submit_ALEAF.pbs` in the repository root covers single-node CPU, multi-node and GPU runs. It is written for Argonne LCRC (Bebop, Improv, Swing) and is an example for other PBS clusters. Edit its `#PBS` resource lines and `USER SETTINGS` block (`SETTING`, `MODE` = `single`, `multi` or `cuopt`, thread counts), then from the repository root:

```bash
qsub submit_ALEAF.pbs
```

The log is `aleaf_<jobid>.log` in the submission folder. Use it after a case runs on one machine. See [Running on a cluster](./models/Operation/Operation_Execution_and_Run_Modes.md#running-on-a-cluster) and, for `cuopt`, [GPU Solvers](./configuration/GPU_Solvers.md).

## Environment variables

| Variable | Used by | Purpose |
|---|---|---|
| `ALEAF_SETTING` | `execute_ALEAF.jl`, `execute_ALEAF_hpc.jl`, `run_cuopt.sh` | Workbook name (no `.xlsx`). Required by the multi-node and GPU scripts; `submit_ALEAF.pbs` sets it from `SETTING`. |
| `ALEAF_CASE_ID` | All runs; set per case by `run_cuopt.sh` | Runs only this `Run_Flag` case. |
| `ALEAF_WORKER_THREADS` | `execute_ALEAF_hpc.jl` | Julia threads per remote worker (8 if unset). |
| `CUOPT_LIB_DIRS` | `run_cuopt.sh` | Folder with `libcuopt_mathopt.so` (cuOpt 26.10); required for cuOpt. |
| `ALEAF_SKIP_PREFLIGHT` | `run_cuopt.sh` | `1` skips the cuOpt extension check. |
| `CPLEX_STUDIO_BINARIES` | Package build | CPLEX binaries folder for building the CPLEX interface. |

## Troubleshooting

| Symptom | Fix |
|---|---|
| `Unable to install CPLEX.jl` during `instantiate` | `CPLEX_STUDIO_BINARIES` is unset or wrong. Fix it and run `julia --project=. -e 'using Pkg; Pkg.build("CPLEX")'` (in a session, set `ENV["CPLEX_STUDIO_BINARIES"]` first). |
| `CPLEX not properly installed. Please run Pkg.build("CPLEX")` | Same fix. |
| Cannot fetch `TransmissionModeler` | Needs Argonne GitLab access (VPN or on-site, and a GitLab login). |
| `setting/<name>.xlsx` not found | Start Julia from the repository root. |
| Slow first run | First load precompiles the project. |

## Next steps

- The [Overview](./README.md) shows how GTEP, Operation and RA relate.
- The [Simulation Setting File Reference](./configuration/ALEAF_Simulation_Setting_File.md) and [Simulation Configuration Reference](./configuration/Simulation_Configuration_Reference.md) explain how to adapt a case.
