## Release Notes

### Improved

- Identify ND-300 or SpeedQX at the start and end of terminal updates, including errors and already-current results. Match SD-300's update messages. Preserve the paired installation and JSON response.
- Honor ASCII mode and redirected output for both SpeedQX update commands.

## Install nd300 4.3.1

### Install prebuilt binaries via shell script

```sh
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.1/nd300-installer.sh | sh
```

### Install prebuilt binaries via powershell script

```sh
powershell -ExecutionPolicy Bypass -c "irm https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.1/nd300-installer.ps1 | iex"
```

## Download nd300 4.3.1

|  File  | Platform | Checksum |
|--------|----------|----------|
| [nd300-aarch64-apple-darwin.tar.xz](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.1/nd300-aarch64-apple-darwin.tar.xz) | Apple Silicon macOS | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.1/nd300-aarch64-apple-darwin.tar.xz.sha256) |
| [nd300-x86_64-apple-darwin.tar.xz](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.1/nd300-x86_64-apple-darwin.tar.xz) | Intel macOS | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.1/nd300-x86_64-apple-darwin.tar.xz.sha256) |
| [nd300-x86_64-pc-windows-msvc.zip](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.1/nd300-x86_64-pc-windows-msvc.zip) | x64 Windows | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.1/nd300-x86_64-pc-windows-msvc.zip.sha256) |
| [nd300-x86_64-pc-windows-msvc.msi](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.1/nd300-x86_64-pc-windows-msvc.msi) | x64 Windows | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.1/nd300-x86_64-pc-windows-msvc.msi.sha256) |
| [nd300-aarch64-unknown-linux-gnu.tar.xz](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.1/nd300-aarch64-unknown-linux-gnu.tar.xz) | ARM64 Linux | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.1/nd300-aarch64-unknown-linux-gnu.tar.xz.sha256) |
| [nd300-x86_64-unknown-linux-gnu.tar.xz](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.1/nd300-x86_64-unknown-linux-gnu.tar.xz) | x64 Linux | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.1/nd300-x86_64-unknown-linux-gnu.tar.xz.sha256) |
| [nd300-x86_64-unknown-linux-musl.tar.xz](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.1/nd300-x86_64-unknown-linux-musl.tar.xz) | x64 MUSL Linux | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.1/nd300-x86_64-unknown-linux-musl.tar.xz.sha256) |


