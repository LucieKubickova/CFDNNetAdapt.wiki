# Examples and data

Examples of CFDNNetAdapt usage contain:
- benchmark examples for ZDT and LZ test functions;
- a CFD-based shape-optimization example using OpenFOAM;
  and
- input, output, and indicator data discussed in the accompanying paper in [`data/`](../tree/main/data/).

The example scripts add `src/` and `thirdParty/` to `sys.path` themselves.
Run them from their example directory rather than from the repository root.

## Running the benchmark examples

The benchmark cases evaluate analytical test functions, so they do not need
OpenFOAM. Each case contains:

- `Allrun.py`: full optimization run;
- `partialRun.py`: partial run with reduced number of iterations and seeds;
- `testRun.py`: small smoke-test configuration with minimal settings;
- `computeIndicators.py`: calculation of inverted generational distance and hypervolume indicators; and
- `postProcess.py`: visualization of optimization run results in the objective space.

Run a smoke test from the case directory. For example:

```bash
cd example/ZDTS/ZDT1_10
python3 testRun.py
```

Other ZDT cases are [`ZDT2_10`](../tree/main/example/ZDTS/ZDT2_10),
[`ZDT3_10`](../tree/main/example/ZDTS/ZDT3_10), [`ZDT4_02`](../tree/main/example/ZDTS/ZDT4_02),
and [`ZDT6_02`](../tree/main/example/ZDTS/ZDT6_02). LZ cases are under
[`example/LZS/`](../tree/main/example/LZS/), with function families `LZ1` through `LZ5`,
`LZ7`, `LZ8`, and `LZ9`; each is provided with `_03` and `_10` variants.
The number following the underscore corresponds to the number of parameters.

The scripts use relative paths such as `00_prepData/` and write optimization
results to `01_algoRuns/`. Keep the supplied directory layout unchanged.
Runs can be computationally expensive; use `testRun.py` or `partialRun.py` before starting
`Allrun.py`.

## Running the CFD shape-optimization example

The CFD example is in
[`example/convDifShapeOptim/`](../tree/main/example/convDifShapeOptim/). It couples the
optimizer to OpenFOAM case generation and simulation:

1. Enter the example directory and run the smoke-test configuration:

   ```bash
   cd example/convDifShapeOptim
   python3 testRun.py
   ```

2. For a full optimization, use `python3 Allrun.py`. Use
   `python3 partialRun.py` for the reduced configuration.

3. The generated OpenFOAM cases are placed in `ZZ_cases/`.

The CFD scripts generate mesh and case files from
[`01_pyCodes/caseConstructor.py`](../tree/main/example/convDifShapeOptim/01_pyCodes/caseConstructor.py).
The base OpenFOAM case is in [`10_baseCase/`](../tree/main/example/convDifShapeOptim/10_baseCase/).
Compile the custom OpenFOAM implementation of cost function before running a case:

```bash
cd example/convDifShapeOptim/02_ofCodes
source /opt/openfoam8/etc/bashrc
./Allwmake
```

The CFD workflow is substantially more expensive than the analytical
benchmarks and requires a working OpenFOAM installation.

## Included data

The committed data directory contains data from runs discussed
in the accompanying paper ([`DOI`](https://doi.org/10.1016/j.asoc.2026.114800)):

### Benchmark results

Each of the five ZDT directories contain:

- `*_optSols.dat`: reference optimal solutions;
- `*_dnn_nondoms.dat`, `*_gpr_nondoms.dat`,
  `*_nsgaii_nondoms.dat`, and `*_socemo_nondoms.dat`: non-dominated
  solutions from CFDNNetAdapt, CFDGPRAdapt, NSGA-II, and SOCEMO methods;
- matching `*_hvValues.dat` files: hypervolume histories; and
- matching `*_igdValues.dat` files: inverted-generational-distance histories.

The available ZDT datasets are [`ZDT1_10`](../tree/main/data/ZDT1_10),
[`ZDT2_10`](../tree/main/data/ZDT2_10), [`ZDT3_10`](../tree/main/data/ZDT3_10),
[`ZDT4_02`](../tree/main/data/ZDT4_02), and [`ZDT6_02`](../tree/main/data/ZDT6_02).

### CFD data

[`data/convDifShapeOptim/`](../tree/main/data/convDifShapeOptim/) contains
results for the CFD-based case:

- `default.dat`: default-geometry objective values;
- `baseline_common_all.dat` and `baseline_common_nondoms.dat`: baseline
  optimization results shared with CFDNNetAdapt and next MOEA generations;
- `baseline_new_lastgens.dat`: next generations calculated with only MOEA; and
- `cfdnnetadapt_lastgens.dat`: final CFDNNetAdapt generations.

The original CFD sampling and scaled training data used by the example are
also kept under
[`example/convDifShapeOptim/00_prepCFDData/`](../tree/main/example/convDifShapeOptim/00_prepCFDData/).
These files include all sampled solutions, non-dominated solutions, allowed mesh deformation (min and max angles), and raw optimization results including un-evaluatable CFD solutions.