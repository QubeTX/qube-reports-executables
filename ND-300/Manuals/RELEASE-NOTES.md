## Release Notes

### Fixed

- Ship the 4.2.1 performance changes in desktop installers. The Windows runner lacked unzip during the 4.2.1 build, after crates.io publication. Extract only dist.exe from the hash-verified cargo-dist ZIP using Python and test the real download on Windows Server 2022 before tagging.

## Install nd300 4.2.2

### Install prebuilt binaries via shell script

```sh
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.2.2/nd300-installer.sh | sh
```

### Install prebuilt binaries via powershell script

```sh
powershell -ExecutionPolicy Bypass -c "irm https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.2.2/nd300-installer.ps1 | iex"
```

## Download nd300 4.2.2

|  File  | Platform | Checksum |
|--------|----------|----------|
| [nd300-aarch64-apple-darwin.tar.xz](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.2.2/nd300-aarch64-apple-darwin.tar.xz) | Apple Silicon macOS | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.2.2/nd300-aarch64-apple-darwin.tar.xz.sha256) |
| [nd300-x86_64-apple-darwin.tar.xz](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.2.2/nd300-x86_64-apple-darwin.tar.xz) | Intel macOS | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.2.2/nd300-x86_64-apple-darwin.tar.xz.sha256) |
| [nd300-x86_64-pc-windows-msvc.zip](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.2.2/nd300-x86_64-pc-windows-msvc.zip) | x64 Windows | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.2.2/nd300-x86_64-pc-windows-msvc.zip.sha256) |
| [nd300-x86_64-pc-windows-msvc.msi](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.2.2/nd300-x86_64-pc-windows-msvc.msi) | x64 Windows | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.2.2/nd300-x86_64-pc-windows-msvc.msi.sha256) |
| [nd300-aarch64-unknown-linux-gnu.tar.xz](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.2.2/nd300-aarch64-unknown-linux-gnu.tar.xz) | ARM64 Linux | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.2.2/nd300-aarch64-unknown-linux-gnu.tar.xz.sha256) |
| [nd300-x86_64-unknown-linux-gnu.tar.xz](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.2.2/nd300-x86_64-unknown-linux-gnu.tar.xz) | x64 Linux | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.2.2/nd300-x86_64-unknown-linux-gnu.tar.xz.sha256) |
| [nd300-x86_64-unknown-linux-musl.tar.xz](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.2.2/nd300-x86_64-unknown-linux-musl.tar.xz) | x64 MUSL Linux | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.2.2/nd300-x86_64-unknown-linux-musl.tar.xz.sha256) |


