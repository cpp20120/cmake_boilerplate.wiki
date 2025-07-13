

# CMake Boilerplate – Documentation

## Overview of the Project and Purpose

**CMake Boilerplate** (cpp20120/cmake\_boilerplate) is a fully-featured project template for C++ projects, designed to jump-start development with “batteries included.” Its purpose is to provide a structured foundation that handles common project setup tasks so developers can focus on writing code. This boilerplate integrates a wide range of modern C++ development tools and best practices out of the box:

* **Build System:** Uses CMake (requires CMake 3.26 or newer) with Ninja by default, and comes pre-configured with multiple build types via CMake Presets. This ensures consistent builds on all platforms and easy switching between configurations.
* **Package Management:** Integrates **vcpkg** for dependency management (manifest mode) on Windows, Linux, and macOS. External libraries can be declared in a `vcpkg.json` manifest and will be automatically acquired.
* **Testing:** Includes **Google Test (GTest)** for unit tests and **CTest** for test orchestration. A testing framework is set up so you can write tests from day one, and tests can be run via CTest or in CI.
* **Documentation:** Ready-to-use **Doxygen** configuration (with Graphviz for diagrams) to generate API documentation. Generating docs is as simple as running a CMake target.
* **Code Quality:** Configured with **clang-format** and **clang-tidy** for code style enforcement and static analysis. It also supports sanitizers (AddressSanitizer, ThreadSanitizer, UB Sanitizer) to catch issues at runtime.
* **CI/CD Integration:** Provides GitHub Actions workflow for continuous integration (and a template for GitLab CI). The CI is set up with caching (to speed up builds), runs tests, collects coverage (via gcov & lcov), and even builds distributable packages.
* **Deployment:** Configured to build installers on Windows (via NSIS) and packages on Linux (.DEB and .RPM) as part of the CPack configuration. This makes it easier to generate installable packages for your project.
* **Development Environment:** Includes helper scripts and Docker support for a consistent dev environment. For example, a Dockerfile and Docker Compose configuration are provided to containerize the build and development setup if needed. Editor/IDE integration is also considered (compile\_commands.json is generated for IDEs, and Visual Studio CMake settings are included).


## Folder and File Structure

The repository is organized in a logical way to separate concerns and support multiple components. Below is an overview of the folder and file structure (top-level directories and key files) as provided by the boilerplate:

```text
├── .github/workflows/        # CI configuration (GitHub Actions YAML):contentReference[oaicite:22]{index=22}
├── build/                    # Build output directory (generated files, binaries):contentReference[oaicite:23]{index=23}
├── cmake/                    # CMake modules and scripts for project configuration:contentReference[oaicite:24]{index=24}
├── docs/                     # Documentation config (Doxygen input files, etc.):contentReference[oaicite:25]{index=25}
│   ├── CMakeLists.txt        # CMake script to build docs (adds 'docs' target)
│   ├── generate_docs.py      # (If present) Script to assist Doxygen doc generation
│   └── Doxyfile.in           # Template Doxygen configuration file
├── include/                  # Project-wide header files (public headers):contentReference[oaicite:26]{index=26}
│   └── *.hpp                 # C++ header files
├── lib/                      # Directory for project libraries (if any):contentReference[oaicite:27]{index=27}
│   └── lib1_name/            # Example first library module (placeholder):contentReference[oaicite:28]{index=28}
│       ├── cmake/            # Library-specific CMake scripts or modules
│       ├── include/          # Headers for this library
│       ├── src/              # Source files for this library
│       │   ├── CMakeLists.txt# CMake build script for the library target
│       │   └── *.cpp         # C++ source files
│       ├── test/             # Tests for this library
│       │   └── CMakeLists.txt# CMake script to build/run library tests
│       └── lib_test_*.cpp    # Unit test source file(s) for the library:contentReference[oaicite:29]{index=29}
│   └── lib2_name/            # Example second library module (placeholder):contentReference[oaicite:30]{index=30}
│       ├── ...               # (Same sub-structure as lib1_name)
├── shaders/                  # Shader files (for graphics projects):contentReference[oaicite:31]{index=31}
│   └── *.frag, *.vert        # Example fragment/vertex shader files
├── src/                      # Source code for the main application/executable:contentReference[oaicite:32]{index=32}
│   ├── CMakeLists.txt        # CMake script to build the main application
│   └── *.cpp                 # C++ source files for the application
├── tests/                    # Top-level tests directory (for integration or fuzz tests):contentReference[oaicite:33]{index=33}
│   ├── CMakeLists.txt        # CMake script for building/running tests
│   ├── test_*.cpp            # General test source files
│   └── fuzz_test/            # (Optional) Fuzz testing subdirectory
│       └── CMakeLists.txt    # CMake script for fuzz tests (if ENABLE_FUZZING is on)
├── .clang-format             # ClangFormat configuration file (code style):contentReference[oaicite:34]{index=34}
├── .clang-tidy               # Clang-Tidy configuration file (static analysis):contentReference[oaicite:35]{index=35}
├── .gitignore                # Git ignore rules for the repository:contentReference[oaicite:36]{index=36}
├── build_all.sh              # Build script (Unix/macOS) – builds all configs/tests:contentReference[oaicite:37]{index=37}
├── build_all.ps1             # Build script (Windows PowerShell) – builds all configs/tests:contentReference[oaicite:38]{index=38}
├── CMakeLists.txt            # **Main CMake build script** for the entire project:contentReference[oaicite:39]{index=39}
├── CMakePresets.json         # CMake Presets definitions for various build configurations:contentReference[oaicite:40]{index=40}
├── CMakeSettings.json        # Settings for Visual Studio CMake projects (preset integration)
├── compile_commands.json -> build/compile_commands.json  # Symlink for IDEs (points to build directory):contentReference[oaicite:41]{index=41}
├── vcpkg.json                # Vcpkg manifest file listing project dependencies:contentReference[oaicite:42]{index=42}
├── Dockerfile                # Docker image recipe for the project environment:contentReference[oaicite:43]{index=43}
├── docker-compose.yaml       # Docker Compose configuration (defines dev and app containers)
├── LICENSE                   # License file (MIT License in this case)
└── README.md                 # Project README (basic usage information)
```

**Explanation of Notable Components:**

* **.github/workflows/**: Contains CI configurations. By default, it includes a GitHub Actions workflow (`build_cmake.yml`) that automates building and testing the project on pushes/PRs. (The template is also adaptable to GitLab CI with minimal changes, although a GitLab file may not be present by default.)

* **build/**: This directory is where all build artifacts are generated. It’s not tracked by git (see `.gitignore`). CMakePresets are configured to create subfolders under `build/` (e.g., `build/debug`, `build/release`) for different build configurations, keeping the source tree clean. The file `compile_commands.json` in the root is a symlink to `build/compile_commands.json` for editor tooling (so editors like VSCode or CLion can find it easily).

* **cmake/**: Contains additional CMake modules and scripts that modularize the build setup. For example, platform-specific settings, compiler flags, linker options, code analysis configuration, and CPack packaging settings are typically defined here (split into files such as `PlatformSettings.cmake`, `CompilerSettings.cmake`, `LinkerSettings.cmake`, `CodeFormatAndAnalysis.cmake`, `CPackConfig.cmake`, etc.). The main `CMakeLists.txt` includes these modules to apply project-wide settings.

* **docs/**: Houses documentation build files. The provided `Doxyfile.in` and `generate_docs.py` (if present) are used to configure Doxygen. The `docs/CMakeLists.txt` sets up a **`docs` build target** that invokes Doxygen to generate HTML documentation from source comments. By default, documentation generation is enabled (controlled by a CMake option `BUILD_DOCS`, which can be toggled off if not needed).

* **include/**: Meant for project-wide header files. You can put any global include files here that are used across the application or libraries (e.g. an overarching `project.hpp`). It’s common to add this path to include directories so that `#include` directives can find these headers easily. **Note:** Libraries can also have their own include folders under `lib/`, so `include/` is mainly for headers of the main application or shared interfaces.

* **lib/**: Intended for one or more C++ library modules that your project might build. This is especially useful if your project is composed of multiple components or libraries. The boilerplate shows placeholder subdirectories `lib1_name` and `lib2_name` as examples. Each library subfolder is expected to contain:

  * its own **CMakeLists.txt** (to define the library target and its properties),
  * a **src/** directory with library source `.cpp` files,
  * an **include/** directory for that library’s public headers,
  * a **cmake/** directory for any library-specific CMake scripts (optional),
  * a **test/** directory for unit tests specific to that library (with a CMakeLists to build those tests, usually producing a test executable).
    The main build will add the `lib/` directory via `add_subdirectory`, so each library’s CMakeLists is included in the build. You should replace `lib1_name`/`lib2_name` with actual library names relevant to your project (or remove them if not needed). By default, the template does not include actual library code – these are scaffolding for you to fill in.

* **shaders/**: A place to store graphics shader files (e.g. OpenGL/Vulkan HLSL/GLSL shaders). If your project isn’t a graphics application, this folder can be ignored or removed. If it is, you can keep your `.vert`, `.frag`, etc., files here. The build system may include a script to process or package these shaders (e.g., copy to build output). A stub “shader build script” feature is mentioned, meaning the boilerplate anticipates needing to handle shader compilation or copying, but you’ll need to implement specifics as required.

* **src/**: The source code for your main program or executable. By default, this is where you put `main.cpp` or equivalent, along with any other source files that aren’t part of a separate library. The `src/CMakeLists.txt` will typically add an executable target (named after your project) and link it with any libraries from `lib/` as needed. If your project is a library (and not an app), you might not use `src/` for an executable, or you might repurpose `src/` to build a sample or test executable instead.

* **tests/** (top-level): Contains test code that isn’t associated with a specific library. This can include integration tests or end-to-end tests, and also houses fuzz tests if enabled. The `tests/CMakeLists.txt` will compile test files (e.g., any `test_*.cpp` in that directory) into test executables and register them with CTest. The boilerplate is set up so that if `BUILD_ALL_TESTS` is ON (it is by default), all tests in `tests/` and in any `lib/*/test` directories are built and enabled. There is also support for fuzz testing: if you set `-DENABLE_FUZZING=ON`, the build adds the `tests/fuzz_test` directory which is meant for fuzz test targets (using libFuzzer or AFL++ as configured). By default, fuzz tests are off.

* **Configuration Files (.clang-format, .clang-tidy, etc.)**: The root has configuration for clang-format (code style) and clang-tidy (lint checks). These ensure a consistent coding style and can be automatically applied or checked. The project’s CMake scripts (`CodeFormatAndAnalysis.cmake`) likely tie these into the build (for example, it might enable clang-tidy analysis on each compile, and you can run `clang-format` on your source as needed). You can customize these config files to suit your style guidelines.

* **Build Scripts (build\_all.sh / .ps1)**: Provided for convenience, these scripts automate the full build process on Unix (shell script) or Windows (PowerShell). Typically, the script will configure and build multiple configurations (e.g., both Debug and Release) and might run tests as well. Using the scripts is optional but handy for continuous integration or quick local checks – you can open them to see the exact steps performed. They essentially wrap the CMake Preset commands (see below) to save typing.

* **CMakePresets.json**: Defines named presets for CMake configure and build steps. This is a key part of how the boilerplate simplifies building. Presets are pre-defined settings for different scenarios (like “debug,” “release,” “vcpkg-release,” etc.) so you don’t have to remember a long list of options. For example, there are presets for a plain Debug build, a Release build, as well as variants that use vcpkg dependencies, and ones that enable sanitizers. We will detail these presets in the “Build Configurations” section. Using presets means you can configure and build the project with a single short command (as opposed to manually specifying the generator, build type, toolchain file, etc.).

* **CMakeSettings.json**: This file is used by Visual Studio (on Windows) to integrate with CMakePresets. It allows Visual Studio’s CMake user interface to list and select the same presets defined in CMakePresets.json. In short, if you open this project in Visual Studio, you can easily choose “debug” or “release” preset from the configuration list, and Visual Studio will apply the corresponding settings.

* **vcpkg.json**: The vcpkg manifest file that declares your project’s dependencies (third-party libraries) in vcpkg’s format. If you need a library (e.g., Boost, fmt, SDL2, etc.), you simply add it to the `"dependencies"` list in this JSON. When CMake configures the project (with vcpkg enabled), vcpkg will ensure those dependencies are installed locally (either automatically or with a quick `vcpkg install` step). This file can also pin specific versions of libraries if needed. The presence of `vcpkg.json` signals that the project is using vcpkg’s manifest mode for package management.

* **Dockerfile and docker-compose.yaml**: These allow you to build and run the project in a Docker container. The Dockerfile defines a multi-stage build: one stage installs all needed compilers and tools (like a “builder” image), and another stage could be for running the final app. The provided `docker-compose.yaml` defines two services: an **“app”** service that builds the release version and can run the application (exposing port 8000 in this template), and a **“dev”** service that launches an interactive development environment (with the project folder mounted, in Debug mode with necessary tools). This is useful if you want to develop in a controlled environment or ensure consistency across different developer machines. If you have Docker installed, you can build and run the dev container with `docker-compose up dev` to drop into a shell that has all dependencies (compilers, vcpkg, etc.) set up.

In essence, the structure is meant to be flexible: you can build a single executable, or multiple libraries and an executable, and even include graphics resources. It separates code (in `src/` and `lib/`) from build output (`build/`), from configs/scripts (`cmake/`, `.github/`, etc.), and from external package management (`vcpkg.json`). Following this structure helps keep your project organized as it grows.

## Step-by-Step Setup Instructions (Users & Developers)

This section will guide you through setting up the project for the first time, both for developers who want to use this boilerplate to start a new project and for users who might be building the project from source.

**1. Using the Template vs. Cloning** – If you are starting a new project, you can use this repository as a GitHub template: on GitHub, click “Use this template” to create a new repository with the same structure. Alternatively, you can clone the repository directly:

```bash
git clone https://github.com/cpp20120/cmake_boilerplate.git MyNewProject
cd MyNewProject
```

*If you cloned it, remember to rename the project (e.g., adjust the `project()` name in CMakeLists.txt) and replace placeholders (`lib1_name`, etc.) with your own names.*

**2. Install Prerequisites** – Ensure you have the necessary tools installed on your system:

* **CMake 3.26 or higher** – the build system requires a fairly recent CMake version for Presets support and other modern features. You can download the latest from [[cmake.org](https://cmake.org/)](https://cmake.org) if your OS’s package manager is outdated.
* **C++ Compiler** – A C++17/20 capable compiler. The template defaults to C++23 standard in CMake, but you can adjust that. On Linux, install GCC or Clang (and make sure to install the corresponding C++ standard library package). On macOS, install Xcode Command Line Tools or Xcode (for Clang). On Windows, install Visual Studio 2019/2022 or the Build Tools (for MSVC), *or* install a port of GCC/Clang if you plan to use those.
* **Build Tools** – The template uses **Ninja** as the default CMake generator (for fast, multi-core builds). It’s recommended to install Ninja (e.g., `sudo apt install ninja-build` on Ubuntu, `brew install ninja` on macOS, or via Chocolatey on Windows). If you don’t have Ninja, CMake will fall back to another generator (e.g., Makefiles or MSVC), but Ninja is strongly suggested.
* **vcpkg (optional)** – If you plan to use the integrated vcpkg dependency management, you should install [vcpkg](https://github.com/microsoft/vcpkg) on your system. Clone [vcpkg](https://github.com/microsoft/vcpkg) and run its bootstrap script to have the `vcpkg` binary. Set the environment variable `VCPKG_ROOT` to point to the vcpkg directory so that CMake can find it. *(If you don't do this, CMake will still configure, but it won’t auto-install dependencies. You can also specify the toolchain file manually if needed.)*
* **Other Tools (optional)** – Depending on what you plan to use:

  * If you will use **clang-format/clang-tidy**, you should have them installed (often via your package manager or as part of LLVM). The project will detect and use them for formatting or analysis.
  * For documentation generation, install **Doxygen** and **Graphviz** (to get the `dot` tool for diagrams).
  * For running tests, ensure that **lcov** and **gcov** are available if you want coverage reports (on Linux these come with gcc and the `lcov` package).
  * If packaging on Windows, install **NSIS** (Nullsoft Installer) to enable CPack to create an installer. On Debian-based Linux, ensure **dpkg** is available (for .deb), and on RPM-based, install **rpm-build** (for .rpm). These are only needed if you intend to run packaging targets.

*Tip:* On Ubuntu/Debian, the repository provides a script or at least a list of packages needed (for example, it mentions a “script for install all needed packages for Debian, Fedora, Arch & macOS”). Check the repository (or Dockerfile) for a list of packages to install. Common ones include build-essential, ninja-build, cmake, git, doxygen, graphviz, clang-format, clang-tidy, lcov, etc. On macOS, Homebrew can be used to install these tools.

**3. CMake Configuration** – The project uses CMake Presets, which greatly simplify the configuration process. You do **not** need to create your own build directory and call `cmake` with a bunch of flags – presets handle that. There are two main ways to configure and build:

* **Using the provided build script:** For a quick start, simply run the build script appropriate for your OS:

  * On Linux/macOS: `./build_all.sh`
  * On Windows (PowerShell): `.\build_all.ps1`
    These scripts will configure and build the project in multiple configurations (both Debug and Release, using Ninja) and run tests. It’s an all-in-one convenience. You can open these scripts to see the exact commands, but essentially they do the preset commands described below.
* **Manual using CMake Preset commands:** If you prefer manual control or to build a specific configuration:

  1. **Configure** a build directory with CMake. You don’t even need to manually create the `build/` subdirectory as our commands will handle it. Use one of the predefined presets by name. For example, to configure a Debug build:

     ```bash
     cmake --preset debug
     ```

     This will create (or use) the directory `build/debug/`, invoke CMake with all the appropriate options (project name, compiler, build type, etc.) for a Debug build. Similarly, for a Release build:

     ```bash
     cmake --preset release
     ```

     (This uses `build/release/` as the build directory).
     There are also presets for vcpkg integration (in case you want to ensure dependencies are resolved via vcpkg):

     ```bash
     cmake --preset vcpkg-debug
     cmake --preset vcpkg-release
     ```

     These do the same as above but explicitly use the vcpkg toolchain and install any listed dependencies before configuring. In most cases, if `VCPKG_ROOT` is set, even the normal presets will pick up the vcpkg manifest, but these presets can force or customize that behavior.

     *Note:* The first time you configure with vcpkg presets, vcpkg will download and build any dependencies listed in `vcpkg.json`. This can take some time (especially for large libraries or if you have many dependencies). This happens only once and subsequent builds reuse the installed packages (vcpkg caches them, and CI also caches them to speed up builds).

  2. **Build** the project using CMake’s build presets. After a successful configure step, you can compile the code by invoking:

     ```bash
     cmake --build --preset build-debug
     ```

     This will compile the Debug configuration using the generator specified (Ninja, by default). Likewise, use `--preset build-release` for Release, or `build-vcpkg-debug`, `build-vcpkg-release` accordingly. The build presets know which directory and configuration to target, so this command is equivalent to doing `cmake --build build/debug --config Debug` manually.

     CMake presets also define dependencies among presets, so for example, running the build preset might automatically ensure the corresponding configure preset was invoked. But it’s good practice to run the `cmake --preset <name>` at least once to configure before building.

  3. **Run the compiled program (if applicable):** If your project produces an executable (e.g., `MyNewProject`), you can find it in `build/<config>/bin/`. For example, after a debug build, the binary will be in `build/debug/bin/`. You can run it from the build directory:

     ```bash
     ./build/debug/bin/MyNewProject
     ```

     (Replace `MyNewProject` with the actual output name; by default it might be named `TEST_PROJECT` as a placeholder from the template, so be sure to change the project name in CMakeLists). For Release, it will be in `build/release/bin/`.

**4. Running Tests** – The boilerplate sets up unit tests using Google Test. Tests are usually placed in `tests/` or in each library’s `test/` subfolder and are automatically discovered by CMake. After building, you have a few ways to run tests:

* **Directly via CTest Presets:** The project defines CTest presets for convenience. You can run *all tests* with:

  ```bash
  ctest --preset test-all
  ```

  This will run the test executables (in release mode by default) and show results.
  If you built a sanitizer-enabled version (see Build Configurations below), you might use a different preset. For example, after building with address sanitizer, you can run:

  ```bash
  ctest --preset test-sanitize-address
  ```

  which is configured to run tests on the AddressSanitizer-instrumented build. There may be presets for thread and undefined behavior sanitizers as well (e.g., `test-sanitize-thread`).
  You can also run a specific subset of tests. If tests are labeled or grouped by target, a preset like `test-library1` might run only the tests for “library1”.
* **Via CTest manually:** Navigate to the build directory and run `ctest` with options. For example, `ctest -C Debug` (if using a multi-config generator like Visual Studio) or just `ctest` in a single-config directory. The presets mostly just ensure the correct build config is used and perhaps filter by labels.
* **Running test executables directly:** You can also execute the test binary itself (e.g., `build/debug/bin/lib1_name_tests`). Google Test will run all tests and report results. However, using CTest (as configured above) is better because it can aggregate all tests and integrate with CI.

The boilerplate’s CI is set up to run tests automatically after build, so keeping tests passing is important. Google Test provides output that CTest can capture. If a test fails, CTest will return a non-zero exit code, which the CI will catch as a failure.

**5. Generating Documentation** – If you enabled documentation (on by default via `BUILD_DOCS=ON`), a `docs` target is available in the Makefile/VS solution. You can build it with:

```bash
cmake --build <build_dir> --target docs
```

or simply:

```bash
cmake --build . --target docs
```

if you are already in a configured build directory. This will run Doxygen using the `Doxyfile.in` configuration and produce documentation (usually in HTML format under `build/<config>/docs` or similar path configured in the CMake/Docs setup). Open the `index.html` in the docs output to view the generated docs. Ensure Doxygen and Graphviz are installed; otherwise, the docs target might fail or produce partial results.

**6. Installing or Packaging (Optional)** – The project is configured to support generating installers or packages using CPack. This is a more advanced topic, but in brief:

* To install the compiled artifacts to your system (or a staging directory), you can run `cmake --build --target install`. By default, this will place files into a `install` prefix (which you can set via `CMAKE_INSTALL_PREFIX`). The template’s CMakeLists marks the main executable and libraries for installation to `bin/` and `lib/` respectively, and headers to `include/`, for example.
* To create a packaged installer, you can run `cpack -C Release` in the build directory (after building Release). With the provided CPack config, on Windows this will produce an NSIS installer `.exe`, on Linux a .deb or .rpm (or both), depending on what generators are enabled in `CPackConfig.cmake`. Make sure you have the appropriate tools (NSIS, dpkg, rpm, etc.) installed for the type of package you want. The CI pipeline is configured to produce these as artifacts for convenience.

By following these steps, you should be able to set up and use the project on your local machine. Next, we’ll discuss the various build configurations available and how to use them effectively.

## All Supported Build Configurations

The CMake boilerplate provides **multiple build configurations** through its preset system. These correspond to common build types and special instrumentation modes. The idea is to easily switch between Debug/Release and other variants without manually typing different flags. Here are the key configurations supported out-of-the-box:

* **Debug:** A standard Debug build with full debugging information, no optimizations, and lots of runtime and compile-time checks enabled. Use this for development and troubleshooting. In this boilerplate, the Debug configuration also enables a broad set of compiler warnings and runtime checks (e.g., on GCC/Clang it might add `-Wall -Wextra -Wpedantic` and on MSVC various warnings, as well as enabling the sanitizers if the option is on). The preset name is **`debug`** (for configure) and **`build-debug`** (for building). Example usage:

  ```bash
  cmake --preset debug
  cmake --build --preset build-debug
  ```

  This will generate a `build/debug` directory and compile the project with Debug settings.

* **Release:** A standard Release build with optimizations enabled and debug info omitted (or limited). Use this for performance testing or when you want the optimized output. The preset name is **`release`** (and **`build-release`** for building). Example:

  ```bash
  cmake --preset release
  cmake --build --preset build-release
  ```

  This generates a `build/release` directory and builds with optimization flags (e.g., `-O3` on GCC/Clang, or equivalent on MSVC). Note: By default, this corresponds to CMake’s `RelWithDebInfo` or `Release` configuration? In single-config generators like Ninja, it sets `CMAKE_BUILD_TYPE=Release`. If you need a `RelWithDebInfo` (Release with Debug Info) specifically, you can either adjust the preset or add a new one. The template primarily uses plain “Release” (optimized) and “Debug”. However, it’s easy to extend to other standard types like RelWithDebInfo or MinSizeRel as needed.

* **Vcpkg Debug/Release:** These are variants of the above two that explicitly use the vcpkg dependency toolchain. The presets **`vcpkg-debug`** and **`vcpkg-release`** run CMake with the vcpkg toolchain file and are intended to ensure all dependencies from `vcpkg.json` are installed for that configuration. In practice, if you have `VCPKG_ROOT` set, the normal presets might already do this automatically. But the separate presets could, for example, use a custom triplet or settings. Use them similarly:

  ```bash
  cmake --preset vcpkg-debug
  cmake --build --preset build-vcpkg-debug
  ```

  These will create `build/vcpkg-debug` directory, etc. If you prefer to manage dependencies through vcpkg manifest mode (which is the default assumption), you can use either the normal or vcpkg-\* presets – they should result in the same libraries being available. The key is that with vcpkg integration, any required packages (like GTest for the tests) will be provided by vcpkg on Windows/Linux.

* **Sanitizer-enabled Builds:** The boilerplate includes **AddressSanitizer**, **ThreadSanitizer**, and **Undefined Behavior Sanitizer** configurations (primarily for Clang/GCC). These are debug builds with sanitizers enabled to catch memory errors, data races, etc. The presets are:

  * **`debug-sanitize-address`** (with matching build preset **`build-debug-sanitize-address`**): Debug build + AddressSanitizer.
  * **`debug-sanitize-thread`** (with **`build-debug-sanitize-thread`**): Debug build + ThreadSanitizer.
  * **`debug-sanitize-undefined`** (with **`build-debug-sanitize-undefined`**): Debug build + UBSan (Undefined Behavior).

  To use these, you must have a compiler that supports the sanitizer (GCC or Clang). For example:

  ```bash
  cmake --preset debug-sanitize-address
  cmake --build --preset build-debug-sanitize-address
  ```

  would build an AddressSanitizer-instrumented executable. These builds help you detect issues like use-after-free, memory leaks (ASan), data races (TSan), or undefined C++ behavior (UBSan) at runtime. They are generally slower and use more memory, so they’re for debugging, not for production. On MSVC, these sanitizers are not fully available (MSVC has limited AddressSanitizer support in recent versions). The preset logic might automatically turn off sanitizers for MSVC or you might simply not use these presets on Windows. The option `ENABLE_SANITIZERS` in CMake can globally toggle sanitizer use, but using the presets is easier. Ensure that you only enable one sanitizer at a time (the presets are set up separately for that reason). The README notes that some sanitizer or debug checks may conflict with each other if all on at once, so pick what you need in a given run.

* **Other Configurations:** The template sets up some additional build options:

  * **Static Analysis configuration:** While not a separate “preset”, the CMake scripts include static analysis tools (clang-tidy, Include-What-You-Use). They might be enabled by turning on certain CMake cache variables or simply by presence of the tools. For instance, the project might add `clang-tidy` automatically to the compile commands if it’s found. You can configure the `.clang-tidy` file to adjust which checks run. Similarly, Include-What-You-Use (IWYU) integration is mentioned; if IWYU is installed and you enable it (perhaps via a CMake option in `CodeFormatAndAnalysis.cmake`), you could generate include usage reports. These don’t have dedicated presets, but you should be aware they exist as part of the Debug build process or as custom CMake targets.
  * **Fuzzing configuration:** If you turn on `-DENABLE_FUZZING=ON` when configuring CMake, the build will include targets for fuzz tests (using libFuzzer or AFL++ as configured). This isn’t a preset but a manual option. With fuzzing enabled, you’d build (likely with Clang) and then run the fuzz test executables separately (they may run indefinitely or until a condition, often you’d configure a run time via `FUZZ_RUNTIME` seconds). This is an advanced use case, but good to know the boilerplate can handle it.
  * **Cross-compilation configurations:** Not explicitly enumerated in presets, but you can add presets for cross-compiling (e.g., targeting ARM, or embedded systems) by providing a toolchain file. The structure and CPack setup would support cross builds as long as CMake is given a proper toolchain.

In summary, the boilerplate supports **Debug** and **Release** as primary configurations, with special-case presets for using vcpkg and for enabling sanitizers in debug mode. You can extend `CMakePresets.json` to add more build types if needed (for example, a `RelWithDebInfo` preset or a Coverage build that adds coverage compilation flags). The provided ones cover most needs:

* Use **Debug** for development (with optional sanitizers).
* Use **Release** for production builds.
* Use **vcpkg-debug/release** if you want explicit control over dependency resolution.
* Use **sanitizer builds** to troubleshoot memory/thread issues.
* Use **test presets** to easily run tests for those builds.

All presets are configured to work consistently on all platforms (they abstract away generator differences). This means whether you're on Windows, Linux, or macOS, you invoke the same preset name and CMake figures out the details, which is a big advantage of this approach.

## Cross-Platform Build Instructions

One of the key benefits of this boilerplate is that it is designed to be **cross-platform**, working on Linux, Windows, and macOS (and possibly others) with minimal adjustments. Below are notes and instructions specific to each platform:

### Linux

On Linux, you’ll typically be using GCC or Clang. Ensure you have installed development tools (compiler, CMake, etc.) as noted in the setup. The recommended generator is Ninja, so install `ninja-build`. Also, install any desired tools like doxygen, lcov, etc., via your package manager.

Building on Linux is straightforward via the command-line using the CMake presets:

```bash
cmake --preset debug    # or "release", etc.
cmake --build --preset build-debug
ctest --preset test-all
```

This will compile and run tests on your Linux machine. If you have all prerequisites installed, these should execute without errors. The boilerplate’s CMake scripts contain sections for Linux in `PlatformSettings.cmake` which tune compiler options (for example, using `-fsanitize=...` flags if sanitizers enabled, using gold or mold linker if available for faster linking, etc.). These are applied automatically when you choose the presets.

**Distribution Packages:** If you want to create a `.deb` or `.rpm` of your project (for Debian/Ubuntu or Fedora/RedHat based systems respectively), the boilerplate has CPack configured for those. You would do:

```bash
cmake --preset release
cmake --build --preset build-release
cpack -C Release
```

This should generate a package in the build directory if the tools are available. The CI is configured to do this on Linux CI runners, demonstrating cross-platform packaging.

**Common Linux issues:** If you run into compilation errors, ensure your compiler is new enough to support C++23 (or lower the C++ standard in CMakeLists if needed). If you see linker errors about `mold` or `lld`, it might be because the scripts prefer those linkers. You can either install **mold** (a high-speed linker) or **lld** (LLVM’s linker) to take advantage of faster linking, or modify `LinkerSettings.cmake` to not require them. By default, it likely tries to use them if found, otherwise falls back to the default `ld`, so it shouldn’t error, just warn.

### Windows

On Windows, you have a few options to build the project:

* **Visual Studio IDE:** Since this project includes CMakePresets and a CMakeSettings.json, you can open the folder in Visual Studio 2019 or 2022 (File > Open > Folder). Visual Studio will detect the presets and list them as configurations (e.g., "debug", "release", etc.). You can then select a preset (e.g., Debug) and use Visual Studio’s CMake menu to configure and build. The template is set up to be friendly with MSVC – it has specific options for Windows in the CMake scripts (e.g., to adjust warning levels, enable MSVC specific security checks in debug). There’s also mention of “specific options for Windows” in the ready CMakeLists, which likely refers to things like `/MP` (multi-processor build), `/Zo` (enhanced debugging), etc., being set.

* **Visual Studio Developer Command Prompt / MSBuild:** You can also generate a Visual Studio project/solution if you prefer. For example, run:

  ```bash
  cmake -G "Visual Studio 17 2022" -A x64 --preset debug
  ```

  Actually, with presets, you wouldn’t specify `-G` manually; instead, you might have a preset configured for Visual Studio if needed. If not, you can still use the Ninja approach on Windows.

* **Ninja with MSVC or Clang on Windows:** If you have Visual Studio or the Build Tools installed, you also have the option to use Ninja on Windows (which can be faster than MSBuild). CMake Presets may be configured to use Ninja by default. In that case, running `cmake --preset debug` on Windows will likely choose Ninja + MSVC as the compiler (unless overridden). This is fine and will produce the build in `build/debug`. You can then build with `cmake --build --preset build-debug`. If you want to use Clang on Windows, you might need to tweak the preset or environment (the boilerplate could have presets for that too, or you can set the `CC`/`CXX` env variables to point to clang-cl or clang).

* **PowerShell script:** Use `build_all.ps1` for an automated build. Open PowerShell, navigate to the project directory, and run:

  ```powershell
  .\build_all.ps1
  ```

  This script will likely call cmake with the presets and possibly run tests similarly to the bash script. It’s tailored for Windows, possibly handling any environment prep (like ensuring vcpkg integrates properly or selecting WinMD for NSIS etc.).

**Dependency management on Windows:** Using vcpkg on Windows is very convenient. Make sure `VCPKG_ROOT` is set (for example: `set VCPKG_ROOT=C:\path\to\vcpkg`) *before* running CMake, so that the toolchain file is picked up. The presets `vcpkg-debug` and `vcpkg-release` explicitly do this, but if the env var is there, even `debug` preset should find it. The manifest will instruct vcpkg to install libraries (like GTest) for the appropriate triplet (e.g., `x64-windows` by default). The first CMake configure on Windows might trigger a vcpkg install process that downloads ports – allow it to complete. If you prefer not to use vcpkg, you can manually install dependencies or use another package manager, but you should then disable the vcpkg toolchain (remove or unset `VCPKG_ROOT` and edit CMakeLists accordingly).

**Special considerations on Windows:**

* *Compiler Warnings:* The template enables a lot of warnings and static analysis even on MSVC. You might see warnings about unsafe functions or other issues; these are intended to help you improve code quality.
* *Sanitizers:* As noted, AddressSanitizer is available in Visual Studio (for x64) in latest versions, but Thread and UB sanitizers are not. If you use the sanitizer presets on MSVC, they might be ignored or produce an error. It’s recommended to use sanitizers on Windows only with the Clang toolset (or just use Linux for that aspect).
* *Line Endings:* `.gitattributes` or similar might enforce LF endings. If you create new files on Windows, ensure consistent line endings if collaborating cross-platform.
* *Long Paths:* If you hit path length issues (e.g., when using deep vcpkg paths), enable long path support in Windows (a setting in modern Windows 10+), or use a shorter root path. This rarely is an issue now, but occasionally a deeply nested dependency might approach the 260 char path limit.

### macOS

On macOS, the flow is similar to Linux. Apple’s Clang is the typical compiler. Make sure to install the Command Line Tools (`xcode-select --install`) or Xcode. Also, use Homebrew to install any missing tools: e.g., `brew install cmake ninja doxygen graphviz`.

The presets will work on macOS and will likely default to Ninja + Clang. Example:

```bash
cmake --preset debug
cmake --build --preset build-debug
```

This will produce a `build/debug` as on other platforms. Running tests and docs is the same as well.

**Frameworks and macOS bundles:** The boilerplate does not specifically create macOS application bundles (.app) or frameworks. It generates standard CLI binaries. If your project is a library or command-line tool, that’s fine. If you wanted to create a macOS app bundle, you might need to adjust the CPack or add a bundle target. Out of the box, packaging on macOS might not be configured (no dmg or pkg generator specified by default). You can still use `cpack` to create a TGZ or ZIP of the install if needed.

**Homebrew and vcpkg:** You have a choice on macOS to use either Homebrew for dependencies or vcpkg (which also supports macOS). Since vcpkg is integrated here, it’s easiest to use that for consistency across platforms. Just ensure `VCPKG_ROOT` is set and let CMake run it. If you prefer Homebrew, you’d have to manually find and link libraries, which deviates from the boilerplate’s built-in method.

**Codesigning:** Not addressed by the boilerplate – if you need to codesign or notarize macOS binaries, that would be an additional step outside the scope of the build system. But the produced binaries can be codesigned as usual.

### General Cross-Platform Tips

* The code and build scripts are intended to be platform-agnostic. Conditions in CMake (using `CMAKE_SYSTEM_NAME` checks) handle differences. For example, the boilerplate sets appropriate compiler flags depending on MSVC vs GCC/Clang, and picks the suitable linker options for each platform.
* File paths and separators are handled by CMake, so you shouldn’t need to worry about “\” vs “/”.
* The CI (GitHub Actions) likely runs the build and tests on Ubuntu and Windows, ensuring that a fresh checkout builds fine on those OS. If something works on one OS but not another, it might be a bug in a platform-specific setting – you can check `.github/workflows/build_cmake.yml` to see the matrix of OS it uses (commonly Ubuntu-latest, Windows-latest, maybe macOS-latest).
* If you encounter issues specific to one OS, use the verbose build output (`cmake --build -v`) to troubleshoot. The boilerplate is fairly exhaustive in enabling features, which sometimes means exposing platform quirks (e.g., an aggressive warning on one compiler).

In short, you can use the *same commands on every OS* thanks to CMake Presets. For an end-user who just wants to build your project, the instructions might simply be: *“Install CMake & compiler, then do `cmake --preset release && cmake --build --preset build-release`.”* The boilerplate takes care of the rest, regardless of environment.

## Using the Boilerplate with Different C++ Project Types

This boilerplate is flexible enough to handle various types of C++ projects: executables, libraries (shared or static), and header-only libraries. Here are guidelines on using or adapting it for each scenario:

### 1. Executable Applications

If your project is primarily an application (program) that produces a binary executable:

* You will put your code in the `src/` directory. The template’s `src/CMakeLists.txt` is set up to create an executable target (named after the project) and link it with any libraries in `lib/`. Check that file and modify it as needed (e.g., add source files or set properties like C++ standards or compiler-specific options if needed).
* If you don’t have any separate libraries, you can ignore the `lib/` folder entirely. The main `CMakeLists.txt` will still add `src/` as a subdirectory, which is sufficient.
* You might still use `include/` for common headers. Make sure to include those directories in your target include paths (the template likely already does that globally or in `src/CMakeLists.txt`).
* **Example:** Suppose you’re writing a CLI tool. You’d implement `src/main.cpp` and maybe other `.cpp` in src. The boilerplate will create an executable. You can write unit tests for the application logic in `tests/` using GTest. The structure works out of the box for this case.
* **Installation/Packaging:** The CPack config by default will treat the application as the main deliverable. On Windows, it will package the exe and any required DLLs; on Linux, it will package the binary into /usr/bin, etc., because the install rules in the main CMakeLists target the project’s runtime to `bin/`.

### 2. Libraries (Static or Shared)

If your project is a library (or multiple libraries) that other projects will use:

* Use the `lib/` directory structure. You can create one or multiple library modules. For a single library project, you might choose to use one subfolder (e.g., `lib/mylib`) and put all code there.

* In `lib/mylib/CMakeLists.txt`, define your library target. For example:

  ```cmake
  add_library(mylib STATIC 
      src/MyLibClass.cpp 
      src/Utils.cpp)
  target_include_directories(mylib PUBLIC 
      $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
      $<INSTALL_INTERFACE:include>)
  target_compile_features(mylib PUBLIC cxx_std_20)
  # (and any library linking or compile options needed)
  ```

  You can choose `STATIC` or `SHARED` for the library type. The template might default to static libraries for internal libs – static is a safe default, but you can switch to shared if needed.

* Make sure the root `CMakeLists.txt` is including your lib. The template adds the entire `lib/` directory via `add_subdirectory(lib)`. If you created a new subfolder under `lib/`, you likely also need to add `add_subdirectory(mylib)` inside `lib/CMakeLists.txt` **or** modify root CMakeLists to individually add each library directory. Since the template did not include a default `lib/CMakeLists.txt` (we saw none in the file list, meaning `add_subdirectory(lib)` might be trying to add all subdirs automatically), you have two approaches:

  * Create `lib/CMakeLists.txt` yourself. Inside it, use `file(GLOB ...)` or explicit `add_subdirectory` calls for each lib. For example:

    ```cmake
    add_subdirectory(lib1_name)
    add_subdirectory(lib2_name)
    ```

    If you do this, the root `add_subdirectory(lib)` will process this new CMakeLists and include all libs.
  * Alternatively, replace the root’s `add_subdirectory(lib)` with individual lines for each lib once you know their names.

  The approach depends on how you prefer to organize and whether you anticipate adding many libs dynamically.

* **Library with no executable:** If your project is purely a library, you can remove or ignore the `src/` folder (and remove `add_subdirectory(src)` from root CMakeLists). The boilerplate can still be used – you’d just be building libs and tests. You might also adjust CPack config so that it packages a library (perhaps as a DLL/.so and dev headers).

* **Multiple libraries:** The structure supports multiple libraries (as shown by placeholders for lib1 and lib2). Each can have its own tests. One lib can depend on another – you’d use `target_link_libraries(lib2 PUBLIC lib1)` in CMake if lib2 uses lib1’s functionality, for example. The boilerplate doesn’t hardcode any inter-lib links, so you manage that in your CMake files as needed.

* The boilerplate also mentions “library versioning” – likely it sets up SOVERSION or version macros. Check if there’s a `VERSION` specified in `project()` (we saw `VERSION 1.0.0` in the project command) and possibly the CMake scripts might generate a header with version info or set properties on shared libs. This is useful if you build a shared library and want to assign it a version for packaging.

* **Testing libraries:** For each library, you can create tests in `lib/yourlib/test/`. The example shows test files named like `lib_test_something.cpp`. You would typically add an executable for tests, e.g.:

  ```cmake
  add_executable(yourlib_tests test/lib_test_something.cpp)
  target_link_libraries(yourlib_tests PRIVATE yourlib GTest::gtest_main)
  add_test(NAME YourLibTest COMMAND yourlib_tests)
  ```

  You might do this in the `lib/yourlib/test/CMakeLists.txt`. The top-level CTest will pick up these tests if `enable_testing()` is called (which it is, in root). The preset `test-library1` suggests perhaps labeling tests; you could label tests by library using CTest’s `LABELS` property and then create presets to run tests by label.

* **Installation for libraries:** If your library is meant to be installed, you may want to adjust the install directives. The template installs the main project target by default. You should add install rules for your library and headers:

  ```cmake
  install(TARGETS mylib 
          EXPORT mylibTargets
          ARCHIVE DESTINATION lib
          LIBRARY DESTINATION lib
          RUNTIME DESTINATION bin)
  install(DIRECTORY include/ DESTINATION include)  # install public headers
  ```

  Also, consider generating a CMake package config for consumers (`cmake/package_nameConfig.cmake` files). The boilerplate doesn’t explicitly mention it, but since it’s a full setup, it might include basic generation of config files in CPackConfig or a separate script.

### 3. Header-Only Libraries

If your project (or one of the libraries in it) is header-only (meaning it doesn’t produce a .lib/.a, but only provides headers and perhaps inline functions/templates):

* You would still create it under `lib/` (or use the root include). Let’s say `lib/headerlib/include/` contains all your headers, and there are no .cpp sources.
* In `lib/headerlib/CMakeLists.txt`, you would use an **INTERFACE library**:

  ```cmake
  add_library(headerlib INTERFACE)
  target_include_directories(headerlib INTERFACE 
      $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
      $<INSTALL_INTERFACE:include>)
  ```

  An INTERFACE target means it has no compiled output, but can carry usage requirements (include paths, compile definitions, etc.). Consumers link to it for include paths.
* You won’t have a `src/` subdirectory for that lib (since no compiled code). You can omit any add\_subdirectory for src.
* Tests for a header-only library can still be written (you’d just link the test against the header library target, which propagates include paths).
* In `vcpkg.json`, if this header-only library depends on other libraries, you list them. If it has no external deps, fine.
* Installation: for a header-only lib, you’d install the headers and perhaps a CMake config file. The INTERFACE target can still be exported in an install script.

### 4. Mixed Projects (Executable + Libraries)

The boilerplate is ideal for projects that have an executable (or multiple) plus internal libraries:

* You can structure core functionality as libraries in `lib/`, and then have one (or more) executables in `src/` that tie everything together. This promotes modularity and reusability.
* For example, if building a game engine (as libraries) and a game (as the executable), the engine components would be in `lib/engine`, etc., and the game in `src/`. The game’s CMakeLists would `target_link_libraries(game PRIVATE engine graphics audio ...)` linking the libs.
* The testing can be both at library level and at application level (integration tests).
* The CI and build scripts don’t need to change – they will build all targets defined.

### 5. Changing Project Name/Structure

When you start using the template, **remember to change the project name** in the top-level `CMakeLists.txt`:

```cmake
project(MyProject LANGUAGES CXX VERSION 1.0.0 DESCRIPTION "My project description")
```

The template might still have a placeholder name like "TEST\_PROJECT". Change that to your actual project name. This name is used for the output binary, and in CPack for naming installers, etc.

If you decide not to use a part of the structure (for example, you have no shaders or no docs), you can remove that folder and the related CMake references (e.g., if no docs, set `BUILD_DOCS` to OFF or remove the docs subdirectory line to avoid requiring Doxygen).

**Adapting to a different project type is usually just a matter of adding or removing subdirectories and adjusting the CMake logic accordingly.** The boilerplate’s modular design helps here: you can remove what you don’t need (and their references in `CMakeLists.txt`), and similarly add new components by following the established patterns.

## Extending the Boilerplate – Adding New Modules or Dependencies

One of the goals of this boilerplate is to make it easy to grow your project. Here’s how to extend it:

### Adding a New Library Module

If you want to add another library (say, `lib3_name` as a new module):

1. **Create the folder structure:** Under `lib/`, create a new directory for your module, e.g., `lib/gameplay/` (if you were adding a gameplay module library). Inside it, create subdirs for `include/`, `src/`, and `test/` (as needed). You can copy the structure from an existing lib (like `lib1_name`) as an example. Ensure the names of the files and the references match your new module.
2. **CMakeLists for the lib:** Create `lib/gameplay/CMakeLists.txt`. Define your library target in it:

   ```cmake
   add_library(gameplay STATIC)
   target_sources(gameplay PRIVATE 
       src/SomeClass.cpp 
       src/AnotherClass.cpp)
   target_include_directories(gameplay PUBLIC 
       $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
       $<INSTALL_INTERFACE:include>)
   # (Add dependencies if this lib uses others: e.g., target_link_libraries(gameplay PUBLIC engine) if engine lib needed)
   ```

   Optionally include a `lib/gameplay/cmake/` folder for module-specific cmake code if you have complex needs.
3. **Add to build:** If using a `lib/CMakeLists.txt` aggregator, add `add_subdirectory(gameplay)` there. If not, add in root:

   ```cmake
   add_subdirectory(lib/gameplay)
   ```

   after the other lib subdirectories. This ensures CMake processes your new module.
4. **Add tests (optional):** If you want unit tests for this library, create `lib/gameplay/test/` and put tests there (e.g., `lib_test_gameplay.cpp`). In `lib/gameplay/test/CMakeLists.txt`, create a test executable:

   ```cmake
   add_executable(gameplay_tests lib_test_gameplay.cpp)
   target_link_libraries(gameplay_tests PRIVATE gameplay GTest::gtest_main)
   add_test(NAME GameplayTests COMMAND gameplay_tests)
   ```

   The top-level `tests/CMakeLists.txt` might also be set up to include all lib tests or label them. Make sure `enable_testing()` is on (it is globally).
5. **Re-run CMake** to pick up the new module. If everything is set correctly, the next build will compile your new library and its tests.

The boilerplate is designed such that adding a new module doesn’t require touching a lot of central files – just adding the subdirectory references. All the global settings (like warnings, sanitizer flags) apply to any target automatically via the included cmake scripts. So your new library will automatically have the same warnings enabled, use the same C++ standard, etc., as the rest.

### Adding a New Executable or Tool

If your project grows to include multiple executables (for example, maybe a CLI tool and a GUI tool in the same repo):

* You can create additional directories under `src/` or parallel to it. For instance, you might make `apps/` directory containing `app1` and `app2` subdirs. You would then add `add_subdirectory(apps/app1)` etc., in the root CMakeLists.
* Each subdir would have a CMakeLists adding an executable. Make sure to set the target name uniquely.
* They can share libraries from `lib/`. Just link them accordingly.
* If the executables are very different (one is optional), you can control their inclusion with CMake options. e.g., `option(BUILD_TOOL_X "Build the X tool" ON)` around the add\_subdirectory for that tool.

### Integrating a New Third-Party Dependency

Often, extending a project means using a new external library. With vcpkg manifest, this is quite simple:

1. **Check vcpkg library availability:** Find the vcpkg port name for the library you want (check vcpkg’s documentation or `vcpkg search`). For example, say you want to add **Boost**. The port name is "boost-\*", but with manifest you can specify features or all of boost.

2. **Edit `vcpkg.json`:** Add the dependency to the `"dependencies"` array. For instance:

   ```json
   "dependencies": [
       "fmt",
       "sdl2",
       "boost-filesystem"
   ]
   ```

   (Adding as a JSON element, make sure syntax is correct).

3. **Configure/Build again:** When you run the CMake configure (`cmake --preset vcpkg-release` or any preset with vcpkg), it will detect the changed manifest and vcpkg will install the new library (and its dependencies) if not already present. You should see in the logs something like: `Installing package fmt:x64-windows...` the first time.

4. **Use the library in CMake:** Once vcpkg installs it, how you use it in CMake depends on the library. Many vcpkg ports provide CMake config files. You typically can do:

   ```cmake
   find_package(fmt CONFIG REQUIRED)
   target_link_libraries(myapp PRIVATE fmt::fmt)
   ```

   For header-only or simple libs, vcpkg might also allow usage without find\_package by linking to an unofficial target (but the clean way is via find\_package if available). In our boilerplate, because we set the vcpkg toolchain, CMake’s `find_package` will automatically find packages in the vcpkg install. For example, since GoogleTest was likely added, the project probably uses `find_package(GTest CONFIG REQUIRED)` and then links `GTest::gtest_main` in tests, which works thanks to vcpkg providing the config.

   The same pattern follows for any new lib. If unsure, consult the vcpkg port documentation for the lib to see usage details.

5. **CMake Targets and include paths:** The vcpkg toolchain will add include paths and link libraries as needed. If a library doesn’t have a CMake config, you might have to manually add include directories or link to `VCPKG::` targets. But most popular ones do have configs.

6. **Alternative: add as submodule or other PM:** If a dependency isn’t in vcpkg, you could integrate it differently:

   * Add the source into your `lib/` and treat it like one of your modules (if license allows and it’s small).
   * Or use another package manager like Conan (though that’s outside the default scope of this template – you’d have to incorporate Conan yourself).
   * Or write a custom `Find<Lib>.cmake` in `cmake/` to locate it on the system.

   The boilerplate is not tied to vcpkg exclusively; it just provides it as a convenient default. For example, if you wanted to use **Conan**, you could remove or ignore vcpkg and instead run Conan before CMake to install deps, then use Conan’s CMake integration.

### Updating CI for New Modules/Dependencies

When you extend the project, consider if the CI (GitHub Actions workflow) needs updates:

* If you add a new dependency, ensure the CI environment has any system requirements for it (for example, if it’s something like a library that needs system libs or special tools, install those in the CI yaml). However, if it’s a pure vcpkg library, usually nothing else is needed; vcpkg will handle it.
* If you added a new test executable, the `ctest --preset test-all` should still catch it. If you label tests and have presets for groups, you might add new presets if needed.
* If you added packaging for a new component, adjust CPack config if necessary.
* Usually, though, no CI changes are needed for just adding code or vcpkg dependencies; the existing workflow will just pick them up because it runs CMake and builds all.

To summarize, **extending the boilerplate** is done by following the patterns already in place:

* Use the structured directories to add new code modules.
* Copy/adapt CMake targets as examples.
* List new dependencies in the manifest or CMake as appropriate.
* Everything is centralized via CMake, so as long as CMakeLists are updated, the various tools (build, IDE, CI) will automatically include your new additions.

## Third-Party Dependency Management

The boilerplate uses **vcpkg** for third-party dependency management, which provides a cross-platform way to declare and obtain libraries your project needs. Here’s how dependency management works in this template:

* **Vcpkg Manifest Mode:** The presence of `vcpkg.json` in the root means the project is in manifest mode. You list all direct dependencies in this JSON file under `"dependencies"` (and you can specify version constraints or features if needed). For example, the boilerplate likely includes `"gtest"` (Google Test) in this list, so that unit testing is supported out of the box. When CMake configures the project, the vcpkg toolchain will read this manifest and ensure those packages are installed for the target triplet (platform/arch).

* **Integration with CMake:** In the top-level `CMakeLists.txt`, there is logic to use vcpkg. Specifically, if the environment variable `VCPKG_ROOT` is defined and no other toolchain is set, it will set CMake’s toolchain file to the vcpkg one. This means if you’ve bootstrapped vcpkg and set `VCPKG_ROOT`, you don’t have to do anything special – CMake will automatically use vcpkg. If for some reason you want to opt out, you could unset that var or comment out that section.

  Additionally, CMakePresets might have `cacheVariables` defined to point to the vcpkg toolchain or set the triplet (for example, on x64 Windows, `VCPKG_TARGET_TRIPLET=x64-windows` might be set in the preset). This ensures the correct binary versions of libs are used.

* **Installing Dependencies:** With manifest mode, you typically do **not** run `vcpkg install` manually for each lib. Instead, CMake will call into vcpkg internally to install any missing libraries during the configure step. The first time you configure on a new machine or after adding a dependency, it may download and build that library. They get installed into the `vcpkg_installed` directory within your vcpkg root under the appropriate triplet. These are then found by CMake via config files.

* **Using Libraries in Code:** Once a dependency is added and installed, you can use it in your CMakeLists. For example, for **GLM (a header-only math library)**, after adding `"glm"` to vcpkg.json and configuring, you can do `find_package(glm CONFIG REQUIRED)` and then link to `glm::glm`. For **Boost**, you might add several components like `"boost-filesystem"`, `"boost-system"`, etc., and use `find_package(Boost ...)`. vcpkg provides CMake integration for most ports, which the boilerplate takes advantage of. This way, you don’t have to manually set include directories or library paths; the toolchain does it.

* **Updating and Versioning:** If you want a specific version of a dependency, vcpkg allows you to specify a version or port snapshot in vcpkg.json (see vcpkg documentation on versioning). If you run `vcpkg upgrade` it can update ports, but in CI and a team environment, it’s good to lock versions for stability. The template doesn’t force a specific vcpkg commit, but you might choose to, for example, include vcpkg as a submodule at a known commit for reproducibility.

* **Platform Specific Dependencies:** The manifest can specify conditional dependencies based on platform. For example, if you need one library on Windows and a different one on Linux, you can have `"dependencies": { "platform": "windows", "name": "foo" }` entries. This helps manage platform-specific needs. Check vcpkg manifest documentation for exact syntax.

* **Non-vcpkg Dependencies:** If a required library is not available in vcpkg or you choose not to use vcpkg for it, you have a few options:

  * **Find it on the system:** Write a `FindXYZ.cmake` module or use CMake’s `find_package` if it’s something common that CMake knows (like Threads or OpenGL). Place custom Find modules in the `cmake/Modules` folder (ensure you add that to `CMAKE_MODULE_PATH`).
  * **Add as subproject:** You can include the library’s source in, say, an `external/` directory and use `add_subdirectory` to build it as part of your project. This way, you avoid external package managers. The boilerplate doesn’t have an `external/` folder by default, but you can create one. For instance, some projects vendor dependencies by copying source or adding git submodules, then they integrate via CMake.
  * **Use another package manager:** The template is centered on vcpkg, but nothing stops you from using Conan or others. If using Conan, you’d typically run it prior to CMake to install deps, then CMake would find those. That would be an out-of-band process not currently automated by this boilerplate.

* **Removing a dependency:** If you remove something from vcpkg.json, you might want to run `vcpkg remove` for it, but generally it just won’t be used anymore. Keeping the manifest tidy ensures CI doesn’t waste time building unused libs.

* **Checking in vcpkg artifacts:** Usually, you do not commit the installed libraries or the vcpkg directory (it can be huge). Each developer or CI environment runs the bootstrap and install as needed. You might commit the `vcpkg.json` and maybe a `vcpkg-lock.json` (if you use version locking). Developers should run a CMake configure to get dependencies. The boilerplate’s documentation suggests a script that installs required system packages for different OSes, which could include installing vcpkg itself or needed packages; however, vcpkg being a one-time thing, it’s often managed outside of CMake.

In short, **to add a third-party library**:

* Put it in `vcpkg.json`.
* Include and link it in your C++ code and CMake.
* Let the build handle the rest.

The benefit of this approach is reproducibility and consistency: everyone uses the same library versions, and CI can easily get the environment set up by just using the manifest. It also simplifies cross-platform differences (vcpkg abstracts away whether on Windows you need a different binary than on Linux, etc., as long as the port exists for both).

If at any point you run CMake and it complains about not finding a package or vcpkg, double-check that `VCPKG_ROOT` is set or that you ran the bootstrap. You can also manually trigger an install by invoking `vcpkg install <pkg>:<triplet>` if needed to debug things.

## Automation, CI/CD, and Testing Framework Integration

This project comes with built-in support for Continuous Integration/Continuous Deployment (CI/CD) and various automation scripts to streamline development and maintain code quality. Here’s an overview of the automation and testing aspects:

### GitHub Actions CI

In the `.github/workflows/` directory, there is a workflow file (e.g., `build_cmake.yml`) that defines the CI pipeline for the project. While the exact contents can be referred to in the repo, generally this workflow will:

* **Trigger** on pushes and pull requests to relevant branches (often `main`).

* **Matrix build** across different platforms: typically Windows, Linux, and possibly macOS. This ensures the project builds and passes tests on all supported OS.

* **Install Dependencies**: The workflow will set up the environment, which might include actions like checking out the code, installing CMake, installing vcpkg or other tools, etc. Since the project uses vcpkg, the CI may use a pre-installed vcpkg cache or bootstrap a new one. There is likely a cache step to cache the `vcpkg_installed` packages between runs to speed up subsequent builds.

* **Build**: The CI will run the equivalent of the build script or manual steps. For example, on Ubuntu it might run the `build_all.sh`, and on Windows the `build_all.ps1`, or directly use the CMake presets (the scripts internally use those anyway). This will compile both Debug and Release (depending on the intended coverage).

* **Run Tests**: After building, the CI runs the test suite. This is probably done via CTest (e.g., `ctest --output-on-failure --preset test-all`). If any test fails, the CI job fails.

* **Collect artifacts**: If the build produces useful artifacts (like documentation or packages or coverage reports), the workflow might upload those. For instance, after a successful release build, it could call `cpack` to produce installers and then upload them as GitHub Actions artifacts for download. The template mentions “setup installers for Windows (NSIS) and packages for deb and rpm”, so the CI likely invokes CPack to create those. They could be stored or even deployed (depending on project needs). Since this is a boilerplate, by default it may just do it to verify the process, not necessarily publish them.

* **Coverage**: With gcov & lcov integrated, the CI might generate a code coverage report when tests are run (especially in Linux using gcov). Some projects upload this to a service (like Codecov). Check if there’s any mention of coverage in the workflow or README. If you want coverage, you’d ensure to compile with `-O0 -g --coverage` (maybe a special preset or build flag) and then run tests and lcov to collect results. This might not be enabled by default, but the pieces (lcov) are present to allow it.

* **Static Analysis in CI**: The workflow might also run clang-tidy or other analysis as part of the build. If clang-tidy is set up to run automatically during compilation (via CMake’s `CMAKE_CXX_CLANG_TIDY`), then any warnings it generates could be treated as errors (if so configured) and fail the build, enforcing clean static analysis. Similarly, there may be a separate job or target to check formatting (some projects have a `format-check` target using clang-format). If integrated, the CI could run that to ensure code is formatted per `.clang-format`. Given the template’s emphasis on these tools, you can incorporate such steps (e.g., run `clang-format -Werror` on the diff, etc.).

* **GitLab CI**: The README bullet suggests a GitLab CI configuration is also considered. The template might not include the file, but the structure is such that adapting to GitLab is easy – you’d basically do similar steps in a `.gitlab-ci.yml`. If you host your code on GitLab or another CI, you can mirror the GitHub Actions logic there.

* **Continuous Deployment**: Actual deployment (like releasing artifacts) is not typically done in a boilerplate, but you have everything needed to package, so hooking up a deployment (for example, publishing a release on tag, or uploading to a package repository) can be done when you need it.

**Tip:** If using this template, update the CI badge in your README (if any) and ensure that the CI is actually running on your repository (for example, enabling GitHub Actions on your repo). The boilerplate likely has a badge for GitHub Actions in the README (though at the time of writing it had none since 0 stars, etc., but one can add it).

### Continuous Integration Workflow Steps (Typical)

1. **Checkout code** – Uses `actions/checkout` to get the repository code.
2. **Set up tools** – For example, uses `actions/setup-cmake` or simply the system’s cmake, install ninja, etc. On Windows, might use choco to install ninja or do `-G Ninja` with VS.
3. **Set up vcpkg** – Possibly uses `actions/setup-vcpkg` which can handle caching. If not, it might manually run bootstrap and set `VCPKG_ROOT`.
4. **Configure & Build** – Run CMake configure with presets and then build. If using the provided script, it might just call that script.
5. **Run Tests** – Execute `ctest` or the script might do it.
6. **Post-processing** – Save artifacts like:

   * Testing results (sometimes as JUnit XML if using `CTest --output-junit`).
   * Coverage: If they generate a coverage report (like an HTML or lcov info), upload it or send to codecov.
   * Binaries/packages: Upload NSIS installer, .deb, .rpm, etc., perhaps only on certain branches or when a version tag is made.
7. **Caching** – The workflow likely caches the `build/` folder or more importantly, the `vcpkg` installed libraries, to avoid re-downloading on each run. This can dramatically speed up CI.

The boilerplate’s CI config is meant as a starting point; you can customize it to your needs (for example, add a job for static analysis or split build and test into separate jobs).

### Testing Framework

As mentioned, **Google Test** is included via vcpkg and integrated into the build. A few points about the testing setup:

* All test executables (for each library and the overall test directory) are registered with CTest (this happens because `enable_testing()` is called and each add\_test in CMake registers them).

* You can group tests by naming conventions or labels. The example presets show a `test-library1`, which implies perhaps tests have labels like `library1` that CTest can filter on. Possibly each library’s CMakeLists could add a label to its tests (e.g., `set_tests_properties(gameplay_tests PROPERTIES LABELS "gameplay")`).

* The command `ctest --preset test-all` will run all tests across all components, which is convenient in CI and for developers.

* GTest usage: You write tests using the TEST() macros. Because GTest is included as a dependency, you can include `<gtest/gtest.h>` in your test files. The build links against GTest::gtest\_main or similar, which provides `main()` for tests. If you prefer using Catch2 or another framework, you could swap it out by adjusting the dependencies and test CMakeLists accordingly.

* **Fuzz Testing:** If fuzz tests are implemented (not common in every project, but supported here), enabling `ENABLE_FUZZING` will compile fuzz targets. Running them is separate from CTest (often you run fuzzers manually because they run indefinitely until stopped or input found). The boilerplate sets some fuzz run parameters (FUZZER\_FLAGS) for Clang and encourages using Clang for fuzzing. This is an advanced tool for security and robustness testing.

### Code Quality Automation

Beyond tests, the template automates code quality checks:

* **Clang-Format:** You can enforce formatting by running `clang-format -i` on your source or via an IDE integration. The CI might not automatically check format unless you add a step (some projects do a `git diff` and run clang-format in check mode to ensure no diffs). The config file is provided, so at least all contributors can format consistently.
* **Clang-Tidy & Static Analysis:** If `clang-tidy` is installed and the CMake integration is active, during compilation you may see clang-tidy warnings in the output. The `CodeFormatAndAnalysis.cmake` likely sets `CMAKE_CXX_CLANG_TIDY` to something like `clang-tidy;--format-style=file;--checks=*` or a specific set of checks. This means each file compiled will also be run through clang-tidy. It could slow builds, so sometimes this is enabled only on demand or in CI.

  * You can disable or tailor clang-tidy checks via the `.clang-tidy` file. The provided one in the project presumably has some default checks configured.
  * In CI, you might treat clang-tidy warnings as errors to maintain a high standard of code (the template doesn’t explicitly say, but it’s common to do so).
* **Include-What-You-Use (IWYU):** The mention of IWYU suggests they have considered it. IWYU is a tool to check include directives. Integrating IWYU can be done similarly to clang-tidy (as a CMAKE\_CXX\_INCLUDE\_WHAT\_YOU\_USE target). If turned on, it will output suggestions after compile. Possibly this is set up behind an option in the cmake scripts (like `ENABLE_IWYU`).

  * Typically you wouldn’t run IWYU on every compile in CI (it’s a bit noisy and can be heavy). Instead, you might run it locally when cleaning includes or as a special CI job occasionally.
* **Address/Memory Sanitizer in CI:** Another good practice is to have one of the CI jobs run AddressSanitizer build and tests to catch memory errors. Since presets are available, you could configure an additional job in the workflow to do `cmake --preset debug-sanitize-address` + build + test (with `test-sanitize-address` preset). This isn’t always enabled by default (because sanitizers can find issues that might not be fixed yet), but the boilerplate author clearly expects sanitizers to be used during development. Setting up a weekly or per-PR ASan run can greatly improve code quality by detecting issues early.

### Deployment Automation

Though not fully in scope of a boilerplate, the pieces are in place to automate deployment:

* **CD via GitHub Releases**: One could extend the GitHub Actions to create a release when you push a tag. Using the NSIS installer, .deb, etc., that are built, the workflow could attach them to the GitHub release. The template doesn’t do it by default (since it’s project-specific), but it's easy to implement with the given packaging tools.
* **Documentation deployment**: If you wanted, you could auto-deploy Doxygen docs to GitHub Pages. This would involve a GH Actions step after docs are built to push the HTML to a `gh-pages` branch. Not set by default, but possible.

### Local Developer Automation

There are also scripts intended for developers:

* `devenv_and_run.sh`: This script likely sets up a development environment quickly (maybe via Docker or installing packages) and runs the application. It might be intended for use inside the dev Docker container (for instance, it might mount the project, install apt packages, then compile and run). If you open it, you may find commands to apt-get install all needed packages, demonstrating what you should have on your system. This can be helpful if a new developer wants to quickly get going – they can run this script on a fresh machine (especially a Linux VM) and it will prepare everything.
* `docker_devenv.sh`: Possibly a helper to launch the docker dev environment (maybe it does `docker-compose up dev` or similar). If you prefer working in Docker to avoid installing dependencies on your host, this is the route.
* The provided Docker Compose has a service that automatically rebuilds in the container (the “dev” service mounts the code and lands you in a bash shell in Debug mode). This is very useful for an isolated dev sandbox or for developing on Windows for Linux, etc. The "app" service in Docker Compose can be used to run the final app in Release mode, possibly as a test server if it was a web service (hence the port mapping in the YAML).

**Continuous Integration ensures that the boilerplate and any project based on it remain robust across environments** – every commit is built and tested. Meanwhile, the integration of tools like clang-tidy and sanitizers means that many potential bugs are caught early.

To fully leverage these:

* Always write and update tests for new features.
* Monitor the CI results and fix warnings/errors promptly.
* Use the same build steps locally (via presets or scripts) that CI uses, so you catch issues before pushing.
* Keep the CI configuration updated if you add dependencies or change build logic (e.g., if you add a new required OS package, update the CI YAML’s install step correspondingly).

## Common Pitfalls and Troubleshooting

Despite the careful setup, you might encounter some issues when using or adapting the boilerplate. Below are common pitfalls and ways to address them:

* **CMake Version Too Low:** If you run CMake and get an error like *“CMake version X required”*, it means your CMake is older than 3.26. Solution: Upgrade CMake to the required version. On Linux, you may need to use kitware’s apt repository or a snap. On macOS, brew cask for CMake. On Windows, install the latest from cmake.org. This boilerplate uses modern features (like presets and new commands) that require a recent CMake.

* **Missing Vcpkg or Dependencies Not Found:** If configuration fails with messages about packages not found (e.g., cannot find GTest or some other library), likely the vcpkg integration didn’t run. Make sure you have vcpkg set up and `VCPKG_ROOT` environment variable pointing to it. Another cause could be not using the presets (which automatically use the toolchain). If you manually ran `cmake ..` without the toolchain, CMake wouldn’t know about vcpkg. Always use the provided presets or specify `-DCMAKE_TOOLCHAIN_FILE=$VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake` manually if you aren’t using presets. If you did all that and still not found, check that the dependency name in `vcpkg.json` is correct and that vcpkg actually installed it (you can open `vcpkg_installed/<triplet>/` and see if the library files are there). Running `vcpkg install` manually for that lib might give more insight if something’s wrong.

* **Build Errors on Windows (MSVC):** Some common ones:

  * *MSVC can’t find `<stdio.h>` or other basics:* Usually means you didn’t launch in the Developer Command Prompt or didn’t have the environment. If using the VS GUI or CMakePresets via VS, this shouldn’t happen. If using command line, use the “x64 Native Tools Command Prompt for VS” for running cmake/ninja, or run `vcvarsall.bat` to set env.
  * \*LNK1181 cannot open *.lib:* Possibly vcpkg didn’t install something or a path is too long. Check the path length of the lib listed; if extremely long, enabling long path support might help, or move the project to a shorter path.
  * *Warnings as errors:* The boilerplate might set `/WX` (treat warnings as errors) for some configurations. If you encounter a build break due to a harmless warning (like conversion or unused variable), you have two choices: fix the underlying code to be warning-free (preferred), or disable that specific warning in the CMake files for that target. It’s generally better to keep code warning-free to maintain high quality.
  * *Sanitizer not supported:* If you try to use AddressSanitizer with MSVC, you might get an error that `-fsanitize=address` is unrecognized. MSVC’s CL doesn’t support that flag; only clang-cl does, and even then you need LLVM’s runtime. The preset might not attempt sanitizers on Windows, but if you forced it, know that it’s not really workable except using clang on Windows. Use sanitizers on Linux/Clang for best results.

* **Build Errors on Linux/Clang/GCC:**

  * *Undefined references or link errors:* Possibly missing `target_link_libraries` for something. For example, if you use math functions from `<cmath>` and get undefined ref to `pow`, you might need to link `m` library (though CMake usually handles that). Or if you added a library and forgot to link its dependencies, you’ll see it here.
  * *Multiple definition or ODR issues:* If you inadvertently have the same source file added twice or a function defined in a header without inline in multiple sources, you’ll get linker errors. Check that you didn’t list the same file in multiple targets, etc.
  * *Sanitizer runtime not found:* If you build with sanitizers and try to run a binary, and it errors that it can’t find `libasan.so`, it might mean on your system the sanitizer runtime isn’t in the default library path. On some distributions, you need to install a package (like `libasan` for GCC’s ASan or ensure you use `clang++` which links its own runtime). This is environment-specific. Usually, just using Clang or GCC that comes with sanitizers should work out of the box.

* **Tests Not Running or Not Discovering:** If you run `ctest` and it says “No tests found”, it might be because CTest wasn’t enabled or tests were not built. Make sure `-DBUILD_ALL_TESTS=ON` (it is by default) and that you indeed built the test targets. If you only built the main target and not the tests target, CTest might have nothing. Running `cmake --build --preset build-debug` in the template should build everything (including tests if BUILD\_ALL\_TESTS is ON). If you manually build via IDE, ensure to build the tests project or target. In CLion or VSCode, tests might show up in their test explorers if CTest is integrated well.

* **IDE Integration Issues:**

  * In VSCode with CMake Tools extension, you can choose the presets or let it configure. The presence of CMakePresets should simplify that – you should see the list of presets to choose from. If it doesn’t, update the extension. If using an older approach (kits and variants), you might have conflicts; prefer presets.
  * In CLion, as of 2022.3, it supports CMakePresets too. If not, CLion might just treat it like a normal CMake project (you may have to set CMake options in CLion’s GUI).
  * If your IntelliSense doesn’t pick up includes, ensure the `compile_commands.json` symlink is present at root. Some editors (vim, VSCode) use that for auto-completion. The template provides `compile_commands.json -> build/compile_commands.json`. If that symlink is broken (e.g., on Windows it might not be created as symlink), you may have to copy it manually or adjust your editor settings to point to `build/<config>/compile_commands.json`. On Linux/macOS, the symlink should work.

* **Docker Dev Environment Issues:**

  * If using the provided Docker, sometimes file permissions can be an issue (files created as root vs your user). The docker-compose is likely set up to avoid that by using your UID, but if not, you can adjust the Dockerfile to add a user.
  * If you modify the docker files (like adding packages), remember to rebuild the container (`docker-compose build`).
  * Ensure that the project directory is not overly large or with unneeded files when binding into Docker, as that can slow down things on some OS (especially Windows with file sharing to Linux container).
  * If network is needed in container (to download vcpkg ports), make sure your Docker network settings allow internet access (generally yes unless corporate firewall issues).

* **Continuous Integration Failures:**

  * If the CI fails but your local build passes, inspect the logs carefully. Common differences: case-sensitivity (Linux is case-sensitive, Windows is not – maybe you included a header as `"MyFile.h"` but actual is `"myfile.h"`; works on Windows, fails on Linux), uninitialized memory (sometimes only detected by ASan in CI), or missing dependencies on CI (maybe you installed something locally that CI doesn’t have).
  * Use the same steps as CI locally to reproduce – e.g., use a fresh Docker container that mimics CI environment.
  * If builds are timing out or slow on CI, consider trimming down what CI does (maybe it doesn’t need to build both debug and release every push, could do debug on push, full on release, etc.), or improve caching (cache vcpkg, ccache).
  * If a package fails to build on CI through vcpkg (rare, but could happen if vcpkg port is broken for a platform), you might temporarily disable that dependency for that platform (using manifest `overlay` or conditional) or pin to a known good version, or open an issue in vcpkg.

* **Cleaning and Re-configuring:** If you encounter weird CMake cache issues (like you change something but it’s not taking effect), you can always delete the `build/` directory and re-configure from scratch (or use `cmake --preset <name> --clean-first` to clear the cache). Because everything is out-of-source, a clean build is easy.

* **Understanding the Build Output:** The template sets output directories for artifacts to `bin` and `lib` under the build tree. So after build, check `build/<preset>/bin` for executables and DLLs, `build/<preset>/lib` for static or import libraries. If you don’t see expected outputs, maybe targets weren’t added or named correctly. Use `cmake --build . --target help` in the build dir to list all targets CMake knows; maybe your target has a different name or wasn’t built.

Finally, if you run into a problem not covered here, it can be helpful to consult the repository’s README and issues on GitHub. Since this is a template, others might have had similar questions. The README itself provides a quick summary of usage, which can be a good reference if you feel lost. And of course, standard debugging of CMake (with `--trace-expand` or looking at cache logs) can help for configuration issues.

**Troubleshooting Checklist:**

* Did CMake configure without errors? If not, fix those first (missing packages, etc.).
* Was the correct preset used? (Check CMakeCache.txt to see if options match what you expect).
* Were all intended targets built? (Use `cmake --build --target <name>` if needed).
* Are you running tests in the correct build directory? (CTest by default in a multi-config might need `-C Debug`).
* Did you update submodule or external dependencies? (If vcpkg is submoduled, do `git submodule update`).
* Is your compiler toolchain correct? (Sometimes systems with multiple compilers might pick the wrong one if CC/CXX env is set unexpectedly).
* For any persistent issue, try building in verbose mode (e.g., `cmake --build --verbose`) to see commands, or adding message prints in CMakeLists to debug logic.

