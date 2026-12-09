# serialTcp unit tests

Unit tests using [Qt Test](https://doc.qt.io/qt-6/qtest-overview.html), in [TestSerialTcpUnit/tst_serialTcp.cpp](TestSerialTcpUnit/tst_serialTcp.cpp). They need Qt 5.10 or later (for `QTest::qWaitFor`) and no serial hardware.

## Build and run
```sh
cd tests/TestSerialTcpUnit
qmake && make && ./TestSerialTcpUnit
```
Or use `.claude/skills/verify/run-unit-tests.sh [--qt5] [testFunction ...]`: it finds qmake and builds like the CI (debug, `-Werror`) in `tests/build-verify` (`-qt5`). Use `qmake6` for Qt 6. Run a single test by naming it, e.g. `./TestSerialTcpUnit textCrlf`, or a single data row with `"tcpPortInvalid:text"`. `-functions` lists all tests, `-datatags` also lists the data rows. Debug builds (`qmake CONFIG+=debug`) add `-Wextra`. The CI ([.github/workflows/ci.yml](../.github/workflows/ci.yml)) runs the unit tests on Linux (Qt 5 and Qt 6) and macOS (Qt 6), as debug builds with `-Werror`.

## How the tests work
The test project compiles `src/comdevice.cpp`, `src/task.cpp` and SimpleQtLogger directly. No logger instance is created, so the tests write no log output.

 - TCP: the device listens on `127.0.0.1` port `0` (any free port); the test connects `QTcpSocket` clients over loopback.
 - Device output is watched with a `QSignalSpy` on `signalDataRecv` and `finished`.
 - Serial: a port name that does not exist, so `init()` fails at open. Data from the serial side is simulated by emitting `signalDataRecv` of the serial device.
 - Screen (stdout): redirected to a temporary file with `dup2()` while the device writes (`captureStdout()`). These tests are skipped on non-POSIX systems.

The TCP limits (64 KB line, 4 MB send buffer) are copied at the top of the test file; keep them in sync with `src/comdevice.cpp`.

## What is covered
| Area | Tests check |
| :--- | :--- |
| Serial device | baud rate invalid (empty, text, zero, negative, trailing characters); open fails and is reported once; send before `init()` does nothing |
| TCP setup | listen address invalid (text, empty, octet too large, `"any "`); port invalid (text, too large, negative); port in use; `any` in any case; IPv6 loopback (skipped without IPv6); send before `init()` does nothing; deleting the device disconnects its clients and frees the port |
| TCP text mode, client → device | complete lines only; trailing CR removed (CRLF → LF), other CRs kept; several lines in one write; a line split across writes; a UTF-8 character split across writes; lines of different clients don't interleave; empty lines |
| TCP text mode, line limit | a line over 64 KB drops only that client, also when it arrives in pieces; a line exactly at the limit is kept; complete lines before an over-long line are still forwarded; a disconnected client's partial line is discarded and not passed to the next client |
| TCP, device → clients | data sent to all clients unchanged; a disconnected client is removed; a client not reading (send buffer over 4 MB) is dropped and a new one is served; send with no clients |
| TCP binary mode | raw pass-through (CR, LF, NUL, 0xFF); a second client is rejected while one is connected, and accepted after it leaves |
| Screen device | raw bytes on stdout; several writes in order (empty write, UTF-8 split); send before `init()` does nothing |
| Task | exits with code 1 if the serial device fails (baud rate, open); serial → TCP; TCP → serial; serial → stdout only with `-o` |

## Not covered
 - Successful serial I/O: there is no serial port (or virtual pair) in the tests. Data to and from the serial device is checked only through `Task` wiring and a failing write.
 - Partial or failed writes to a TCP client (`write failed`, `write partial data`); TCP accept errors.
 - stdout write errors of the screen device.
 - `main.cpp`: command line parsing, logger setup, exit codes of the program. Smoke-test the app with `-h`, `-v`, `-l`.
 - Local input (`-i`): not implemented.
