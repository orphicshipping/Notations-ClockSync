# Time Sync

**Apply a declared clock mapping. Keep the original timestamp. Propagate timing uncertainty.**

ClockSync implements **Time Sync**, a **Notation Systems Inc** instrument for telemetry, measurement and simulation pipelines. ClockSync turns one device event timestamp into a reference-clock coordinate using a caller-supplied affine model and joint covariance. It does not set clocks or estimate a synchronization model.

**Status:** 0.1.0 release candidate. Source and distribution checks are available; this README does not assert that a PyPI release has been published. See the [publishing checklist](https://github.com/atomtrapping/Notations-ClockSync/blob/main/docs/PUBLISHING.md).

| NET micro-tool | Identity and scope |
| --- | --- |
| User-facing name | **Time Sync** |
| Proposed NET operation | `time.sync` |
| Implementation repository | `Notations-ClockSync` |
| Existing provider and import | Time-Base Reconciliation Runtime / TBRT; `tbrt` |
| Existing API and command | `reconcile_time` · `clocksync` |
| Current boundary | Supplied positive-skew affine clock mapping with first-order joint-covariance propagation |

`time.sync` is the agreed NET-facing target, **not a newly installed command,
network clock-synchronization protocol or multiplayer synchronization service**.
Use the existing `tbrt` API or ClockSync CLI documented below. The tool maps timestamps using a
caller-supplied model; it does not fit clocks, change device clocks, resample
streams or implement UTC/TAI/GNSS conversion.

NET owns session composition and dispatch; this provider owns declared clock
mapping and timing uncertainty. Evidence, operation specifications, execution
attempts and verification records remain distinct. Source event time, receipt
time and knowledge time are not collapsed into one timestamp. Imports, numerical contracts, historical provider pins and licence terms
are unchanged.

| Interface | Identity |
|---|---|
| Distribution | `notations-clocksync` |
| Command | `clocksync` |
| Module command | `python -m tbrt` |
| Stable Python import | `tbrt` |
| Numerical operation | `tbrt.affine-clock-reconcile.v1` |
| Proposed NET discovery target | `time.sync` — not registered by this package |
| License / copyright | MPL-2.0 / Bespoke Polymer Inc. |

## Run a complete example

Python 3.11+ is required. From a reviewed source checkout:

```sh
python -m pip install .
clocksync --version
clocksync --example offset > clock-input.json
clocksync clock-input.json
```

The synthetic offset example produces `event_time = 203.25` seconds and `variance = 0.000005` seconds squared. `standard_uncertainty` is the square root of the variance, **not a guaranteed error bound or a confidence interval**.

Examples are shipped inside the wheel; a repository checkout is not needed after installation. `--example` emits a **request**, not a computed result. Three cases are included: `offset`, `drift`, and `correlated`.

```sh
clocksync --example correlated | clocksync - --compact
python -m tbrt --example drift
clocksync examples/clocksync.json
```

An approved wheel can also be installed directly with `python -m pip install path/to/notations_clocksync-0.1.0-py3-none-any.whl`. Use a clean virtual environment if migrating from the historical `time-base-reconciliation-runtime` distribution: both distributions own the `tbrt` import and should not be installed together.

## Numerical contract

With fixed anchors, the supplied model is

```text
t_ref = reference_origin + skew * (t_device - device_origin) + offset
J     = [skew, t_device - device_origin, 1]
var   = J @ joint_covariance @ J.T
```

Covariance coordinates are **`[device_time, skew, offset]`**, with units **`[s, 1, s]`**. All cross-covariance terms are retained. The result keeps `reference_origin` and `event_time_delta` separate. `event_time` is their rounded binary64 sum; it cannot recover precision already lost in the input.

```python
import numpy as np
from tbrt import AffineClockModel, ClockFrame, TimestampObservation, reconcile_time

source = ClockFrame("sensor-1", "device-monotonic")
reference = ClockFrame("reference-1", "reference-monotonic")
observation = TimestampObservation(103.0, source, evidence_id="observation-17")
model = AffineClockModel(
    model_id="clock-map-4", source_frame=source, reference_frame=reference,
    device_origin=100.0, reference_origin=1000.0,
    skew=1.00002, offset=0.0003, valid_device_interval=(100.0, 110.0),
)
result = reconcile_time(
    observation, model, np.diag([1e-6, 1e-10, 4e-6]),
    expected_reference=reference,
)
assert result.observation is observation
print(result.event_time, result.standard_uncertainty)
```

`from tbrt.cli import reconcile_payload` exposes the same JSON boundary as the CLI. Existing typed APIs and the numerical core are unchanged. Read the [JSON/CLI contract](https://github.com/atomtrapping/Notations-ClockSync/blob/main/docs/CLI.md) for field names, defaults, refusal behavior and exit codes.

## Retained information and refusal behavior

The result retains the observation, affine model, Jacobian, covariance and timing uncertainty. Receipt and knowledge timestamps remain separate metadata. The CLI additionally retains the requested destination and evidence-presence policy in `request_options`; it does not manufacture execution or verification identities.

Invalid numerical input, wrong destination identity, non-PSD covariance and nominal timestamps outside the model interval are refused. The JSON transport also rejects duplicate/unknown keys, non-finite constants, malformed objects, and string/boolean coercion of scientific inputs. Validation errors emit no result JSON.

`replay_reconciliation` recomputes a retained **typed** result without reading the clock. There is no CLI result-replay command: retain the request JSON alongside its output. Numerical replay and a content digest are not independent verification or authentication of source evidence.

## Optional SET exchange

The standalone command and numerical API require only NumPy. To use the existing source-pinned SET exchange adapter from a checkout:

```sh
python -m pip install '.[dev]' -r requirements-exchange.txt
python examples/exchange.py
```

The immutable SET pin remains `bd261a765281a95312f7c91a3857233476294c5b`. The Git requirement is deliberately outside published wheel metadata. The `exchange` extra is retained as an **empty compatibility marker**; `pip install '.[exchange]'` alone no longer installs SET. This migration is recorded in the changelog.

`tbrt.exchange.export_result` produces `notation.instrument.result-artifact.v1`, with separate evidence, operation, execution and result references. SET conformance is not NET registration, evidence admission or independent verification.

## Verify and build

```sh
python -m pip install '.[dev,release]'
python -m pytest
python examples/replay.py
python -m build
python -m twine check --strict dist/*
python scripts/check_release.py
```

The release checker expects a clean `dist/` containing one wheel and one sdist. It checks metadata/license inclusion, installs the wheel in a fresh environment outside the checkout, rebuilds and installs the sdist, tests packaged examples/CLI, and writes `release-evidence.json` with source revision and SHA-256 digests.

CI tests installed packages on Linux (Python 3.11/3.12/3.13), Windows and macOS (Python 3.12), plus NumPy 1.24.0 and a separate pinned-exchange job. The distribution artifact is emitted only after these jobs pass. This is a software verification matrix, not validation of any physical synchronization system.

## Limits and stack ownership

Only supplied positive-skew affine maps and seconds-valued coordinates are supported. Both anchors are fixed. Domain checks apply to the nominal timestamp, not the entire uncertainty distribution. With uncertain skew and timestamp, propagation is first order; it does not provide the exact transformed distribution or mean.

ClockSync does **not** fit models, implement NTP/PTP/GNSS protocols, convert UTC/TAI/leap seconds, set device clocks, resample streams, infer missing timestamps, authenticate evidence, admit state or actuate equipment. Time-scale strings identify frames; they do not activate a conversion algorithm.

NET owns composition and dispatch. ClockSync remains an independently usable numerical provider. ESM keeps evidence admission and canonical-state authority. No live workbench, acquisition or device-control adapter is installed by this release.

[Operation contract](https://github.com/atomtrapping/Notations-ClockSync/blob/main/docs/CONTRACT.md) · [Numerics](https://github.com/atomtrapping/Notations-ClockSync/blob/main/docs/NUMERICS.md) · [Stack role](https://github.com/atomtrapping/Notations-ClockSync/blob/main/docs/STACK_ROLE.md) · [Changelog](https://github.com/atomtrapping/Notations-ClockSync/blob/main/CHANGELOG.md) · [License](https://github.com/atomtrapping/Notations-ClockSync/blob/main/LICENSE)

## Organization

**Notation Systems Inc** is the parent organization: a scientific computing and systems engineering company developing computational instruments, software and interactive environments for understanding and building physical and virtual systems.

The company's development direction connects measurement, state estimation and sensor fusion, scientific modelling, simulation and execution, from materials and machines to interactive worlds.

| Division | Focus |
| --- | --- |
| **Notations Gaming** | Games, graphics, world building, interactive environments and gameplay simulation. |
| **Notations Manufacturing** | Design, machinery integration, process development, fabrication and production systems. |
| **Notations Laboratories** | Research and experimental validation in scientific computing, measurement, physics and chemistry modelling, materials and simulation. |

**Repository role:** Time Sync is a **Notations Laboratories** timing instrument that maps timestamps through supplied affine clock models and propagates joint uncertainty. This supports the timing layer of future measurement and sensor fusion workflows; clock fitting, device synchronization and stream resampling remain separate work.

## Instrument role

[Notations Systems Terminal](https://github.com/atomtrapping/Notations-Systems-Terminal) composes supported investigations without absorbing the numerical implementation. The existing TBRT / `tbrt` identities remain; a display-name change is not a new API or installed adapter. The firm's operational products and Notations Gaming's creative/IP work retain separate domain, state and release responsibilities. [Current organization](#organization).

## Research profile

**Question:** what information and uncertainty must survive a declared clock-coordinate transformation? Use the existing affine specimen and refusal cases to examine correlated covariance propagation, origin/delta arithmetic, applicability boundaries and replay.

Proposed measurements include reference disagreement, refusal behavior, retained-source fidelity and end-to-end execution cost. A replay match is not a clock calibration certificate. Python/Julia/Rust/C++ interoperability and CUDA comparisons require their own implemented providers and evidence; this Python instrument does not acquire them through a portfolio label. [Historical research protocol](https://github.com/atomtrapping/Notations-Systems-Terminal/blob/b41b84922d4963a9206202029afd1e78b9451f9c/RESEARCH_PROGRAMME.md).

## Portable instrument surface

The portable `notations.instrument.v1` manifest declares `time.sync.v1` and the
existing `tbrt.affine-clock-reconcile.v1` operation. The instrument surface is
**INSTRUMENT / 0.1.0 release candidate**; this does not imply PyPI publication.

See [problem](portfolio/problem.md), [model](portfolio/model.md) and
[verification](portfolio/verification.md). The generator calls the installed
package to retain the canonical synthetic specimen, a deliberate refusal,
source/artifact identities and three diagnostic representations. The viewing
[notebook](notebooks/clocksync_demo.ipynb) calls the package too. The
[benchmark](benchmarks/benchmark.py) records an observation without a pass/fail
performance threshold.

```sh
python scripts/build_instrument_surface.py --output-dir instrument-evidence
python benchmarks/benchmark.py --iterations 10000
```

The core verification suite retains zero-skip JUnit evidence; the separate
pinned SET exchange job continues to qualify the optional adapter. Generated
representations do not establish physical synchronization accuracy, metrological
traceability, a confidence interval or execution authority.
