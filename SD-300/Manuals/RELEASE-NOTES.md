## Release Notes

- Match ND-300's terminal update style. Identify SD-300 when checking and on completion, show the version change and installation method, and keep warnings, recovery links and reboot instructions visible.
- Suppress routine child installer output during updates and repairs. Preserve the JSON coordinator contract, channel selection and verification.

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


