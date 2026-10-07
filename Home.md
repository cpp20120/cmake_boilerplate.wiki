# CMake boilerplate: libraries, runtimes and applications

Create a named project from this checkout (or an unpacked source archive):

```sh
cmake -DNAME=MyProject -DOUTPUT=../MyProject -P scripts/Init.cmake
cd ../MyProject
cmake --preset app-release
cmake --build --preset app-release
ctest --preset app-release
```

The same commands work in PowerShell. Generation requires only CMake 3.26+;
builds also need Ninja and a compiler. Use the generated `setup-host.sh` or
`setup-host.ps1` to provision missing build tools, then activate its environment.
`OUTPUT` defaults to `./<NAME>` and must be absent or empty. Names start with a
letter, followed by alphanumeric groups separated by single underscores or hyphens.
Build-system names such as `install`, `TEST` and `All_Build` are reserved regardless
of case.

The initializer renames the project/application, application test target,
standalone library workspace, vcpkg package and container image defaults.
`MyProject` becomes `my-project` for package/image names. The `boilerplate_*` API,
presets, example libraries `library1`/`library2` and license remain intact.
An explicit file manifest excludes Git history, generated docs, local build trees,
SDK checkouts and personal configuration. No files are downloaded or installed.
See [initializer maintenance and tests](scripts/README.md#project-initializer).

CMake 3.26+, Ninja for the supplied presets, GCC/Clang or MSVC for ordinary builds.
The default application and two example libraries require no downloaded packages.
C++23 is the default; `BOILERPLATE_CXX_STANDARD=17|20|23` selects the language level.
Project defaults live in CMake/presets; per-target policies compose owned-target settings. Optional
Google Benchmark, GoogleTest and libFuzzer integrations coexist with a small
independent process harness and dependency-free correctness tests.

## Start

Run from the repository root:

```sh
cmake --workflow --preset app-debug
# Equivalent individual steps:
cmake --preset app-release
cmake --build --preset app-release --parallel 4
ctest --preset app-release
```

For a library/runtime project:

```sh
cmake --preset lib-release
cmake --build --preset lib-release --parallel 4
ctest --preset lib-release
cmake --build --preset lib-release --target boilerplate_check_cmake
```

`lib-*` presets also work from `lib/` as a standalone source tree. Root and `lib/`
have separate `out/build` directories; stay in the same directory for all steps.
`cmake --list-presets=all` lists configurations. Configure/build/test presets have
the same names for all `app-*` and `lib-*` profiles. Old application preset names
are retained. Use fresh build trees when migrating from the older global flags.

## Mental Model


```
Project
├─ Capabilities        -> project workflows/lifecycle
└─ Targets
   ├─ Library
   ├─ Runtime
   ├─ Application
   │  └─ Host(s)
   └─ Plugin(s)

Target
└─ Policies            -> compile/link/build semantics
```

## What to copy

There are now two deliberate reusable layers:

- **`lib/cmake/`** — standalone library/tool core. It has no application, host,
  plugin-hosting or application-deployment dependency and can be extracted with
  `lib/` as an independent project. See the [library/core API](lib/README.md).
- **`cmake/` + `lib/cmake/`** — full component/execution framework. The root
  layer adds `Runtime`, `Application`, `Host`, `Plugin` and deployment semantics
  on top of the same core. Keep the checked-in relative layout, or set
  `BOILERPLATE_CORE_MODULE_DIR` before including the full facade.

Library-only project:

```cmake
cmake_minimum_required(VERSION 3.26)
include(cmake/Bootstrap.cmake)
boilerplate_bootstrap()
project(MyLibrary VERSION 1.0.0 LANGUAGES CXX)
include(cmake/Boilerplate.cmake)
boilerplate_project(CAPABILITIES developer)
boilerplate_add_library(core SOURCES src/core.cpp INCLUDE_DIR include)
boilerplate_finalize_project()
```

Full hosted application, with the repository layout preserved:

```cmake
cmake_minimum_required(VERSION 3.26)
include(cmake/Bootstrap.cmake)
boilerplate_bootstrap()
project(MyProduct VERSION 1.0.0 LANGUAGES CXX)
include(cmake/Boilerplate.cmake)
boilerplate_project(CAPABILITIES developer)

boilerplate_add_library(core SOURCES lib/core.cpp INCLUDE_DIR include)
boilerplate_add_runtime(engine SOURCES src/engine.cpp LIBRARIES core::core)
boilerplate_add_application(editor SOURCES src/editor.cpp RUNTIMES engine)

# Additional process realization of the same application image.
boilerplate_add_host(editor_cli KIND CONSOLE)
boilerplate_host_application(editor_cli editor)

boilerplate_finalize_project()
```

The library header includes `core_export.h` and uses `CORE_EXPORT` on its public
functions/classes. Targets `core::shared`, `core::static`, `core::core` are provided;
`core::core` prefers shared when both variants exist. Installation generates
relocatable `find_package(core CONFIG REQUIRED)` packages and unique export headers.
`PUBLIC_LIBRARIES`, `PRIVATE_LIBRARIES` and custom `PACKAGE_CONFIG` support dependencies.
No allocator implementation, runtime API or benchmark CLI is assumed by the modules.

The two checked-in example libraries are intentionally **not clones**. `library1`
is dependency-free and owns a local policy pack with different shared/static
variant policies. `library2` has a public `Threads::Threads` dependency, its own
installed package config with `find_dependency(Threads)`, a different local policy
pack and target PCH. `boilerplate_check_cmake` installs and relocates both packages
and builds separate consumers, so per-library customization is a regression fixture
rather than README-only syntax.

## Ready knobs

Pass `-DNAME=value` at configure time. Lists use semicolons; quote the whole argument.

| Knob | Default / purpose |
| --- | --- |
| `BOILERPLATE_LIBRARIES_ONLY` | OFF; root entry point skips application/examples/fuzz/docs when ON |
| `BOILERPLATE_BUILD_APPLICATION` | ON; sample application |
| `BOILERPLATE_BUILD_SHARED`, `BOILERPLATE_BUILD_STATIC` | Shared ON, static OFF by default; presets may select both |
| `<NAME>_BUILD_SHARED`, `<NAME>_BUILD_STATIC` | Per-library overrides, e.g. `LIBRARY1_BUILD_STATIC` |
| `BOILERPLATE_BUILD_TESTS`, `BUILD_TESTING` | Dependency-free checks; root defaults ON, standalone `lib` presets enable them |
| `BOILERPLATE_BUILD_GOOGLE_TESTS` | OFF; optional GoogleTest suites |
| `BOILERPLATE_BUILD_BENCHMARKS` | OFF; custom benchmark examples |
| `BOILERPLATE_BUILD_GOOGLE_BENCHMARKS` | OFF; Google Benchmark examples; may be ON together with custom benchmarks |
| `BOILERPLATE_BENCHMARK_GROUPS` | `all`; select `custom;google` or project-defined groups |
| `BOILERPLATE_BUILD_<TARGET>` | Per-benchmark switch, e.g. `BOILERPLATE_BUILD_LIBRARY1_BENCH` |
| `BOILERPLATE_BUILD_EXAMPLES` | OFF; explicit application/example targets |
| `BOILERPLATE_BUILD_QT_EXAMPLE` | OFF; Qt 6 Widgets example, enabled by `app-qt-*` presets |
| `BOILERPLATE_BUILD_PROPERTY_TESTS` | OFF; RapidCheck property-test example |
| `BOILERPLATE_BUILD_FUZZERS` | OFF; byte-fuzz harness example (`libfuzzer|aflpp|honggfuzz`) |
| `BOILERPLATE_BUILD_FUZZTESTS` | OFF; Google FuzzTest example |
| `BOILERPLATE_CXX_STANDARD` | 23; 17/20/23 supported |
| `BOILERPLATE_WARNINGS`, `BOILERPLATE_WARNINGS_AS_ERRORS` | ON / OFF; target-scoped warnings |
| `BOILERPLATE_HARDENING` | OFF; stack protector, Linux RELRO; avoids forcing executable PIE flags onto libraries |
| `BOILERPLATE_COVERAGE` | OFF; gcov-compatible instrumentation, requires GCC/Clang without LTO/PGO |
| `BOILERPLATE_CCACHE`, `BOILERPLATE_CLANG_TIDY`, `BOILERPLATE_UNITY_BUILD` | OFF; use the corresponding existing tools / CMake feature |
| `BOILERPLATE_FRAME_POINTERS` | OFF; preserve frame pointers for profiling/unwinding |
| `BOILERPLATE_INSTALL` | ON; package exports and application installation |
| `BOILERPLATE_PROJECT_CAPABILITIES` | `developer`; top-level project capability composition |
| `BOILERPLATE_EMBEDDED_PROJECT_CAPABILITIES` | `project-minimal`; behavior under `add_subdirectory()` |
| `BOILERPLATE_DEPENDENCY_PROVIDER` | `system`; `none|system|vcpkg|fetchcontent|cpm` bootstrap metadata/toolchain mode |
| `BOILERPLATE_COMPILER_CACHE` | `auto`; `sccache|ccache|none` project launcher policy |
| `BUILD_DOCS`, `ENABLE_PACKAGING` | OFF; append `docs` / `packaging` project capabilities in this example root |
| `BOILERPLATE_FETCH_DEPENDENCIES` | OFF; explicitly permit pinned FetchContent fallback |
| `BOILERPLATE_PBT_BACKEND` | `rapidcheck`; property-testing backend |
| `BOILERPLATE_FUZZ_BACKEND` | `libfuzzer`; `libfuzzer|aflpp|honggfuzz` |
| `BOILERPLATE_FUZZ_SANITIZER` | `address-undefined`; fuzz-harness instrumentation |
| `BOILERPLATE_FUZZTEST_MODE` | `unit`; `unit|fuzzing|libfuzzer` |

The checked-in `vcpkg.json` exposes optional manifest features `tests`, `pbt`,
`benchmarks`, `graphics`, and `qt`; byte-fuzz engines remain host tools/compiler
wrappers rather than library dependencies. The manifest baseline is pinned, so
CI/local installs resolve the same port graph; package versions come from that
baseline unless a feature genuinely needs a separate minimum constraint.

Find installed packages with `CMAKE_PREFIX_PATH` or use a package-manager toolchain
via `CMAKE_TOOLCHAIN_FILE` **on the initial configure**. Default presets do not
require vcpkg. Disabled components do not search for their optional dependencies.
There are no unconditional clang-tidy/IWYU/ccache invocations or global optimization
flags. The reusable core lives in `lib/cmake/`; the root `cmake/` directory is now a
thin higher-level execution layer rather than a duplicate build implementation.

With `BOILERPLATE_DEPENDENCY_PROVIDER=vcpkg`, an explicit `CMAKE_TOOLCHAIN_FILE`
takes priority. Otherwise bootstrap and `build_all.*` resolve vcpkg in this order:
`BOILERPLATE_VCPKG_ROOT`, CMake variable `VCPKG_ROOT`, environment `VCPKG_ROOT`,
`vcpkg/`, `external/vcpkg/` or `third_party/vcpkg/` under the source directory,
the `vcpkg` executable in `PATH` (following symlinks), `vcpkg/` under `HOME`,
`USERPROFILE` or `LOCALAPPDATA`, then `VSINSTALLDIR/VC/vcpkg`.
Candidates must contain `scripts/buildsystems/vcpkg.cmake`; an invalid explicit
root fails instead of silently selecting another installation. The selected root
is printed during configuration. Nothing is downloaded by discovery itself.
The Visual Studio `CMakeSettings.json` configurations use this same bootstrap;
no machine-specific drive/path is required. Use a fresh build directory when
switching an already cached toolchain.

## Project capabilities

Project capabilities own **project lifecycle and workflows**, not target compile/link
semantics. They compose independently from `POLICIES` and have configure/finalize hooks:

```cmake
boilerplate_project(
  TOP_LEVEL_CAPABILITIES developer docs
  EMBEDDED_CAPABILITIES project-minimal)

# targets are registered here

boilerplate_finalize_project() # analysis/docs/package/diagnostic finalizers see the complete graph
```

Primitive capabilities: `project-minimal`, `compile-commands`, `compiler-cache`,
`formatting`, `static-analysis`, `testing`, `property-testing`, `fuzzing`, `coverage-report`, `docs`,
`packaging`, `reproducible-build`, `build-info`, `diagnostics`, `cuda`, and
`web-deployment`. Convenience compositions are `developer`, `quality`, `distribution`,
`ci`, and `full`; they are only named lists, not mutually exclusive rails.

`developer` gives compile commands, optional compiler cache, format/analyze workflows,
CTest, build metadata and diagnostics. Missing optional developer tools are skipped unless
`BOILERPLATE_REQUIRE_PROJECT_TOOLS=ON`. `distribution` adds reproducible source-path
mapping, build metadata and component-aware CPack packaging. `build-info` exposes both
`build-info-<config>.json` and `boilerplate::build_info` / `<boilerplate/build_info.hpp>`.

Bootstrap concerns that must precede `project()` stay separate. `Bootstrap.cmake` rejects
in-source builds and can discover an installed vcpkg toolchain; it deliberately does
not choose a compiler/generator. Embedded mode defaults to `project-minimal`, so consuming
a library with `add_subdirectory()` does not acquire the parent's docs, analysis, packaging,
fuzzing or developer workflows.

Instrumentation and workflows are deliberately split: target policy `coverage` adds
compiler/linker instrumentation, while project capability `coverage-report` creates the
CTest/lcov report pipeline. Likewise Qt/graphics/runtime remain target policies; packaging
is project lifecycle. `boilerplate_enable_qt_deployment(target)` attaches Qt's native deploy
script when available.
 PCH and shaders remain explicit source-aware helpers instead of artificial
boolean capabilities; unity builds are a target policy.

## Per-target policies

Project presets choose the toolchain/configuration and provide defaults. Targets are
the composition unit. `POLICIES` can reset or layer build capabilities without
creating a preset for every combination:

```cmake
# Small std-only denominator even inside a heavily tuned parent build.
boilerplate_add_library(core
  SOURCES src/core.cpp INCLUDE_DIR include
  POLICIES minimal)

# Built-in runtime archetypes are already compositions of orthogonal pieces.
boilerplate_add_library(runtime_core
  SOURCES src/runtime.cpp INCLUDE_DIR include
  POLICIES runtime-dagflow)

# Capabilities remain composable: Qt/graphics do not reset runtime tuning.
boilerplate_add_executable(inspector
  SOURCES tools/inspector.cpp
  POLICIES runtime-dagflow qt-widgets)
```

Policies compose left-to-right. `POLICY_OPTIONS KEY value ...` is the final per-target
override. Policy hooks are the extension point for non-flag mechanics. Built-ins now include
`runtime-dagflow`, `runtime-webserver`, diagnostic runtime policies, Qt6 capability
policies, and Vulkan/GLFW/GLEW/GLM/ImGui capability policies. Shader compilation is
an explicit source-aware helper. See [`lib/README.md`](lib/README.md#target-policies-and-composition)
for the full composition model.

Control-flow policies are also reusable: `cfi`, `cfi-icall`, `cfi-vcall` and
`windows-cfg`. `runtime-hardened` composes `runtime`, `hardening` and `cfi`.
For example, `POLICIES runtime-hardened` enables Clang CFI with ThinLTO/lld on Linux;
Windows uses `POLICIES runtime hardening windows-cfg`. CFI traps by default;
`POLICY_OPTIONS CFI_DIAGNOSTICS ON` enables fatal diagnostics. The backend validates
the compiler and link requirements during configuration. See the
[control-flow API and DLL/plugin limits](lib/README.md#control-flow-protection).

```sh
cmake --preset app-debug
cmake --build --preset app-debug --target boilerplate_check_control_flow
```


### Property/PBT and fuzz stack

The reusable testing layer now separates RapidCheck property tests, byte-oriented
`LLVMFuzzerTestOneInput` fuzzing (libFuzzer/AFL++/honggfuzz), and Google FuzzTest.
See [`lib/README.md`](lib/README.md#property-testing-and-fuzzing) for the helper API,
compiler-wrapper requirements and vcpkg `pbt` feature.

## Shaders, plugins and deployment

The `app-qt-debug` and `app-qt-release` presets build the Qt 6 Widgets example
with matching configure, build, test and workflow presets:

```sh
cmake --workflow --preset app-qt-debug
# Equivalent individual steps:
cmake --preset app-qt-release
cmake --build --preset app-qt-release --parallel 4
ctest --preset app-qt-release
# Launch the window on a desktop:
./out/build/app-qt-release/examples/qt/qt_widgets_example
```

Install Qt 6 Core/Gui/Widgets development packages and tools. For a separate Qt
SDK, pass `-DCMAKE_PREFIX_PATH=/path/to/Qt/6.x/platform` on configuration.
The example uses the `qt-widgets` target policy and exercises AUTOMOC, AUTOUIC
and AUTORCC. Its smoke test uses `QT_QPA_PLATFORM=offscreen` and exits automatically,
so CTest requires no display server. Ordinary presets keep the Qt example disabled.
QML/Quick applications can use the existing `qt-qml-app` policy on their targets;
these two presets select the Widgets example.

CUDA targets use `cuda`, `cuda-debug`, `cuda-profiled`, `cuda-fast-math`, or the
`runtime-cuda` composition after enabling the `cuda` project capability.
The `app-cuda-debug` and `app-cuda-release` presets enable that capability with
Debug/Release configuration and provide matching build, test and workflow presets:

```sh
cmake --workflow --preset app-cuda-release
# Or configure explicitly (choose architectures for your deployment):
cmake --preset app-cuda-debug -DBOILERPLATE_CUDA_ARCHITECTURES=75
cmake --build --preset app-cuda-debug --parallel 4
ctest --preset app-cuda-debug
cmake --build --preset app-cuda-debug --target boilerplate_check_cuda
```

These presets require NVIDIA nvcc and default to `native` GPU architectures.
Without a working GPU/driver, override the architecture as above. CUDA policies
are still selected per target; the Debug preset alone does not enable device
debugging (`cuda-debug`). The sample application remains CPU-only; the explicit
`boilerplate_check_cuda` target builds the CUDA fixtures.
See [CUDA profiles and checks](lib/cmake/docs/Cuda.md) for device architectures,
runtime linkage, compatibility limits and a real nvcc regression check.

Shader helpers support GLSL/SPIR-V and HLSL/DXC, named variants and transitive
include dependencies. The full application layer is semantic rather than CMake-type
driven: `boilerplate_add_application()` creates a hosted application image,
`boilerplate_add_runtime()` creates a private linkable runtime image, and
`boilerplate_add_plugin()` creates a runtime-loaded extension. `HOST` is an
orthogonal execution role: create one with `boilerplate_add_host()` and attach a
typed edge with `boilerplate_host_application()` or `boilerplate_host_plugin()`.
The compatibility helper `boilerplate_add_apphost()` remains sugar for the common
application case.

Plugin composition and plugin placement are deliberately separate. An
`APPLICATION -> PLUGIN` edge says that the plugin belongs to the application's
extension set. With no explicit plugin host it follows the application's hosts
(the normal in-process/co-hosted case); a `HOST -> PLUGIN` edge gives it explicit
execution placement, for example a dedicated sandbox/plugin process. The framework
deploys the resulting topology but does not impose a universal plugin callback ABI:
the application/runtime or custom plugin host owns loading and negotiation.

Ordinary `boilerplate_add_library()` targets stay consumer-facing and belong to the
standalone core slice; `boilerplate_add_executable()` remains available for genuine
standalone tools. `boilerplate_install_application()` deploys from the application
root into a private module graph (`bin/`, `lib/<app>/`, `lib/<app>/plugins/`,
`share/<app>/`), while `boilerplate_install_host()` supports standalone/custom host
roots such as plugin hosts. See the [delivery API](cmake/Delivery.md) and the
`boilerplate_check_execution_model` regression target.

## Optimization profiles

`BOILERPLATE_PROFILE` is the project/configuration default; target policies may override its optimization choices.

`BOILERPLATE_PROFILE`: `custom`, `debug`, `relwithdebinfo`, `release`, `lto`
(ThinLTO), `full-lto`, `native-thinlto`, `native-full-lto`, `o3` (release + symbols),
`o3-lto`, `pgo-generate`, `pgo-use`, `lto-pgo-generate`, `lto-pgo-use`,
`native-full-lto-pgo-generate`, `native-full-lto-pgo-use`.

Individual knobs remain available: `BOILERPLATE_LTO_MODE=none|thin|full`,
`BOILERPLATE_ENABLE_NATIVE`, `BOILERPLATE_DEBUG_SYMBOLS`,
`BOILERPLATE_ENABLE_NO_SEMANTIC_INTERPOSITION`, `BOILERPLATE_ENABLE_NO_PLT`,
`BOILERPLATE_ENABLE_GC_SECTIONS`, `BOILERPLATE_USE_LLD`, `BOILERPLATE_ENABLE_ICF`,
`BOILERPLATE_ARTIFACT_SUFFIX`. ELF-specific switches are applied only on Linux.
`BOILERPLATE_SANITIZER=none|address|undefined|address-undefined|thread|leak`.

Useful presets: `lib-static`, `lib-shared`, `lib-aggressive` (native Full LTO,
section GC, no-PLT, no semantic interposition, lld/ICF), `lib-address-undefined`,
`lib-thread`, `app-asan`, `app-tsan`, `app-hardening`, `app-coverage`, `app-fuzz`.
Named profiles own build type/LTO/PGO and require single-config generators.
For Ninja Multi-Config/Visual Studio use `custom` and select `--config` explicitly.
Native profiles target the build CPU; use ordinary release for portable distribution.
MSVC supports ordinary builds/full IPO; GNU-style Clang is required for ThinLTO
and the supplied PGO/fuzzer profiles. Unsupported combinations fail at configure time.

## General research harness

For repeatable runtime/server experiments, `lib/cmake/benchmark/Harness.cmake` exposes a
self-contained CMake process harness shipped inside the reusable `lib/cmake/` tree.
Running the harness does not require Python.

```cmake
boilerplate_add_harness(runtime_matrix
  TARGET runtime_bench
  CASES "${CMAKE_CURRENT_SOURCE_DIR}/bench/cases.json"
  ROUNDS 9 WARMUP_RUNS 2 TIMEOUT 120
  AFFINITY physical RANDOMIZE
  METRICS run_p50_us payload_tasks_per_second
  INVARIANTS checksum)
```

The generic runner owns subprocess lifecycle, process-group timeout/kill, CPU topology
and affinity, SHA256 provenance, raw logs, randomized rounds, JSON metric summaries,
invariant checks and optional Linux `perf stat` parsing. Domain semantics stay in the
project adapter/cases file. See the
[harness guide](lib/cmake/benchmark/README.md) and
[CMake module map](lib/cmake/README.md).

## Custom harness AND Google Benchmark

Both can be enabled together:

```sh
# Uses installed benchmark package. Add the last switch to permit downloading it.
cmake --preset lib-bench-both -DBOILERPLATE_FETCH_DEPENDENCIES=ON
cmake --build --preset lib-bench-both --parallel 4
ctest --preset lib-bench-both
```

Normal builds never execute measurements. CTest runs small correctness cases and
Google Benchmark registration listing. Explicit measurement commands:

```sh
cmake --build --preset lib-bench-both --target run_sum_small
cmake --build --preset lib-bench-both --target run_library1_google_bench
cmake --build --preset lib-bench-both --target run_group_custom
```

`boilerplate_benchmarks` builds all enabled benchmarks; `benchmarks_custom` and
`benchmarks_google` build individual groups. A `run_group_*` executes its scenarios
sequentially even with `--parallel`; running one scenario does not run its siblings.
Independent groups/manual invocations can still overlap; avoid that for comparisons.
Select a group with `-DBOILERPLATE_BENCHMARK_GROUPS=custom` or disable a binary with
`-DBOILERPLATE_BUILD_LIBRARY1_GOOGLE_BENCH=OFF`; this also avoids finding Google Benchmark.

The **process harness** accepts any executable. Knobs:
`BOILERPLATE_RUN_REPEATS=5`, `BOILERPLATE_RUN_WARMUP=1`,
`BOILERPLATE_RUN_TIMEOUT=60`, `BOILERPLATE_RESULTS_DIR`,
`BOILERPLATE_<SCENARIO>_ARGS` (CMake argument list), `BOILERPLATE_COMMAND_PREFIX`.
Example Linux prefix: `'-DBOILERPLATE_COMMAND_PREFIX=taskset;-c;2'` or
`'-DBOILERPLATE_COMMAND_PREFIX=perf;stat;--'`. Tools are supplied by the caller;
CMake does not change CPU governor, affinity or privileges automatically.

Each run creates a unique result directory with stdout/stderr per invocation,
exit/timeout status, arguments, executable SHA256, source revision when available,
profile/compiler settings and min/median/mean/p95 in microseconds. Environment
variable names are recorded, not their values. The timer is CMake wall time for
the entire subprocess, including startup; warmups launch separate processes.
Use it for end-to-end workloads. Short timings and wall-clock adjustments are not
a basis for microbenchmark claims. Failed runs fail the target and retain logs.

**[Google Benchmark](https://google.github.io/benchmark/user_guide.html)** provides
in-process timing, repetitions and JSON/CSV reporting. Its example runs once through
the process wrapper and uses its own repetitions; its native JSON is under
`results/google/` (same target/config overwrites that native file on another run).
The independent process wrapper logs remain unique. The sample uses
`DoNotOptimize`; replace its operation with your workload. Fallback versions are
pinned to Google Benchmark v1.9.5 and GoogleTest v1.17.0 and can be overridden via
`BOILERPLATE_GOOGLE_BENCHMARK_TAG` / `BOILERPLATE_GOOGLETEST_TAG`.
Offline checkouts work through standard `FETCHCONTENT_SOURCE_DIR_GOOGLEBENCHMARK`
and `FETCHCONTENT_SOURCE_DIR_GOOGLETEST` overrides with fetching enabled.

## Checks, GoogleTest and fuzzing

```sh
cmake --workflow --preset app-google-tests
cmake --build --preset app-debug --target boilerplate_check
ctest --preset app-debug -L smoke
ctest --preset app-google-tests -L google
cmake --preset app-fuzz
cmake --build --preset app-fuzz
ctest --preset app-fuzz -L fuzz           # bounded -runs=1 smoke
# Explicit longer fuzzing:
cmake --build --preset app-fuzz --target run_fuzz_target
```

Plain checks return nonzero on failure (work with NDEBUG). GoogleTest uses CMake's
`GoogleTest` discovery module. libFuzzer uses Clang's sanitizer runtime, keeps corpus
under the build tree and has bounded explicit run targets. To fuzz a linked library,
instrument its code too; instrumenting the fuzz entry alone does not add coverage
to separately compiled dependencies. Sanitizer smoke validation in restricted
ptrace environments may need `ASAN_OPTIONS=detect_leaks=0`; this disables leak
checking only for that invocation, not in the presets.

## API documentation

Documentation is generated directly by CMake's `doxygen_add_docs()` in
`lib/cmake/project/Documentation.cmake`; Python is not required. CMake generates
the Doxyfile in the build directory. Install Doxygen and optionally Graphviz
(`dot`) for diagrams, then run:

```sh
cmake -S . -B out/build/docs -G Ninja -DBUILD_DOCS=ON
cmake --build out/build/docs --target docs
```

Open `out/build/docs/html/index.html`. The documentation includes the project
guides and the public `proj`, `lib1` and `lib2` APIs, with parameters, return
values, integer-overflow preconditions and worker-thread behavior. Tests,
benchmarks and generated build trees are excluded from the API inputs.
`BOILERPLATE_DOC_INPUTS` overrides the input paths. Doxygen warnings fail the
docs target by default; `BOILERPLATE_DOC_WARN_AS_ERROR=OFF` makes them nonfatal.
Generation does not require compiling the application or downloading packages.

## PGO and build matrices

```sh
cmake --preset lib-native-full-lto-pgo-generate
cmake --build --preset lib-native-full-lto-pgo-generate --target boilerplate_pgo_merge
cmake --preset lib-native-full-lto-pgo-use
cmake --build --preset lib-native-full-lto-pgo-use
ctest --preset lib-native-full-lto-pgo-use
```

Training is explicit. `boilerplate_pgo_train` trains; `boilerplate_pgo_merge_only`
merges existing profiles; `boilerplate_pgo_merge` does both. Register realistic
bounded training via `boilerplate_pgo_workload` or scenario `PGO_ARGS`.
`BOILERPLATE_PGO_DIR`, `BOILERPLATE_PGO_MERGED_PROFILE`, `BOILERPLATE_PGO_PROFILE`,
`BOILERPLATE_LLVM_PROFDATA` control paths/tools. Updated profiles invalidate object
files, including later `target_sources()` additions in their target directory.
Use fresh raw profile directories after changing code. GCC manual PGO uses the same
build/object paths for generate/use, with no LLVM merge step.

```sh
cmake '-DPRESETS=app-debug;app-release;lib-static;lib-shared' -DJOBS=4 \
  -P lib/cmake/build/BuildMatrix.cmake
# Or the thin shell/PowerShell wrapper:
./build_all.sh '-DPRESETS=app-debug;app-release' -DJOBS=4
```

`build_all.sh` defaults to `MATRIX_PROFILE=all`: core debug/release plus `app-vcpkg-all`. It discovers vcpkg automatically; set `VCPKG_ROOT` to override or use `-DMATRIX_PROFILE=core` to skip package-manager coverage.

The matrix configures, builds, tests and installs each preset to
`out/artifacts/<preset>`. Set `ARTIFACT_DIR`, `RUN_TESTS=OFF`,
`INSTALL_ARTIFACTS=OFF`, or `CONFIGURE_ARGS` as needed. CMake install handles native
filenames/symlinks/export packages; there is no filename globbing for a specific
project. Packages include `share/<project>/build-info-<config>.json` with public
build settings and source revision/dirty state at configuration time.
For a Clang PGO pair, list generate before use and add `-DTRAIN_PGO=ON` explicitly.
Without it the matrix never trains; a fresh use preset fails without its profile.
Workflow presets use native `cmake --workflow` for one configure/build/test chain.

## Examples, allocators, references and comparisons

Examples are first-class executable workloads rather than a separate build model:

```cmake
boilerplate_add_example(allocator_example
  SOURCES examples/allocator.cpp
  SMOKE
  PGO
  LABELS allocator)
```

The helper creates the executable, adds it to `boilerplate_examples`, registers
`run_<name>` and the shared `run_group_examples` scenario target, and optionally
adds a bounded CTest smoke check and PGO workload. Building examples never runs
them implicitly.

```sh
cmake --preset app-examples -DBOILERPLATE_ALLOCATOR=mimalloc
cmake --build --preset app-examples --target boilerplate_examples
cmake --build --preset app-examples --target run_allocator_example
cmake --build --preset app-examples --target run_group_examples
ctest --preset app-examples -L allocator
```

`system`, `mimalloc`, `tbbmalloc` select an **explicit allocation adapter**.
`boilerplate_use_allocator(target)` links the selected dependency and defines
`BOILERPLATE_USE_MIMALLOC` / `BOILERPLATE_USE_TBBMALLOC`. The example shows matching
allocation/free calls. This does not globally replace malloc/new. Libraries using
such dependencies must also expose the appropriate installed `find_dependency()`.

For an old version or another implementation:

```sh
cmake --preset app-debug -DBOILERPLATE_REFERENCE_SOURCE_DIR=/path/to/reference \
  '-DBOILERPLATE_REFERENCE_CMAKE_ARGS=-DCMAKE_BUILD_TYPE=Release;-DBUILD_TESTING=OFF'
cmake --build --preset app-debug --target reference
```

This uses CMake `ExternalProject` with a separate cache and target namespace.
Reference builds are excluded from ALL; sources are explicit and not downloaded.
The API also supports explicit reference tests/installation. The project's adapter
must provide comparable workloads; CMake cannot infer equivalent APIs or settings.

For two successful process-harness outputs with matching scenario/arguments:

```sh
cmake -DBASELINE=/path/before/result.json -DCANDIDATE=/path/after/result.json \
  -DMAX_REGRESSION_PERCENT=10 -P lib/cmake/benchmark/CompareResults.cmake
```

This compares median end-to-end time; the threshold is optional and must account for
noise. Google Benchmark results use its official `tools/compare.py` through
`boilerplate_add_google_comparison()` ([API](lib/README.md)); Python and upstream
Python requirements are needed only for that optional comparison tool. Build policy,
process harness, matrix and simple comparison are implemented in CMake.

## Containers

Docker is deliberately **outside** the CMake capability graph. The Dockerfile consumes
the same public presets/install rules as a host build and has four explicit stages:
`dev -> build -> test -> runtime`. The default base is `debian:trixie-slim`: the dev
stage installs the normal GCC/Clang/CMake/Ninja toolchain plus analysis, coverage and
AFL++ tools from Debian packages, while the runtime stays on the same glibc family.
The runtime stage copies the CMake install tree; it does not know the project's internal
build-directory layout. Override `DEBIAN_IMAGE` at Docker build time if another Debian
13-compatible base is desired.

Native Bash and PowerShell wrappers keep common container commands short. The host
only needs Bash or PowerShell and Docker (or Podman); Python and CMake run inside the
image, not as prerequisites for the wrapper.

```sh
bash tools/container.sh dev
bash tools/container.sh dev --base-image debian:trixie-slim
bash tools/container.sh shell
bash tools/container.sh test --preset app-release
bash tools/container.sh build --preset app-release
bash tools/container.sh run --no-build -- --example "argument with spaces"
bash tools/container.sh clean
```

PowerShell uses native parameter names:

```powershell
./tools/container.ps1 dev
./tools/container.ps1 test -Preset app-release
./tools/container.ps1 shell -NoBuild
./tools/container.ps1 run -NoBuild -AppArgs @('--example', 'argument with spaces')
./tools/container.ps1 clean
```

Both wrappers support an image name (`--image` / `-Image`), an engine executable
(`--docker` / `-Docker`), and build flags (`--pull` / `-Pull`, `--no-cache` / `-NoCache`).
The default image name is `cmake-boilerplate`; dev/test stages use its `:dev`/`:test`
tags. `shell` and `run` build their image first unless `--no-build` / `-NoBuild` is set.
`clean` removes these three local image tags. Engine failures return a nonzero exit code.

`--preset` is simply forwarded as `CMAKE_PRESET` to the Docker build. Use another
preset when the image contains the corresponding toolchain/dependencies. `.dockerignore`
keeps host build trees, profiles and a local vcpkg checkout out of the context. Docker
is optional; no configure/build/test target requires a Docker daemon.

## Validation and platform limits

`boilerplate_check_cmake` builds a differently named generic fixture, tests installed
shared/static packages after relocation, checks late PGO source dependencies, and then
runs the two intentionally different example-library package/relocation consumers.
`boilerplate_harness_checks` covers quoted arguments, environment, cwd, warmups,
repetitions, JSON output, process failures and timeout propagation.
Linux/Clang/GCC are exercised locally. Windows/macOS paths and custom multi-config
builds are supported by design; they still need native platform CI before claiming
platform validation. Docs, packaging and the external container workflow remain optional.

### vcpkg registry checkout preflight

`build_all.*` validates the manifest `builtin-baseline` against the Git checkout at
the resolved vcpkg root before configuring a vcpkg preset. A shallow or stale checkout is
reported with a concrete `git fetch` repair command instead of failing later from
inside `vcpkg.cmake`.

### Export libraries as vcpkg ports

The library boilerplate can generate local or archive-backed overlay ports with
`boilerplate_vcpkg_port()`, including triplet-controlled shared/static builds and
CMake package fixups. See [vcpkg packaging](lib/README.md#publishing-libraries-through-vcpkg)
for the API and ready-to-install `library1` / `library2` examples.

Project-owned overlays live in `vcpkg/ports/` and `vcpkg/triplets/`, registered by
`vcpkg-configuration.json`. Existing vcpkg presets pick them up through the root
manifest; `vcpkg-linux-shared` demonstrates the custom Linux shared triplet.
See [the overlay layout and commands](vcpkg/README.md).

### Prepare a development host

Use `./setup-host.sh --install --profile dev` on Linux/macOS or
`./setup-host.ps1 -Install -Profile dev` on Windows to install missing build,
editor, analysis, formatting, documentation and packaging tools plus vcpkg. Activate
`out/host-tools/env.sh` (Unix) or `out/host-tools/env.ps1` (PowerShell) afterwards.
The installers use only Bash/PowerShell; there is no Python, pip or venv bootstrap.
`--dry-run` / `-DryRun` shows commands; `--check` / `-Check` reports missing tools.
Profiles `minimal`, `dev` (default), and `ci` share one tool matrix. Every run reports
what was already available, what was installed and what is still missing.
The same entry points are available under `scripts/`.
The benchmark/process harness runs in CMake; bootstrap does not check Python.
See [host setup](scripts/README.md) for package managers, the tool matrix and
separately provisioned Python/SDK workflows.



### Visual Project scheme

```mermaid

flowchart LR
    subgraph Build["Build artifacts"]
        APP["TEST_PROJECT"]
        L1["library1_shared"]
        L2["library2_shared"]
        L1S["library1_shared_smoke"]
        L2S["library2_shared_smoke"]
        AC["application_checks"]

        APP --> L1
        APP --> L2
        L1S --> L1
        L2S --> L2
    end

    subgraph Testing["Testing"]
        CHECK["check"]
        BCHECK["boilerplate_check"]
        BTESTS["boilerplate_tests"]

        CHECK --> BCHECK
        BCHECK --> BTESTS

        BTESTS --> APP
        BTESTS --> AC
        BTESTS --> L1S
        BTESTS --> L2S
    end

    subgraph Regression["Infrastructure regressions"]
        FULL["boilerplate_check_full"]
        CMAKE["boilerplate_check_cmake"]
        EXEC["boilerplate_check_execution_model"]
        DELIVERY["boilerplate_check_delivery"]

        CUDA["boilerplate_check_cuda"]
        SHADERS["boilerplate_check_shaders"]
        FLOW["boilerplate_check_control_flow"]

        FULL --> CMAKE
        FULL --> EXEC
        FULL --> DELIVERY
    end

    subgraph Infrastructure["Project infrastructure"]
        CONFIG["boilerplate_config"]
        BUILDINFO["boilerplate_build_info<br/>INTERFACE"]
    end
```



### Capablity graph

```mermaid
flowchart TB
    FULL["full"]
    DEV["developer"]
    QUALITY["quality"]
    DIST["distribution"]
    CI["ci"]

    FULL --> DEV
    FULL --> QUALITY
    FULL --> DOCS
    FULL --> DIST

    DEV --> COMPILE["compile-commands"]
    DEV --> CACHE["compiler-cache"]
    DEV --> FORMAT["formatting"]
    DEV --> STATIC["static-analysis"]
    DEV --> TEST["testing"]
    DEV --> BUILDINFO["build-info"]
    DEV --> DIAG["diagnostics"]

    QUALITY --> TEST
    QUALITY --> PROP["property-testing"]
    QUALITY --> FUZZ["fuzzing"]
    QUALITY --> STATIC

    PROP --> TEST
    FUZZ --> TEST
    COVERAGE["coverage-report"] --> TEST

    DIST --> BUILDINFO
    DIST --> REPRO["reproducible-build"]
    DIST --> PACKAGE["packaging"]
    DIST --> DIAG

    CI --> COMPILE
    CI --> TEST
    CI --> STATIC
    CI --> BUILDINFO
    CI --> DIAG

    MIN["project-minimal"]
    CUDA["cuda"]
    WEB["web-deployment"]
    DOCS["docs"]

```


### Configure/finalize semantics

```mermaid
flowchart LR
    subgraph Configure["configure phase"]
        CC["compile-commands"]
        CACHE["compiler-cache"]
        SA["static-analysis"]
        TEST["testing"]
        REPRO["reproducible-build"]
        INFO["build-info"]
        CUDA["cuda"]
    end

    subgraph Targets["project target graph"]
        TARGETS["add_library / add_executable / policies / registration"]
    end

    subgraph Finalize["finalize phase"]
        FORMAT["formatting"]
        SA2["static-analysis"]
        TEST2["testing"]
        PROP["property-testing"]
        FUZZ["fuzzing"]
        COV["coverage-report"]
        DOCS["docs"]
        PACKAGE["packaging"]
        DIAG["diagnostics"]
        WEB["web-deployment"]
    end

    Configure --> TARGETS
    TARGETS --> Finalize
```
# CUDA target profiles

The `cuda` project capability enables the language before targets are created.
The `cuda` target policy configures individual targets. Ordinary projects do not
discover or require the CUDA Toolkit unless they enable that capability.

```cmake
include(cmake/Boilerplate.cmake)
boilerplate_project(TOP_LEVEL_CAPABILITIES developer cuda)

boilerplate_add_library(gpu_compute
  SOURCES src/kernels.cu src/device_functions.cu src/host.cpp
  INCLUDE_DIR include
  POLICIES runtime-cuda cuda-profiled)

boilerplate_add_executable(compute_demo
  SOURCES src/main.cpp
  LIBRARIES gpu_compute::gpu_compute
  POLICIES runtime-cuda)
boilerplate_finalize_project()
```

`runtime-cuda` composes `runtime` and `cuda`, resetting CPU tuning through the
runtime's `minimal` baseline. The plain `cuda` policy preserves existing target
settings and validates compatibility. Both use NVIDIA nvcc; Clang's CUDA driver
is not currently supported by these policies.

| Policy | Effect |
| --- | --- |
| `cuda` | CUDA standard/runtime properties and separate device compilation |
| `runtime-cuda` | `runtime` + `cuda` |
| `cuda-debug` | CUDA device debugging (`-G`) and debug symbols |
| `cuda-profiled` | CUDA line information without enabling device debugging |
| `cuda-fast-math` | Explicit opt-in to nvcc's fast math semantics |

Debug and profiled policies override each other's device debug/line-info choices.
Fast math is OFF by default and can change numerical results. nvcc's device debug
mode disables device optimizations by default; use line information for profiling.
See the [NVIDIA compiler options](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/).

Defaults:

- `BOILERPLATE_CUDA_STANDARD=20` (supported: 17, 20; independent of C++23 host code).
- `BOILERPLATE_CUDA_ARCHITECTURES=native` (use explicit architectures for CI/distribution).
- `BOILERPLATE_CUDA_SEPARABLE_COMPILATION=ON` (cross-file device calls/device linking).
- `BOILERPLATE_CUDA_RUNTIME_LIBRARY=Static` (`Static`, `Shared`, `None`).

Per-target settings use the same `POLICY_OPTIONS` mechanism as CPU policies:

```cmake
boilerplate_add_executable(gpu_tool SOURCES main.cu
  POLICIES runtime-cuda
  POLICY_OPTIONS CUDA_STANDARD 17 CUDA_RUNTIME_LIBRARY Shared CUDA_LINEINFO ON)
set_property(TARGET gpu_tool PROPERTY CUDA_ARCHITECTURES "75;86")
```

Other target keys are `CUDA`, `CUDA_SEPARABLE_COMPILATION`, `CUDA_DEVICE_DEBUG`
and `CUDA_FAST_MATH`. `minimal` resets CUDA enablement and device flags. Architecture
lists use the native [CMake CUDA_ARCHITECTURES property](https://cmake.org/cmake/help/latest/prop_tgt/CUDA_ARCHITECTURES.html).
`None` runtime linkage is an advanced choice: the caller must supply required runtime
symbols. CUDA toolkit/host-compiler/architecture compatibility still applies.

Select a toolkit or supported host compiler on the initial configure with
`CMAKE_CUDA_COMPILER` / `CMAKE_CUDA_HOST_COMPILER`. Without a GPU/driver, avoid
`native` and pass e.g. `-DBOILERPLATE_CUDA_ARCHITECTURES=75`. The example architecture
is a build-check baseline, not a recommendation for all applications.

C++ warning flags are scoped to C++ compilation; CUDA-specific flags are scoped
to CUDA. CPU LTO/PGO, sanitizers, CFI/CFG, hardening and CPU-specific tuning on a CUDA
target fail with a configure-time explanation. Keep such policies on separate CPU
targets; they are not CUDA device instrumentation. This restriction does not make
arbitrary instrumented CPU dependencies compatible with nvcc's linker automatically.

## Validation

From the repository root, `app-cuda-debug` and `app-cuda-release` enable
`developer;cuda` capabilities and select Debug/Release builds. Matching configure,
build, test and workflow presets are available. They default to `native`
architectures and do not apply target policies automatically: use `runtime-cuda`
on GPU targets and add `cuda-debug` for device debugging or `cuda-profiled` for
line information. The sample application itself remains CPU-only.

```sh
cmake --workflow --preset app-cuda-release
# Without a working GPU/driver, configure an explicit architecture instead:
cmake --preset app-cuda-debug -DBOILERPLATE_CUDA_ARCHITECTURES=75
cmake --build --preset app-cuda-debug
ctest --preset app-cuda-debug
cmake --build --preset app-cuda-debug --target boilerplate_check_cuda
```

The CUDA fixtures can also be checked from an ordinary CPU configuration:

```sh
cmake --preset app-debug
cmake --build --preset app-debug --target boilerplate_check_cuda
# Standalone, with an optional explicit host compiler:
cmake -DCHECK_BINARY=/tmp/cuda-check -DCHECK_CUDA_HOST_COMPILER=/path/to/g++ \
  -P lib/tests/cmake/verify_cuda.cmake
```

The check uses real nvcc, shared/static libraries containing both C++ and CUDA,
cross-file device calls, executable device linking, static/shared CUDA runtime
selection and all three device flag profiles. Host-only smoke executables run
without launching a kernel. It also checks rejection of missing language setup,
CPU LTO/sanitizers and unsupported CUDA standards. `CHECK_GENERATOR=Ninja Multi-Config`
selects the multi-config check. GPU execution and numerical correctness require
application-specific tests on a machine with a working NVIDIA driver/GPU.

# Shaders, plugins and application delivery

These helpers are included by `Boilerplate.cmake`. Ordinary inclusion does not
search for shader compilers or deployment tools. All workflows use native CMake;
Python is not required.

## Shader compilation

```cmake
boilerplate_add_executable(viewer SOURCES main.cpp)
boilerplate_add_glsl_shaders(viewer
  NAME forward
  SOURCE_DIR shaders
  SOURCES mesh.vert mesh.frag
  INCLUDE_DIRS shaders/include
  DEFINES LIGHT_COUNT=4
  COPY_TO_RUNTIME)
boilerplate_add_glsl_shaders(viewer
  NAME shadow
  SOURCE_DIR shaders
  SOURCES mesh.vert
  INCLUDE_DIRS shaders/include
  DEFINES SHADOW_PASS=1
  COPY_TO_RUNTIME)

boilerplate_add_hlsl_shaders(viewer
  NAME tonemap
  SOURCE_DIR shaders
  SOURCES tonemap.hlsl
  PROFILE ps_6_0 ENTRY_POINT main
  FORMAT DXIL # or SPIRV, with a DXC build supporting SPIR-V
  COPY_TO_RUNTIME)
```

Each call declares a named variant. A name must be unique within a target.
`boilerplate_add_shaders()` is the common API with `LANGUAGE GLSL|HLSL`.
GLSL prefers `glslc`, then `glslangValidator`; HLSL uses `dxc`.
`COMPILER` selects a compiler path/name; `BACKEND glslc|glslang|dxc` is useful for
wrappers or explicitly selecting a GLSL backend. The GLSL wrapper also honors
`Vulkan_GLSLC_EXECUTABLE` when no backend/compiler is explicitly selected.
GLSL can discover supported shader suffixes recursively when `SOURCES` is omitted;
HLSL requires explicit sources sharing the specified profile and entry point.

`DEFINES`, `INCLUDE_DIRS` and `OPTIONS` are lists. `DEPENDS` accepts extra files or
generator targets, such as a target producing an include before the first build.
Compiler-generated depfiles track transitive includes on subsequent builds.
Known absolute source/include prefixes are escaped for directories containing
spaces. Keep transitive include filenames themselves free of whitespace: shader
compiler depfile formats do not consistently preserve those filename boundaries.
DXC needs separate dependency-generation and compilation invocations.
See the [DXC option definitions](https://github.com/microsoft/DirectXShaderCompiler/blob/main/include/dxc/Support/HLSLOptions.td).

Outputs are `<OUTPUT_DIR>/<config>/<variant>/<source-relative-path>.spv|.dxil`;
the default output directory is `<binary-dir>/shaders/<target>`. The unnamed
`default` variant omits its variant subdirectory. Debug and Release have separate
outputs. Files outside `SOURCE_DIR` and duplicate output paths are rejected.
The helper appends outputs to `BOILERPLATE_SHADER_OUTPUTS` on the owner target;
use `TARGET_GENEX_EVAL` when evaluating that property inside generator expressions.

Building the owner or `<target>_shaders` builds all variants. With `COPY_TO_RUNTIME`,
copies under `<executable-dir>/shaders/<variant>` are refreshed even when no C++
file changed; deleted copies are restored on the next build. Register shaders
before calling `boilerplate_install_application()` to install their binaries too.

## Plugins and ABI

```cmake
boilerplate_add_plugin(renderer_plugin
  SOURCES plugin.cpp
  INCLUDE_DIRS include
  LIBRARIES renderer_core::renderer_core
  POLICIES minimal hardening)
```

This creates a `MODULE` library with hidden visibility, PIC and the normal target
policy machinery. Include the generated `renderer_plugin_export.h` and mark the
C entry point with `RENDERER_PLUGIN_EXPORT`. The binary has no `lib` prefix and
uses the platform's module suffix. Windows build-tree DLL dependencies known to
CMake are copied beside the plugin. Load the module at runtime; do not link a
host against a `MODULE` target.

`examples/plugins` provides a host using `LoadLibraryExW`/`dlopen`, symbol lookup,
ABI version/size validation, and a reload cycle. The contract passes fixed-width
values through one C entry point and a function table; it passes no STL objects,
exceptions or allocations across the boundary. The host retains state, finishes
calls, discards all plugin pointers, unloads, then loads the next generation.

```sh
cmake -S . -B out/build/plugins -G Ninja -DBOILERPLATE_BUILD_EXAMPLES=ON
cmake --build out/build/plugins --target plugin_host
ctest --test-dir out/build/plugins -R plugin_reload --output-on-failure
# The host accepts: plugin_host plugin [replacement-plugin] [resource-file]
```

This is an explicit reload example, not a background file watcher or an engine
state-migration system. A threaded host must stop calls and join plugin workers
before unloading; plugin-owned objects must be destroyed while its code is loaded.
Pass a different file path to load a replacement binary. Platform/architecture and
calling conventions still must match even with a C ABI.

CFI applies within its link unit. `cfi-icall` on a host calling arbitrary plugin
function pointers is not automatically compatible with a dynamically loaded module.
The example uses `minimal`; choose an explicit boundary strategy before applying
CFI to a real plugin host. The plugin helper rejects diagnostic CFI because its
UBSan runtime would need explicit integration with the host; trap-mode internal
CFI and Windows CFG remain available.

## Installed application layout

```cmake
boilerplate_add_executable(editor SOURCES main.cpp LIBRARIES engine_core::engine_core)
# Register shaders here, if any.
boilerplate_install_application(editor
  LIBRARIES engine_core::shared renderer_core::shared
  PLUGINS renderer_plugin
  RESOURCE_DIRS assets
  RUNTIME_DIRS "${vendor_runtime_directory}")
```

Do not also request the simple `INSTALL` option on the executable: this helper
owns its installation. All destinations follow relative `GNUInstallDirs` paths:

| Artifact | Destination under the installation prefix |
| --- | --- |
| Executable and dependent Windows DLLs | `bin/` |
| Shared libraries on Linux/macOS | `lib/` (or configured `CMAKE_INSTALL_LIBDIR`) |
| Plugins | `lib/<target>/plugins/` |
| Contents of resource directories | `share/<target>/` |
| Compiled shader variants | `share/<target>/shaders/` |

`LIBRARIES` explicitly lists owned shared dependencies, including transitive ones;
aliases are accepted. Static libraries need no runtime installation. `PLUGINS`
lists modules loaded dynamically. External dependencies of all registered binaries
are collected using CMake's native runtime dependency scanner. Imported shared
targets may also be listed explicitly. OS libraries are excluded by default;
`PRE_EXCLUDE_REGEXES` and `POST_EXCLUDE_REGEXES` extend the filters, and
`RUNTIME_DIRS` provides search directories. Missing/conflicting dependencies fail
installation. See [CMake runtime dependency sets](https://cmake.org/cmake/help/latest/command/install.html#runtime-dependency-set).

On Linux, runtime collection requires `patchelf`: installed libraries receive
`$ORIGIN` search paths so transitive third-party dependencies resolve after moving
the package. Only files recorded in the current installation manifest are modified.
Owned executables/plugins receive relative install RPATHs. macOS external libraries
must already use relocatable `@rpath`/`@loader_path` install names; arbitrary vendor
framework rewriting, app bundles, signing and notarization are outside this helper.
Qt applications should also use `boilerplate_enable_qt_deployment()`.

`NO_RUNTIME_DEPENDENCIES` disables external scanning and fixup; explicit target and
resource installation still works. Cross compilation requires this option and a
target-specific dependency packaging setup. `BOILERPLATE_INSTALL=OFF` disables
installation. Resources are copied during install, so changing them needs only a
new install. Build before installing; `cmake --install` does not build targets.

```sh
cmake --build out/build/plugins --parallel
cmake --install out/build/plugins --prefix out/stage --component Runtime
```

The same Runtime rules are used by CPack. Resolve resource/plugin locations from
the executable or explicit application settings, not the working directory.
The helper exposes `BOILERPLATE_INSTALL_PLUGIN_DIR` and
`BOILERPLATE_INSTALL_RESOURCE_DIR` target properties for project-generated config.

## Regression checks

```sh
cmake --build out/build/plugins --target boilerplate_check_delivery
cmake --build out/build/plugins --target boilerplate_check_shaders
```

Both checks exercise Ninja and Ninja Multi-Config. Delivery checks ABI mismatch,
missing entry point, reload, owned and transitive external libraries, resources,
and launching a relocated installation after deleting the original build trees.
Shader checks use real available compilers in paths containing spaces and exercise named variants, nested
include edits, no-op builds, runtime copy recovery, install and configuration
separation. A missing backend is reported as skipped; no available backend fails.
For strict checks, run `verify_shaders.cmake` with `REQUIRE_ALL_BACKENDS=ON`.
Linux CI installs all three compilers; Windows/macOS CI runs native delivery checks.



# Project capabilities

Project capabilities own repository/application lifecycle. They do **not** replace
target policies.

```text
Bootstrap.cmake       pre-project toolchain/provider + in-source guard
ProjectCapabilities  configure/finalize composition
TargetPolicies       compile/link semantics of one real CMake target
Workloads/Harness    execution and experiment workflows
```

Typical root:

```cmake
cmake_minimum_required(VERSION 3.26)
include(cmake/Bootstrap.cmake)
boilerplate_bootstrap()
project(app VERSION 1.0 LANGUAGES CXX)
include(CTest)
include(cmake/Boilerplate.cmake)

boilerplate_project(
  TOP_LEVEL_CAPABILITIES developer
  EMBEDDED_CAPABILITIES project-minimal)

boilerplate_add_executable(app SOURCES src/main.cpp
  POLICIES runtime-webserver)

boilerplate_finalize_project()
```

## Primitives

| Capability | Responsibility |
| --- | --- |
| `project-minimal` | no project-owned developer/distribution workflow |
| `compile-commands` | exports `compile_commands.json` |
| `compiler-cache` | configures `sccache`/`ccache` launcher when available |
| `formatting` | `format`, `format-check`, CMake formatting aggregate targets |
| `static-analysis` | clang-tidy/cppcheck/IWYU/clazy aggregate targets |
| `testing` | CTest/check lifecycle (top-level CMake still calls `include(CTest)`) |
| `property-testing` | aggregate RapidCheck/property-test lifecycle; inherits `testing` |
| `fuzzing` | libFuzzer/AFL++/honggfuzz byte harnesses and Google FuzzTest lifecycle; inherits `testing` |
| `coverage-report` | lcov/genhtml workflow; instrumentation is target policy `coverage` |
| `docs` | Doxygen target over configured source roots |
| `packaging` | component-aware CPack configuration |
| `reproducible-build` | enables reproducible source/debug path mapping by default |
| `build-info` | JSON manifest + `boilerplate::build_info` generated C++ header |
| `diagnostics` | resolved project/target summary + `boilerplate_config` target |
| `cuda` | explicitly enables/configures the CUDA language |
| `web-deployment` | aggregate deployment for registered Emscripten targets |

Compositions: `developer`, `quality`, `distribution`, `ci`, `full`.

Capabilities are named compositions, not mutually-exclusive project profiles. Define
project-local ones with `boilerplate_define_project_capability(... INHERITS ...
CONFIGURE_HOOKS ... FINALIZE_HOOKS ...)`.

## Dependency provider

[Capability fixes and checks](../docs/CapabilityChecks.md) documents the tool,
coverage, CUDA, dependency and Doxygen controls and their regression checks.

`Bootstrap.cmake` exposes `BOILERPLATE_DEPENDENCY_PROVIDER`:
`none`, `system`, `vcpkg`, `fetchcontent`, `cpm`. vcpkg toolchain selection happens
before `project()`. `boilerplate_require_dependency()` first accepts an existing/imported
package target; fetch providers require an explicit pinned repository/tag. Domain policies
therefore do not know which package manager supplied Qt/Vulkan/Google packages.

# Native host setup

## Project initializer

`cmake -DNAME=MyProject -DOUTPUT=../MyProject -P scripts/Init.cmake` creates a full
named copy of the boilerplate using CMake alone. Quote the entire `-DOUTPUT=...`
argument when a path contains spaces. The output directory must be absent or empty;
existing projects, including directories containing only hidden files, are rejected.

`template-files.txt` is generated from `git ls-files` through the include/exclude
rules in `TemplatePolicy.cmake`. Unclassified tracked files cause an error until
the policy explicitly includes or excludes them. Untracked files never enter the
payload. Add new source files to Git's index, then update and check the manifest:

```sh
cmake -DACTION=update -P scripts/TemplateManifest.cmake
cmake -P scripts/TemplateManifest.cmake
```

CI checks for missing/extra entries, ordering and duplicates. Manifest maintenance
requires Git; project generation still works from an unpacked archive with CMake
alone. Unlisted files are never copied, and all manifest entries are validated
before the output is created. `template-identity.json` records the current
project identity so a generated project can also serve as a template. Identity
substitutions are restricted to known project declarations and container settings;
the initializer does not replace arbitrary substrings throughout C++/CMake code.

Generation does not initialize Git, fetch dependencies or install host tools. The
generated project keeps the bootstrap scripts and normal CMake/vcpkg workflows.

The integration check generates a project with a different name, verifies identity
and overwrite protection, then configures, builds, runs CTest and installs it:

```sh
cmake -DCHECK_BINARY=/tmp/fresh-template-check -P scripts/test-init.cmake
```

Use a fresh test directory. Ninja and a native C++ compiler are required for this
check; `.github/workflows/template.yml` runs it on Linux, Windows and macOS.

## Host bootstrap

The installers are Bash 3.2+ on Linux/macOS and Windows PowerShell 5.1+ / PowerShell
7 on Windows. They do not use Python, pip or a virtual environment. CMake and Ninja
are installed through the native package manager.

Linux / macOS:

```sh
./setup-host.sh --dry-run --profile dev
./setup-host.sh --install --profile dev
source out/host-tools/env.sh
./setup-host.sh --check
cmake --preset app-debug
cmake --build --preset app-debug
```

Windows:

```powershell
.\setup-host.ps1 -DryRun -Profile dev
.\setup-host.ps1 -Install -Profile dev
. .\out\host-tools\env.ps1
.\setup-host.ps1 -Check -Profile dev
cmake --preset vcpkg-windows-shared
cmake --build --preset vcpkg-windows-shared
```

`--dry-run` prints commands without installing packages or writing files.
`--check` reports missing native tools and returns nonzero if setup is incomplete.
`--install` may request sudo/UAC. No shell startup files are edited.

The root scripts and `scripts/setup-host.sh` / `scripts/setup-host.ps1` are equivalent
entry points. PowerShell accepts `-Install`, `-Check`, `-DryRun`, `-Profile`,
`-ToolsDir`, `-VcpkgRoot` and the older double-dash spellings.
The legacy `devenv_and_run.sh` and `docker_devenv.sh` now forward to this bootstrap;
they require an explicit mode and no longer configure editors, shells or repositories.

| Profile | Capabilities |
| --- | --- |
| `minimal` | Git, CMake >= 3.26, Ninja, native C++ compiler, vcpkg and Unix port-build prerequisites |
| `dev` (default) | Minimal plus editor, analysis, cache, PGO/coverage, docs, shader, packaging and fuzzing tools |
| `ci` | Dev without clangd, clang-format, Clazy, docs and fuzzing tools |

Profiles select rows from the same table on both platforms. Unsupported packages
are marked `N/A`; `compiler` means the native C++ toolchain (Visual Studio on Windows,
Xcode command-line tools on macOS). Every audit reports `ALREADY`, `INSTALLED`, and
`MISSING`, followed by counts. CMake versions below 3.26 count as missing. Install
requests only missing/outdated tools, reuses vcpkg, and audits again afterwards.
A fully provisioned repeat run makes no package-install or vcpkg-bootstrap calls.
Activation files are regenerated; source them explicitly in the current shell.

OS/distribution and selected package manager are printed before the plan. Setup
does not add package repositories, change login shells, or edit persistent PATH.
It prints installation commands before running them. Install mode explicitly
authorizes package-manager transactions; check and dry-run do not mutate the host.

## Prerequisites and package managers

- Debian/Ubuntu: apt, with native compiler/build prerequisites installed by setup.
- Fedora: dnf.
- Arch: pacman. Update your system normally first; setup does not refresh Arch
  databases independently or perform a full system upgrade.
- macOS: existing [Homebrew](https://brew.sh) and Xcode Command Line Tools
  (`xcode-select --install`). The system Bash can run setup. The activation file
  exposes Homebrew LLVM tools on PATH.
- Windows: existing [winget / App Installer](https://learn.microsoft.com/en-us/windows/package-manager/winget/).
  Setup installs the Visual Studio 2022 C++ Build Tools workload and recommended
  SDK components, or adds the workload to an existing Visual Studio installation.
  Finish any requested reboot. Activation enters the x64 VS developer shell.

If PowerShell execution policy blocks the script, launch it with
`powershell -ExecutionPolicy Bypass -File .\setup-host.ps1 --install`; activate
`env.ps1` in a shell with an appropriate execution policy.

## Tools

The shared package matrix is [host-tools.txt](host-tools.txt). It covers Git,
CMake (CTest/CPack), Ninja, Clang, clangd, clang-tidy, clang-format, LLD, ccache,
sccache, cppcheck, Clazy, LLVM coverage/PGO tools, lcov/genhtml, Doxygen, Graphviz,
shader compilers, platform packaging tools and Unix fuzzing backends. Windows
shader tools use the Vulkan SDK package; packaging uses NSIS. Linux adds patchelf
and RPM tools. Unsupported native tools are marked `N/A`.

CMake must be at least 3.26. An older distribution package is reported as incomplete;
upgrade through your package manager or install an official native CMake release.
There is no pip fallback. Existing executable paths are reused, so setup is not a
global upgrade command. Package versions are selected by the configured repositories.

Bootstrap does not require Python or explicitly invoke/install it. Transitive
dependencies are handled by the system package manager; a native tool package may
bring Python as a dependency. apt recommendations and DNF weak dependencies are
disabled, but required dependencies are not filtered.

Package errors do not prevent attempts to install the remaining tools. The final
exit status is nonzero if a package failed or an expected tool is missing.
`--dry-run` prints the intended commands; it does not certify that every package
can be installed.

## Python is a separate, optional workflow

The process/benchmark harness is implemented in CMake. Host setup, normal builds,
CTest, PGO, install/package and generated checks do not require Python. Install
Python 3 separately only for optional statistics/comparison tooling. Bootstrap does
not discover or check Python.

`cmake-format`, `gcovr`, the `iwyu_tool` runner and Emscripten also need Python;
they are outside host setup and are listed as separate tools. The former
`--with-emscripten` flag has been removed. Provision those workflows separately
if you choose to install Python.

## SDKs and libraries

CUDA and standalone DXC are not installed automatically. Use their
vendor installers if those capabilities are needed. Drivers remain OS-managed.
Qt, Vulkan/OpenGL libraries, GoogleTest, RapidCheck and Google Benchmark are project
dependencies managed by vcpkg manifest features/presets. Installing a particular
port may have its own host-tool dependencies; that is separate from host setup.

## Locations and repeat runs

- vcpkg defaults to `$VCPKG_ROOT` or `~/vcpkg`. Override with
  `--vcpkg-root /path/to/vcpkg`. Existing checkouts are reused without pulling or
  resetting. A new checkout uses the upstream default branch.
- The repository's `vcpkg/` contains overlays and is rejected as a checkout path.
- Activation files live in `out/host-tools`; override with `--tools-dir PATH`.
- The previous Python setup's venv, if present, is no longer used or placed on
  PATH. No existing user environments or Python installations are removed.
- Unix `--manager apt|dnf|pacman|brew` can inspect another platform's dry-run plan.
  Installation rejects a manager that does not match the host.

Offline tests also use only native shells:

```sh
bash scripts/test-setup-host.sh
```

```powershell
.\scripts\test-setup-host.ps1
```

The shell tests run with a minimal PATH containing no Python and mock package
managers. Neither test suite installs real packages. CI runs the native tests on
Linux, macOS and Windows.



# Project vcpkg overlays

This directory holds version-controlled project configuration. Install the vcpkg
package manager separately (for example `~/vcpkg` or `external/vcpkg`) and use
`VCPKG_ROOT` or the boilerplate's automatic discovery.

- `ports/`: project-owned overlay ports. `library1` and `library2` build from this
  checkout using relative paths and share the existing library install rules.
- `triplets/`: custom shared-library settings for Linux, Windows and macOS,
  without overriding built-in triplets.
- `../vcpkg-configuration.json`: registers both overlays for manifest installs.
- `../vcpkg.json`: dependencies/features and the pinned builtin registry baseline.
- `../CMakePresets.json`: chooses the provider, build settings and target triplet.

From the repository root:

```sh
cmake --preset vcpkg-release
cmake --preset vcpkg-linux-shared
cmake --build --preset vcpkg-linux-shared
```

The root project builds the example libraries via `add_subdirectory`, so its
manifest deliberately does not depend on its own ports. To install those ports
independently:

```sh
vcpkg install library1 library2 --classic --overlay-ports=vcpkg/ports
```

An external manifest consumer must register this checkout's `vcpkg/ports` in its
own configuration and add the desired libraries to its dependencies. Local ports
reference mutable checkout sources: after edits, remove/reinstall the packages
with `--binarysource=clear` to avoid stale cached binaries.

For portable release ports, use `boilerplate_vcpkg_port()` with URL/SHA512 as
explained in [the library documentation](../lib/README.md#publishing-libraries-through-vcpkg).
Generated ports remain in the build directory for review before copying them
into `ports/`; ordinary configuration does not rewrite tracked port files.

See the [vcpkg configuration reference](https://learn.microsoft.com/en-us/vcpkg/reference/vcpkg-configuration-json).

## Shared-library triplets

| Platform | Triplet | Configure/build preset |
| --- | --- | --- |
| Linux x64 | `x64-linux-boilerplate-shared` | `vcpkg-linux-shared` |
| Windows x64 (MSVC) | `x64-windows-boilerplate-shared` | `vcpkg-windows-shared` |
| macOS Intel | `x64-osx-boilerplate-shared` | `vcpkg-macos-x64-shared` |
| macOS Apple Silicon | `arm64-osx-boilerplate-shared` | `vcpkg-macos-arm64-shared` |

Run `cmake --preset <preset>` followed by `cmake --build --preset <preset>`
on the corresponding platform. Windows requires an x64 Visual Studio developer
shell (or an IDE-configured MSVC environment). macOS requires Xcode command-line
tools; each macOS preset selects a single matching application/dependency
architecture, overriding the inherited universal-binary setting.

All these triplets request shared dependencies and build both Debug and Release
packages. Windows uses the dynamic MSVC runtime. See the official
[triplet variables](https://learn.microsoft.com/en-us/vcpkg/users/triplets).
# Repository structure

```text
.
├── CMakeLists.txt                 # full product/workspace composition root
├── cmake/                         # execution/application layer; depends on lib/cmake
│   ├── Bootstrap.cmake            # facade over the standalone core bootstrap
│   ├── Boilerplate.cmake          # full facade: core + semantic execution layer
│   ├── SemanticTargets.cmake      # shared semantic-artifact mechanics
│   ├── Runtime.cmake              # private runtime images
│   ├── Application.cmake          # hosted application images + happy-path sugar
│   ├── Hosting.cmake              # HOST artifact + typed hosting edges
│   ├── Plugins.cmake              # runtime-loaded extensions
│   ├── Deployment.cmake           # application/host private deployment closure
│   ├── Delivery.md
│   └── host/                      # native generic app-host payload + bootstrap ABI
├── lib/
│   ├── CMakeLists.txt             # standalone reusable-library entry point
│   ├── CMakePresets.json
│   ├── README.md                  # library/core API reference
│   ├── cmake/                     # independently reusable core; no host/app includes
│   │   ├── Bootstrap.cmake
│   │   ├── Boilerplate.cmake
│   │   ├── build/                # profiles, target policies, artifact roles, matrix
│   │   ├── testing/              # CTest, fuzzing, coverage, workload declarations
│   │   ├── benchmark/            # process harness, scenarios, comparison, PGO runner
│   │   ├── packaging/            # library exports, runtime delivery, CPack, vcpkg ports
│   │   ├── dependencies/         # providers and vcpkg discovery
│   │   ├── platforms/            # runtime, CUDA, Qt, graphics/shader policies
│   │   ├── project/              # lifecycle, developer tools, generated metadata
│   │   └── docs/                 # capability, CUDA and delivery guides
│   ├── library1/
│   ├── library2/
│   ├── bench/
│   └── tests/                     # only library/core regressions
├── src/                           # replaceable sample standalone executable
├── tests/
│   └── cmake/                     # full execution/application regression fixtures
├── examples/                      # allocator, Qt and generic plugin-host examples
└── tools/
```

The dependency direction is one-way: the root `cmake/` execution layer consumes
`lib/cmake/`, never the reverse. `lib/` can therefore be copied or configured as a
standalone library workspace. The full framework keeps the same core policies and
project capabilities, then adds hosted applications, runtimes, plugins, process
hosts and deployment topology only when that facade is included.

The execution graph keeps composition separate from placement. `APPLICATION ->
PLUGIN` is an extension-set edge; `HOST -> APPLICATION` and `HOST -> PLUGIN` are
execution-placement edges. Plugins without an explicit host inherit the application's
hosts (co-hosted/in-process by topology). Explicit plugin hosts override that default
placement and are pulled into the application's deployment closure automatically.


<img width="1777" height="2820" alt="cmake_boilerplate_capabilities_graph" src="https://github.com/user-attachments/assets/016d781b-0562-4f62-b26e-aed13e70cf81" />

