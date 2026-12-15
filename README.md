# Cpl

Common Purpose Library — a header-only C++ utility library.

The public headers live in [`src/Cpl`](src/Cpl). The current version is `1.0.1` (`CPL_VERSION` in [`src/Cpl/Defs.h`](src/Cpl/Defs.h)). The license is [MIT](LICENSE).

## Modules

| Header | What it provides |
| --- | --- |
| [`Log.h`](src/Cpl/Log.h) | Thread-safe logger (`Cpl::Log`) with severity levels, stdout and file writers, and `CPL_LOG` / `CPL_LOG_SS` macros. |
| [`Args.h`](src/Cpl/Args.h) | `Cpl::ArgsParser`, a base class for reading `-name value` or `-name=value` command-line arguments. |
| [`Console.h`](src/Cpl/Console.h) | ANSI/VT100 text styling. Escape sequences are emitted on Linux; other platforms get the original text. |
| [`Performance.h`](src/Cpl/Performance.h) | Scoped timing (`Cpl::PerformanceMeasurer`, `Cpl::PerformanceStorage`) and `CPL_PERF_*` macros. |
| [`Html.h`](src/Cpl/Html.h) | Incremental HTML writer (`Cpl::Html`). |
| [`Table.h`](src/Cpl/Table.h) | Fixed-size table with text and HTML export (`Cpl::Table`, `Cpl::SortableTable`). |
| [`Time.h`](src/Cpl/Time.h) | High-resolution time counter and conversions to seconds and milliseconds. |
| [`String.h`](src/Cpl/String.h) | Conversions (`ToStr`, `ToVal`), splitting, case, paths-in-strings, and a date-time string. |
| [`Utils.h`](src/Cpl/Utils.h) | Alignment and rounding helpers. |
| [`File.h`](src/Cpl/File.h) | Paths, directory creation, file search, and file info. Uses `std::filesystem` in C++17, `std::experimental::filesystem` in C++14, and the Win32 or POSIX APIs otherwise. |
| [`GeometryUtils.h`](src/Cpl/GeometryUtils.h) | 2D point, rectangle, and polygon helpers. |
| [`Param.h`](src/Cpl/Param.h), [`ParamV2.h`](src/Cpl/ParamV2.h) | Typed parameters with XML and YAML load/save, plus `CPL_PARAM_*` declaration macros. |
| [`Prop.h`](src/Cpl/Prop.h) | Named properties with description, optional limits, and XML metadata (`CPL_PROP`). |
| [`Xml.h`](src/Cpl/Xml.h) | `Cpl::Xml` DOM parser, printer, and file loader. |
| [`Yaml.h`](src/Cpl/Yaml.h) | `Cpl::Yaml` node tree, parser, and serializer. Parse and serialize throw `Cpl::Yaml::Exception`. |

`CPL_LOG_ENABLE` and `CPL_PERF_ENABLE` are set in [`src/Cpl/Config.h`](src/Cpl/Config.h). Comment a macro out and the matching logging or performance macros compile to nothing.

`Cpl/Defs.h` accepts Microsoft Visual C++ and GCC-compatible compilers (GCC and Clang define `__GNUC__`). Any other compiler fails the build.

## Use the headers

Add `src` to the include path and include only the headers you need:

```cpp
#include "Cpl/Log.h"
#include "Cpl/String.h"

int main()
{
    Cpl::Log::Global().AddStdWriter(Cpl::Log::Info);
    CPL_LOG_SS(Info, "Cpl " << CPL_VERSION << ", value = " << Cpl::ToStr(42));
    return 0;
}
```

Compile a file that uses the logger like this:

```sh
g++ -std=c++17 -Isrc -pthread sample.cpp -o sample
```

File helpers that use the C++ filesystem library also need `-lstdc++fs` on GCC and Clang.

## Build and run the tests

The test application is the only build target. It covers argument parsing, logging, strings, geometry, parameters, properties, performance, tables, YAML, XML, and files.

CMake (GCC, Clang, or MinGW), from the repository root:

```sh
cmake ./prj/cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
./build/Test
```

Visual Studio 2022 (toolset v143, C++17): open [`prj/vs2022/Cpl.sln`](prj/vs2022/Cpl.sln). The executable is written to `bin/v143/<Win32|x64>/<Debug|Release>/Test.exe`.

The test runner reads options in `-name=value` form:

| Option | Meaning |
| --- | --- |
| `-i=<text>` | Run tests whose name contains `<text>`. Repeat to include more than one. |
| `-e=<text>` | Skip tests whose name contains `<text>`. |
| `-ll=<n>` | Log level: 0 None, 1 Error, 2 Warning, 3 Info, 4 Verbose (default), 5 Debug. |
| `-lf=<path>` | Also append the log to this file. |
| `-o=<dir>` | Folder for test artifacts. Default is `out`. |
| `-h`, `-?` | Print the test help and exit. |

Example: `./build/Test -i=Log -ll=3 -o=out`.

## Documentation

The generated HTML reference is in [`docs/help/index.html`](docs/help/index.html). The short project page is [`docs/index.html`](docs/index.html).

On Windows, regenerate the reference with Doxygen on `PATH`:

```bat
prj\cmd\GenerateHelp.cmd
```

The Doxygen inputs are [`prj/txt/DoxygenConfig.txt`](prj/txt/DoxygenConfig.txt), [`prj/txt/DoxygenOverview.txt`](prj/txt/DoxygenOverview.txt), and [`prj/txt/DoxygenGroups.txt`](prj/txt/DoxygenGroups.txt).

## Conan

[`prj/conan/conanfile.py`](prj/conan/conanfile.py) packages the headers as the Conan package `cpl`. The version is the latest git tag with the leading `v` removed (`git describe --tags --abbrev=0`), so create a tag such as `v1.0.1` before exporting. On Linux and FreeBSD the package links `pthread` and `stdc++fs`.

## Layout

```
src/Cpl/       public headers
src/Test/      test application
prj/cmake/     CMake project for the tests
prj/vs2022/    Visual Studio 2022 solution
prj/conan/     Conan recipe
prj/txt/       Doxygen configuration
prj/cmd/       GenerateHelp.cmd
docs/          generated HTML documentation
```

## Continuous integration

GitHub Actions runs on `master` and `dev`:

- GCC, Clang, and MinGW UCRT64 through CMake, Debug and Release ([`.github/workflows/cmake.yml`](.github/workflows/cmake.yml))
- Visual Studio 2022, Win32 and x64, Debug and Release ([`.github/workflows/msbuild.yml`](.github/workflows/msbuild.yml))

## License

MIT. See [LICENSE](LICENSE).

Copyright (c) 2021 Ihar Yermalayeu.
