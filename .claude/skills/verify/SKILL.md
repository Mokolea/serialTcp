---
name: verify
description: Build and run the serialTcp unit tests like the CI does (debug build with -Werror). Use after changing src/ or the unit tests, or when asked to run, verify or check the unit tests. Optional arguments - --qt5 to build against Qt 5, and test function names (or function:tag) to run only those.
---

# Verify: run the unit tests

Run from the repo root (pass on any arguments the user gave, e.g. `--qt5` or test function names):

```sh
.claude/skills/verify/run-unit-tests.sh [--qt5] [testFunction[:tag] ...]
```

- The script finds qmake by itself (Qt is not on `PATH` on macOS). `QMAKE=/path/to/qmake` overrides it.
- It builds in `tests/build-verify` (Qt 6) or `tests/build-verify-qt5` (Qt 5) with `CONFIG+=debug QMAKE_CXXFLAGS_DEBUG+=-Werror`, the same flags as the CI, so any compiler warning fails the build. Rebuilds are incremental. Of the in-source build in `tests/TestSerialTcpUnit/`, it only deletes the generated `tst_serialTcp.moc`: the test source includes it by name and the compiler would take that one (possibly from another Qt version) instead of its own. The in-source build regenerates it on its next `make`.
- Test function names run only those tests, e.g. `textCrlf "tcpPortInvalid:text"`. Add `-functions` to list all tests, `-datatags` to also list the data rows.
- To check both Qt majors, run it once without and once with `--qt5`. The CI runs Qt 5 and Qt 6 on Linux and Qt 6 on macOS.
- It runs only the unit tests. The app smoke test (`-h`, `-v`, `-l` and exit codes) is separate, see `CLAUDE.md` and `.github/workflows/ci.yml`.

## Report

- Quote the `Totals:` line and every `FAIL!` line with its location.
- On a build failure (exit code 3), quote the compiler errors. Never report a build failure as passing tests.
- Exit code 2 means no qmake was found: say which Qt is missing.
- Any other non-zero exit code is the number of failed tests.
- `tcpIpv6Loopback` is skipped (`SKIP`) on machines without IPv6 loopback. That is expected; mention it.
