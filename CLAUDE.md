# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

serialTcp is a small Qt console app (builds with Qt 5 and Qt 6; keep both working) that opens a serial port and bridges it bidirectionally to every connected TCP client of a listening TCP server. No auth or access restrictions on incoming connections, by design.

`SimpleQtLogger/` is a git submodule (`../SimpleQtLogger.git`, relative URL) compiled directly into the app. It has its own `CLAUDE.md`; treat it as a separate repo and commit changes there, not here. `main.cpp` requires a minimum `SQTL_VERSION` (1.5.0) with a `static_assert`, so an older submodule fails the build.

## Build and run

qmake project (`serialTcp.pro`, modules `core serialport network`). Needs the Qt SerialPort module installed. `vs-project/` is an old Visual Studio project kept for Windows.

```sh
git submodule update --init      # if SimpleQtLogger/ is empty
qmake && make                    # in-source; Makefile, binary and objects are gitignored
./serialTcp -h                   # usage
./serialTcp -l                   # list serial ports
./serialTcp ttyUSB0 115200 any 65432    # then connect with: nc <host> 65432
```

Once running, the app never exits by itself (only on failure or Ctrl+C), so run it with `timeout` or in the background.

Unit tests (Qt Test, separate qmake project, no serial hardware needed) are in `tests/TestSerialTcpUnit/`; run them after a change:

```sh
cd tests/TestSerialTcpUnit && qmake && make && ./TestSerialTcpUnit
./TestSerialTcpUnit textCrlf            # single test function (-functions lists them)
./TestSerialTcpUnit "tcpPortInvalid:<tag>"   # single data row of a data-driven test
```

The project skill `verify` (`.claude/skills/verify/run-unit-tests.sh [--qt5] [testFunction ...]`) finds qmake (Qt is not on `PATH` on macOS), builds the unit tests like the CI (debug, `-Werror`) in `tests/build-verify` or `tests/build-verify-qt5`, and runs them.

The test project adds `-Wextra` to debug builds (the app does not), so check its build for new warnings. They compile `src/comdevice.cpp`, `src/task.cpp` and SimpleQtLogger directly, create no logger instance (so no log output), and cover `ComDeviceSerial`/`Task` failure paths (baud rate, open), `ComDeviceTcp` over loopback on a free port (text-mode line handling, line and send-buffer limits, broadcast, binary single client, client cleanup on drop, disconnect and destruction), `ComDeviceScreen` (stdout captured via `dup2` in `captureStdout()`) and the `Task` wiring (serial↔TCP, serial→stdout only with `-o`; the serial side is simulated by emitting `signalDataRecv`). The TCP limits are duplicated at the top of `tst_serialTcp.cpp` and in `README.md`; keep them in sync with `comdevice.cpp`. Successful serial I/O is not tested. `tests/README.md` documents the coverage (table per area, and what is not covered); keep it in sync when adding or changing tests.

Also smoke-test the app: build and run `-h`, `-v`, `-l`. The app writes `serialTcp.log` (rolling via SimpleQtLogger: 10 MiB per file, 10 files, set in `main.cpp`) in the working directory.

CI is GitHub Actions (`.github/workflows/ci.yml`), on every push and pull request, with the submodule checked out. It runs Linux Qt 6 (Ubuntu 24.04, distro Qt 6.4), Linux Qt 5 (Ubuntu 22.04, Qt 5.15, qmake is `/usr/lib/qt5/bin/qmake`) and macOS Qt 6.12 (`jurplel/install-qt-action`, module `qtserialport`). Each job builds the app and the unit tests with `CONFIG+=debug QMAKE_CXXFLAGS_DEBUG+=-Werror`, so a compiler warning fails the build, then checks the exit codes of `-h`, `-v`, `-l` (0), no arguments and a nonexistent serial port (1), and runs the unit tests. The old Travis CI (`.travis.yml`) has been removed.

## Architecture

All code is in `src/`:

- `main.cpp`: configures SimpleQtLogger sinks/levels, parses the CLI (`QCommandLineParser`), constructs `Task` on the stack, and starts it via `QTimer::singleShot(0, ...)`. `Task` is deliberately a stack object, not heap-allocated with a parent: its children must be destroyed before the SimpleQtLogger instance (see comment in `main.cpp`). Version string is `TOOL_VERSION` there.
- `comdevice.h/.cpp`: `ComDevice` base `QObject` with a uniform interface: `init()` slot, `slotDataSend(QByteArray)` slot, `signalDataRecv(QByteArray)` and `finished()` signals. Three subclasses, each can be compiled out via `COMDEVICE_ENABLE_SERIAL/TCP/SCREEN` defines (default 1, overrides commented out in `serialTcp.pro`):
  - `ComDeviceSerial`: `QSerialPort`, fixed 8N1, no flow control. Any positive integer baud rate is passed to `QSerialPort`; anything else (non-numeric, zero or negative) fails `init()`.
  - `ComDeviceTcp`: `QTcpServer` plus a list of client sockets; outgoing data is broadcast to all clients. Two modes: `TEXT` (default; multiple clients, per-client byte buffer in `_dataRecv`, forwards only complete `\n`-terminated lines with a trailing `\r` removed) and `BINARY` (`-m`; raw pass-through, and only one client is accepted at a time). A failing or slow client, or one exceeding the line limit, is dropped via `dropClient()` without stopping the server; limits are the constants at the top of `comdevice.cpp`.
  - `ComDeviceScreen`: local stdout output (`-o`), raw bytes via `QFile`. `main.cpp` turns off the SimpleQtLogger console sink with `-o`, because it also writes to stdout. Local input (`-i`) is not implemented (only a warning is logged).
- `task.cpp`: `Task::init()` creates the three devices, wires `signalDataRecv` of one device to `slotDataSend` of another (serial↔TCP always; serial→screen if `-o`; screen→serial if `-i`), and connects every device's `finished()` to `Task::finished(int exitCode)`, which `main.cpp` connects to `QCoreApplication::exit`. Devices only emit `finished()` on failure, so all route through `Task::slotFailed()` and exit with code 1. Any device finishing terminates the whole program. Exit codes are documented in `README.md`; keep them in sync.

To add a new endpoint type, subclass `ComDevice` and wire it in `Task::init()`.

## Conventions

- Logging uses SimpleQtLogger macros (`L_FUNC`, `L_INFO`, `L_NOTE`, `L_ERROR`, ...), not `qDebug`.
- 2-space indentation in `main.cpp`/`task.cpp`; `comdevice.*` indents class bodies by 4 with access specifiers at 2. Match the surrounding file.
- Each source file starts with the MIT license header block.
- Keep the usage text in `README.md` in sync with the CLI options in `main.cpp`.
- A version bump changes only `TOOL_VERSION` in `main.cpp`, in a commit of its own titled `Version vX.Y`.
