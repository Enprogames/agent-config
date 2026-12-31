# Building C++/CLI and .NET projects

Read the repository's build instructions before choosing commands. These rules
apply when .NET code has C++/CLI or native dependencies, including through
project references. Keep project-specific commands and test exclusions in that
project's documentation and link them from its agent guide.

## Start with the normal build

Build the requested target with the repository's normal settings first.
Preserve the project's CLR mode. A deprecation warning alone is no reason
to change `/clr:pure` (`CompileAsManaged=Pure`).

Check the target framework, C++ toolset, SDKs and native dependencies.
.NET Framework and modern .NET have different C++/CLI requirements.
An Any CPU project can still require an x86 test process.

Find Visual Studio tools with Developer PowerShell or `vswhere`. If discovery
misses an installation or reports it as incomplete, use `vswhere -all -products *`
and try MSBuild and the test runner directly from the installation path.

Use the repository's validated Visual Studio MSBuild or `devenv` procedure for
mixed solutions. Use `dotnet build/test` where the relevant dependency graph
supports it. Restore the required package formats, including `packages.config`
where used. Preserve solution-to-project configuration and platform mappings.

## If the linker reports `LNK1104` for `MSVCURT.LIB`

1. Check the build log for `/clr:pure` and identify the MSVC toolset and
   target architecture MSBuild selected for the failing project.
2. Look for `msvcurt.lib` in that toolset's library directory. For Win32,
   check `$(VCToolsInstallDir)lib\x86\msvcurt.lib`. If the file exists,
   check the linker's library search paths.
3. If the file is missing, check the C++/CLI component for that toolset.
   For VS 2022, the library comes with the optional Visual Studio Installer
   component **C++/CLI support for v143 build tools (Latest)**.
   Report a missing component instead of copying libraries from another toolset.

Do not switch from `/clr:pure` to `/clr` to fix this link error. The executable
may build, but .NET Framework tests that reference it can fail during discovery
or execution with `0x80131019`.

## Test-only DLL fallback

Use the repository's approved DLL workaround only if the executable fails
to link or the test runner cannot load it. Leave production projects and
machine settings unchanged. Keep test outputs separate and build the
application normally for release or deployment.

Apply overrides only to the affected projects, configuration and platform.
Check the import order and effective compiler and linker settings. Restore
previous process environment values in `finally`, including on failure.

## Run the intended tests

Copy the required fixtures from their configured location before pointing
tests at a temporary folder. If the tests need native DLLs outside the test
assembly directory, prepend the matching build output directories to `PATH`
for the test process only.

Match the VSTest process architecture to native dependencies. Use freshly
built assemblies and confirm the intended tests ran. A successful exit with
zero tests is insufficient. Use adapter discovery or a maintained fixture list.
When documented process-wide state requires isolation between fixtures, start
a separate runner process for each fixture. `/InIsolation` alone does not
specify a fresh process per fixture.

## When to stop and what to report

Once the requested build succeeds and the intended tests run, stop
troubleshooting the toolchain. Report warnings briefly. Investigate them
only when they affect the requested outcome.

Report commands, configuration, overrides, results and intentional exclusions.
State which tests ran and whether they used a test-only DLL or the normal
application build.

## Sources

- [Discover MSBuild](https://github.com/microsoft/vswhere/wiki/Find-MSBuild)
- [Visual Studio 2022 components](https://learn.microsoft.com/en-us/visualstudio/install/workload-component-id-vs-professional?view=visualstudio)
- [C++/CLI compilation modes](https://learn.microsoft.com/en-us/cpp/dotnet/pure-and-verifiable-code-cpp-cli?view=msvc-170)
- [CRT libraries](https://learn.microsoft.com/en-us/cpp/c-runtime-library/crt-library-features?view=msvc-170)
- [VSTest options](https://learn.microsoft.com/en-us/visualstudio/test/vstest-console-options?view=visualstudio)
