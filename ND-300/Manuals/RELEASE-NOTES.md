## Release Notes

### Added

- Let interactive `nd300` users choose User, Technician or Configure before scanning. Add `nd300 --user` for direct summaries. Keep explicit commands and redirects free of startup prompts.
- Open a Quick, Deep and Configure menu for interactive SpeedQX runs. Show the profile limits and M-Lab status before measuring.
- Add `speedqx config` for account-local opt-in and revocation and `--quick` for direct Quick runs. Preserve `--fast`, automation and per-run consent outside the menu.

## Install nd300 4.4.0

### Install prebuilt binaries via shell script

```sh
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.4.0/nd300-installer.sh | sh
```

### Install prebuilt binaries via powershell script

```sh
powershell -ExecutionPolicy Bypass -c "irm https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.4.0/nd300-installer.ps1 | iex"
```

## Download nd300 4.4.0

|  File  | Platform | Checksum |
|--------|----------|----------|
| [nd300-aarch64-apple-darwin.tar.xz](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.4.0/nd300-aarch64-apple-darwin.tar.xz) | Apple Silicon macOS | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.4.0/nd300-aarch64-apple-darwin.tar.xz.sha256) |
| [nd300-x86_64-apple-darwin.tar.xz](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.4.0/nd300-x86_64-apple-darwin.tar.xz) | Intel macOS | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.4.0/nd300-x86_64-apple-darwin.tar.xz.sha256) |
| [nd300-x86_64-pc-windows-msvc.zip](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.4.0/nd300-x86_64-pc-windows-msvc.zip) | x64 Windows | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.4.0/nd300-x86_64-pc-windows-msvc.zip.sha256) |
| [nd300-x86_64-pc-windows-msvc.msi](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.4.0/nd300-x86_64-pc-windows-msvc.msi) | x64 Windows | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.4.0/nd300-x86_64-pc-windows-msvc.msi.sha256) |
| [nd300-aarch64-unknown-linux-gnu.tar.xz](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.4.0/nd300-aarch64-unknown-linux-gnu.tar.xz) | ARM64 Linux | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.4.0/nd300-aarch64-unknown-linux-gnu.tar.xz.sha256) |
| [nd300-x86_64-unknown-linux-gnu.tar.xz](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.4.0/nd300-x86_64-unknown-linux-gnu.tar.xz) | x64 Linux | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.4.0/nd300-x86_64-unknown-linux-gnu.tar.xz.sha256) |
| [nd300-x86_64-unknown-linux-musl.tar.xz](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.4.0/nd300-x86_64-unknown-linux-musl.tar.xz) | x64 MUSL Linux | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.4.0/nd300-x86_64-unknown-linux-musl.tar.xz.sha256) |


