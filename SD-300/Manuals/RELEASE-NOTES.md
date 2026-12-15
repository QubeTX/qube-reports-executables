## Release Notes

- Lead the User Mode terminal with a short status and next step. Overview uses the shared findings even while filtering, distinguishes incomplete checks from resource pressure, and prioritizes critical drive warnings. Keep capture metadata in the inspector and Technician header.
- Size process columns from visible CPU, memory and PID values. Reserve a gap between columns, preserve both ends of overflow names and keep full names available for live filtering and inspection.
- Mark focused inspectors with a labeled, high-contrast border and scroll and return shortcuts. Keep preview, filter editing and keyboard focus distinct in compact, wide, ASCII and color-free layouts.
- Add terminal rendering regressions for missing readings, filtered findings, wide characters, large PIDs and the transition to a persistent inspector.

## Install SD-300 (latest)

### Install prebuilt binaries via shell script

```sh
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/QubeTX/qube-system-diagnostics/releases/latest/download/tr300-tui-installer.sh | sh
```

### Install prebuilt binaries via powershell script

```sh
powershell -ExecutionPolicy Bypass -c "irm https://github.com/QubeTX/qube-system-diagnostics/releases/latest/download/tr300-tui-installer.ps1 | iex"
```

## Download SD-300 (latest)

|  File  | Platform | Checksum |
|--------|----------|----------|
| [tr300-tui-aarch64-apple-darwin.tar.xz](https://github.com/QubeTX/qube-system-diagnostics/releases/latest/download/tr300-tui-aarch64-apple-darwin.tar.xz) | Apple Silicon macOS | [checksum](https://github.com/QubeTX/qube-system-diagnostics/releases/latest/download/tr300-tui-aarch64-apple-darwin.tar.xz.sha256) |
| [tr300-tui-x86_64-apple-darwin.tar.xz](https://github.com/QubeTX/qube-system-diagnostics/releases/latest/download/tr300-tui-x86_64-apple-darwin.tar.xz) | Intel macOS | [checksum](https://github.com/QubeTX/qube-system-diagnostics/releases/latest/download/tr300-tui-x86_64-apple-darwin.tar.xz.sha256) |
| [tr300-tui-x86_64-pc-windows-msvc.zip](https://github.com/QubeTX/qube-system-diagnostics/releases/latest/download/tr300-tui-x86_64-pc-windows-msvc.zip) | x64 Windows | [checksum](https://github.com/QubeTX/qube-system-diagnostics/releases/latest/download/tr300-tui-x86_64-pc-windows-msvc.zip.sha256) |
| [tr300-tui-aarch64-unknown-linux-gnu.tar.xz](https://github.com/QubeTX/qube-system-diagnostics/releases/latest/download/tr300-tui-aarch64-unknown-linux-gnu.tar.xz) | ARM64 Linux | [checksum](https://github.com/QubeTX/qube-system-diagnostics/releases/latest/download/tr300-tui-aarch64-unknown-linux-gnu.tar.xz.sha256) |
| [tr300-tui-x86_64-unknown-linux-gnu.tar.xz](https://github.com/QubeTX/qube-system-diagnostics/releases/latest/download/tr300-tui-x86_64-unknown-linux-gnu.tar.xz) | x64 Linux | [checksum](https://github.com/QubeTX/qube-system-diagnostics/releases/latest/download/tr300-tui-x86_64-unknown-linux-gnu.tar.xz.sha256) |
| [tr300-tui-x86_64-unknown-linux-musl.tar.xz](https://github.com/QubeTX/qube-system-diagnostics/releases/latest/download/tr300-tui-x86_64-unknown-linux-musl.tar.xz) | x64 MUSL Linux | [checksum](https://github.com/QubeTX/qube-system-diagnostics/releases/latest/download/tr300-tui-x86_64-unknown-linux-musl.tar.xz.sha256) |


