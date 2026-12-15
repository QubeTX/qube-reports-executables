## Release Notes

### Added

- Show whole-device GPU utilization on macOS when a driver reading identifies one adapter unambiguously. Preserve missing values and legacy GPU names. (#macm6)

### Changed

- Windows Fast reads CPU inventory without initializing usage counters. Both modes count active logical processors across processor groups and can recover the processor name from the registry. (#perf55)
- Windows Full overlaps the optional BitLocker query with GPU sampling. It waits up to one second from launch for ordinary users and two seconds when elevated, and accepts results already available after sampling. (#perf55)
- Linux checks up to eight ancestors in procfs, uses kernel exit notifications for short commands where available and skips redundant firmware lookups when sysfs already supplied the values. (#perf55)
- Batch Mac CPU topology keys and collect GPU activity alongside System Profiler. (#macm6)
- Refresh the locked `pin-project-lite` dependency to 0.2.19 to replace a withdrawn release.

## Install tr300 (latest)

### Install prebuilt binaries via shell script

```sh
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/QubeTX/qube-machine-report/releases/latest/download/tr300-installer.sh | sh
```

### Install prebuilt binaries via powershell script

```sh
powershell -ExecutionPolicy Bypass -c "irm https://github.com/QubeTX/qube-machine-report/releases/latest/download/tr300-installer.ps1 | iex"
```

## Download tr300 (latest)

|  File  | Platform | Checksum |
|--------|----------|----------|
| [tr300-aarch64-apple-darwin.tar.xz](https://github.com/QubeTX/qube-machine-report/releases/latest/download/tr300-aarch64-apple-darwin.tar.xz) | Apple Silicon macOS | [checksum](https://github.com/QubeTX/qube-machine-report/releases/latest/download/tr300-aarch64-apple-darwin.tar.xz.sha256) |
| [tr300-x86_64-apple-darwin.tar.xz](https://github.com/QubeTX/qube-machine-report/releases/latest/download/tr300-x86_64-apple-darwin.tar.xz) | Intel macOS | [checksum](https://github.com/QubeTX/qube-machine-report/releases/latest/download/tr300-x86_64-apple-darwin.tar.xz.sha256) |
| [tr300-aarch64-pc-windows-msvc.zip](https://github.com/QubeTX/qube-machine-report/releases/latest/download/tr300-aarch64-pc-windows-msvc.zip) | ARM64 Windows | [checksum](https://github.com/QubeTX/qube-machine-report/releases/latest/download/tr300-aarch64-pc-windows-msvc.zip.sha256) |
| [tr300-x86_64-pc-windows-msvc.zip](https://github.com/QubeTX/qube-machine-report/releases/latest/download/tr300-x86_64-pc-windows-msvc.zip) | x64 Windows | [checksum](https://github.com/QubeTX/qube-machine-report/releases/latest/download/tr300-x86_64-pc-windows-msvc.zip.sha256) |
| [tr300-aarch64-unknown-linux-gnu.tar.xz](https://github.com/QubeTX/qube-machine-report/releases/latest/download/tr300-aarch64-unknown-linux-gnu.tar.xz) | ARM64 Linux | [checksum](https://github.com/QubeTX/qube-machine-report/releases/latest/download/tr300-aarch64-unknown-linux-gnu.tar.xz.sha256) |
| [tr300-x86_64-unknown-linux-gnu.tar.xz](https://github.com/QubeTX/qube-machine-report/releases/latest/download/tr300-x86_64-unknown-linux-gnu.tar.xz) | x64 Linux | [checksum](https://github.com/QubeTX/qube-machine-report/releases/latest/download/tr300-x86_64-unknown-linux-gnu.tar.xz.sha256) |
| [tr300-x86_64-unknown-linux-musl.tar.xz](https://github.com/QubeTX/qube-machine-report/releases/latest/download/tr300-x86_64-unknown-linux-musl.tar.xz) | x64 MUSL Linux | [checksum](https://github.com/QubeTX/qube-machine-report/releases/latest/download/tr300-x86_64-unknown-linux-musl.tar.xz.sha256) |


