# Cpl agent guide

Common Purpose Library is a header-only C++ utility library. Public headers live in `src/Cpl`. The only build target is the test application in `src/Test`. The version string is `CPL_VERSION` in `src/Cpl/Defs.h` (currently `1.0.1`). The license is MIT.

This guide is the working agreement for changes on `dev`. It follows the code that landed there from 15 June 2026 through 15 December 2026: 34 commits, authored by Ihar Yermalayeu (git records both `Ihar Yermalayeu` and `Yermalayeu Ihar`). Several of the documentation and test pull requests also carry a co-author trailer. That window did not add modules. It made the existing API documented, smaller at the call site, and safer to test.

## What that half year changed

Treat these as the direction of the code, not as a changelog to extend for its own sake.

- **Public documentation is part of the API.** Every public header received Doxygen comments (`#27`–`#43`), grouped in `prj/txt/DoxygenGroups.txt`. Generated HTML is committed under `docs/help`. `README.md` is the short map of modules, build steps, and test flags (`#50`).
- **Private code stays undocumented.** Doxygen comments were removed from private members (`#29`). Do not put them back.
- **One function, platform branches inside it.** `Cpl::TimeCounter` and `Cpl::TimeFrequency` used to be two copies, one per compiler. They are one function with `#if defined(_MSC_VER)` / `#elif defined(__GNUC__)` / `#else #error` inside the body.
- **One implementation of a shared helper.** Date-time formatting lives only in `Cpl::CurrentDateTimeString` (`src/Cpl/String.h`). Log and the other call sites use it. Do not paste a second formatter.
- **Tests receive the runner options.** `Test::Options` is in `src/Test/TestOptions.h`. Every test is `bool NameTest(const Options& options)` (`#44`).
- **Test artifacts go to one folder.** `-o=` (default `out`) is created before the run. Tests write through `options.OutputPath` (`#45`). Nothing new should land in the process working directory.
- **A log line can target one writer.** `Cpl::Log::Write` takes a writer id. `-1` means every matching writer. `CPL_LOG_ID` and `CPL_LOG_SS_ID` are the macros. Each macro still has an empty fallback when `CPL_LOG_ENABLE` is off.
- **The version is a macro.** `CPL_VERSION` was added in `Defs.h` and set to `1.0.1`. The Conan recipe does not read that macro. It reads the latest git tag (`v1.0.1` → package version `1.0.1`).
- **CI covers `dev` as well as `master`.** GCC, Clang, MinGW UCRT64, and Visual Studio 2022 (Win32 and x64), Debug and Release. Actions were moved to `actions/checkout@v6` and `microsoft/setup-msbuild@v3`.
- **Copyright years are maintained by a script.** `prj/sh/UpdateCopyrights.sh` rewrites the year on line 4 of each source file from the last commit that touched it. The script assumes that exact line.

## Layout

```
src/Cpl/          public headers (the library)
src/Test/         test application
prj/cmake/        CMake test project
prj/vs2022/       Visual Studio 2022 solution (toolset v143, C++17)
prj/conan/        Conan recipe, package name cpl
prj/txt/          Doxygen configuration and group pages
prj/cmd/          GenerateHelp.cmd
prj/sh/           UpdateCopyrights.sh
docs/help/        generated HTML reference (do not edit by hand)
docs/index.html   short project page
```

There is no `.gitignore`. Do not commit `build/`, `out/`, or `bin/`.

## Language and compilers

Supported compilers are Microsoft Visual C++ (`_MSC_VER`) and GCC-compatible compilers (`__GNUC__`, which includes Clang). Any other compiler fails with `#error`. Keep that check when adding platform code.

The test projects compile as C++17. `File.h` still selects a backend for older dialects:

- C++17: `std::filesystem`
- C++14: `std::experimental::filesystem`
- otherwise: Win32 or POSIX

Keep those branches when changing file helpers. A new file function follows the same `#if` ladder as its neighbors (`CPL_FILE_USE_FILESYSTEM`, then `_WIN32`, then `__linux__`).

Before including `windows.h`, define `NOMINMAX` if it is not already defined. Include it as `"windows.h"`, matching the headers that already do.

C++ sources in this repository use CRLF and four-space indents, with no tabs. Markdown uses LF. Preserve both. A line-ending conversion of a header would bury the real diff.

## C++ style

Match the file you are editing. For new code, follow `Log.h`, `Time.h`, and `String.h`.

- `#pragma once`, then the MIT comment block, then includes.
- Include project headers as `"Cpl/Log.h"`, not with angle brackets.
- The library namespace is `Cpl`. Tests use `Test`. Nested namespaces that already exist (`Cpl::Xml`, `Cpl::Yaml`, `Cpl::Console`, `Cpl::PathDetail`) stay nested. Do not add a new namespace for a free function.
- Types and functions are PascalCase (`TimeCounter`, `FileExists`, `MakePath`). Parameters are camelCase. Private data members start with `_` (`_writers`, `_levelMax`).
- Use the aliases in `Cpl::Defs.h`: `String`, `Strings`, `StringList`, `Int`, `Ints`, `UInt`, `Float`, `Floats`.
- Functions defined in a header are marked `CPL_INLINE`.
- Opening brace of a function goes on the next line. Same for `if`, `for`, and `else` in the files that already do this.
- Prefer `NULL` in the C-callback surface of `Log.h`. `Xml.h` and `Yaml.h` use `nullptr`. Do not convert one to the other in a drive-by edit.
- File-local helpers go in an anonymous namespace in that header (see `Match` in `File.h`), not in the public namespace.
- Comments and user-visible strings are English.
- Do not add a `.cpp` for library code. The library is the headers. `CPL_IMPLEMENT` is defined by the test runner before it includes `Log.h` and `Performance.h`. Leave that define in `src/Test/Test.cpp`. Do not uncomment it in `Config.h`.

`File.h` still has a few older spots (brace on the same line, a parameter named `path_`, a double semicolon). When you touch one of those functions, match `DirectoryUp` rather than copying the older shape. Do not reformat the whole header.

## Public headers

A signature in `src/Cpl` is a public API. Renaming, removing, or changing a default argument is a breaking change.

For a new public function or type:

1. Put it in the existing header for that module. Add a header only when the feature is a new module.
2. Document it with the Doxygen pattern below, including `@ingroup` for that module.
3. If you added a header, register it in all of these places:
   - `prj/txt/DoxygenGroups.txt` (a new group under `cpl_types`)
   - the `INPUT` line in `prj/txt/DoxygenConfig.txt`
   - the module table in `README.md`
   - `ClInclude` in `prj/vs2022/Test.vcxproj` and `prj/vs2022/Test.vcxproj.filters`
4. Cover it with a test. The Conan recipe already copies every `src/Cpl/*.h`.

`DoxygenConfig.txt` still names `src/Simd/SimdLib.h`, which is not in this repository. Do not add further paths outside `src/Cpl`, and do not treat that entry as a pattern.

Most modules report failure with `bool` or an empty result. Keep it that way. `Cpl::Yaml` is the exception: parse and serialize throw `Cpl::Yaml::Exception`. Do not introduce exceptions into `File`, `Param`, `Prop`, `Log`, or `String`.

`Log` is shared mutable state. Mutations of the writer list take `_mutex`. `Write` locks the same mutex while it walks writers. New logger state follows that. `AddFileWriter` returns `0` when the file cannot be opened. Callers must be able to tell that from a real writer id.

## Documentation

Public declarations use this comment shape. Indent it with the declaration.

```cpp
/*! @ingroup cpl_time
* \brief Returns the current value of the high-resolution time counter.
* \param [in] count - Number of TimeCounter ticks, typically a difference of two TimeCounter() values.
* \return Duration in seconds.
* \note On Windows the origin is the QueryPerformanceCounter epoch.
*/
```

Rules that the documentation commits settled:

- Document the public function, type, enum, enumerator, typedef, and macro. Enumerators use a trailing `//!<` comment.
- `\param` names the direction: `[in]`, `[out]`, or `[in,out]`.
- Say what the function returns on failure, and name the platform-specific behavior when it differs (Windows versus GCC).
- Macros get `@ingroup`, `\def`, `\brief`, and `\param` lines. Look at `CPL_LOG_ID` in `Log.h`.
- No Doxygen on private members, private nested types, or private methods. A private field is a bare declaration.
- Group blurbs live in `prj/txt/DoxygenGroups.txt`, not only above the first declaration.
- `EXTRACT_ALL` is `NO` and undocumented members are hidden. An undocumented public function disappears from the reference.

`docs/help` is generated. Edit the headers and `prj/txt`, then regenerate. On Windows, with Doxygen on `PATH`:

```bat
prj\cmd\GenerateHelp.cmd
```

Commit the regenerated `docs/help` together with the comment change. Do not hand-edit HTML, CSS, or `menudata.js`. If Doxygen is not available in the environment, update the comments and the Doxygen inputs, and say in the pull request that `docs/help` still needs regeneration.

When a module's purpose or a test flag changes, update `README.md` in the same change. The README table is what people read first. `docs/index.html` is the short project page. Update its contributor list only when a new person has a change in the tree.

`PREDEFINED` in `DoxygenConfig.txt` defines `CPL_INLINE` empty and turns `CPL_LOG_ENABLE` and `CPL_PERF_ENABLE` on, so the reference shows the real macros. A new feature macro that hides an API needs the same treatment, plus an empty fallback in the header.

## Logging and performance switches

`CPL_LOG_ENABLE` and `CPL_PERF_ENABLE` are set in `src/Cpl/Config.h`. Commenting one out must make the matching macros compile to nothing. Any new `CPL_LOG_*` or `CPL_PERF_*` macro needs both the real definition and the empty one.

Logger severity is ordered `None < Error < Warning < Info < Verbose < Debug`. A writer receives messages at its level or quieter. `CPL_LOG` and `CPL_LOG_SS` go to every matching writer. The `_ID` forms take the id returned by `AddWriter`, `AddStdWriter`, or `AddFileWriter`.

Performance macros expand to a `PerformanceHolder` named with `CPL_CAT` and `__LINE__`. Keep that, so two macros in one function do not collide.

## Tests

The runner registers tests with `TEST_ADD` in `src/Test/Test.cpp`:

```cpp
TEST_ADD(LogId);
```

That expects `bool LogIdTest(const Options& options)` and a `Test*.cpp` file that includes `Test/Test.h`. `Test.h` pulls in `TestOptions.h`. A test file that omits `Test.h` does not see `Options`.

CMake globs `src/Test/Test*.cpp`. Visual Studio does not. A new test file is added to `prj/vs2022/Test.vcxproj` and `Test.vcxproj.filters`, or the Windows CI build will not compile it.

Test behavior:

- Return `true` only when the check passed. Return `false` on the first failed check. The runner stops the process on the first `false`.
- Compare results in the test and return `false`. Do not rely on an uncaught exception as the failure path, except when the test is specifically the Yaml exception path.
- Write files only through `options.OutputPath("name.ext")`. That joins `-o` (default `out`) with the file name. The runner creates the folder before any test.
- A new runner flag follows the existing shape: `-name` or `-name=value`, parsed in `Test::Options`, printed by `PrintHelp`, and listed in the README option table. Current flags are `-i`, `-e`, `-ll`, `-lf`, `-o`, `-h`, `-?`.
- Log a setup failure with `CPL_LOG_SS(Error, ...)`, as `MakeTests` does when the output folder cannot be created.
- Keep platform-only tests behind the existing guards (`__linux__` for the pthread performance test, `CPL_TEST_NORETURN` for the no-return case).

Run the suite with no filter before pushing. A filtered run is extra, not a substitute.

```sh
cmake ./prj/cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
./build/Test
```

Useful filters: `./build/Test -i=Log -ll=3 -o=out`.

The CMake test binary links `pthread`, `stdc++`, `stdc++fs`, `m`, and `dl` on Unix. A header that needs another system library has to update `prj/cmake/CMakeLists.txt`, `prj/conan/conanfile.py` (`package_info`), and the README compile line together.

## Build and continuous integration

Both workflows run on push and pull request to `master` and `dev`:

- `.github/workflows/cmake.yml` — GCC, Clang, and MinGW UCRT64, Debug and Release
- `.github/workflows/msbuild.yml` — Visual Studio 2022, Win32 and x64, Debug and Release

Do not drop a compiler, a configuration, or the `dev` branch trigger. The test step runs the executable with no arguments, so the default options must keep working.

Visual Studio writes `bin/v143/<Win32|x64>/<Debug|Release>/Test.exe`.

The Conan package exports headers only. `set_version` uses `git describe --tags --abbrev=0` and strips a leading `v`. A release that changes `CPL_VERSION` is not visible to Conan until a matching tag exists. Do not invent a tag as part of an ordinary code change.

## Copyright and license

Every `.h` and `.cpp` starts with the MIT block already used in the tree. The library line is `Common Purpose Library (http://github.com/ermig1979/Cpl).` Test files say `Tests for Common Purpose Library` and list each author on their own line.

Line 4 is the copyright year line:

```
* Copyright (c) 2021-2026 Yermalayeu Ihar.
```

`prj/sh/UpdateCopyrights.sh` reads exactly that line (`sed '4q;d'`), compares the end year with the last commit year, and rewrites `-YYYY` when they differ. Keep the year range on line 4. After editing a source file whose end year is behind the current year, update that year. From `prj/sh` the script walks `src/Cpl` and `src/Test`. It is a bash script and uses `sed -i`.

Do not replace the MIT terms, and do not add a second license header.

## Checklist

Before opening a pull request onto `dev`:

1. The change stays header-only, and a behavior change has a `Test*.cpp` check registered with `TEST_ADD`.
2. New test sources are in the Visual Studio project and filters, not only on disk for CMake.
3. New or changed public declarations have the Doxygen block, the right `@ingroup`, and no comments on private members.
4. A new header is listed in `DoxygenGroups.txt`, `DoxygenConfig.txt` `INPUT`, `README.md`, and both Visual Studio include lists.
5. Test output goes through `Options::OutputPath`.
6. Platform-specific code has an `#error` or a tested fallback for the other supported compiler.
7. New log or performance macros have an empty definition when the feature switch is off.
8. `CPL_VERSION` moves only when the release version moves, and the copyright end year on touched sources is current.
9. `./build/Test` passes.
10. Generated `docs/help` is either regenerated or called out as not regenerated.
