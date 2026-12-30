## Release Notes

### Improved

- ND-300 and speedqx now use SpeedQX 6.2. Quick checks Cloudflare and Clouvider or consenting M-Lab MSAK. Differences over 20% trigger rechecks of both networks within the remaining budget. Unverified rates are marked provisional.
- Give each network one vote. Correct an outlying Quick base rate only after two consistent checks on the same route. Require independent passes within 10% for fastest repeatable. Deep reverses its second round and can use additional download networks.
- Measure ping and jitter per HTTP reference and compare loaded latency with matched idle readings. Show pass roles, a rolling live rate in Mbps, network weights and the evidence behind each result. Preserve historical v5 replay.

### Fixed

- Wait for pending upload receipts at the data limit. Reject premature socket closures and invalid or expired receiver data. Bound discovery responses and respect rate limits.
- Align the diagnostic timeout with the ten-minute Deep limit, report decimal data budgets consistently and explain when a limit prevented a reading.

## Install nd300 4.3.0

### Install prebuilt binaries via shell script

```sh
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.0/nd300-installer.sh | sh
```

### Install prebuilt binaries via powershell script

```sh
powershell -ExecutionPolicy Bypass -c "irm https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.0/nd300-installer.ps1 | iex"
```

## Download nd300 4.3.0

|  File  | Platform | Checksum |
|--------|----------|----------|
| [nd300-aarch64-apple-darwin.tar.xz](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.0/nd300-aarch64-apple-darwin.tar.xz) | Apple Silicon macOS | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.0/nd300-aarch64-apple-darwin.tar.xz.sha256) |
| [nd300-x86_64-apple-darwin.tar.xz](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.0/nd300-x86_64-apple-darwin.tar.xz) | Intel macOS | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.0/nd300-x86_64-apple-darwin.tar.xz.sha256) |
| [nd300-x86_64-pc-windows-msvc.zip](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.0/nd300-x86_64-pc-windows-msvc.zip) | x64 Windows | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.0/nd300-x86_64-pc-windows-msvc.zip.sha256) |
| [nd300-x86_64-pc-windows-msvc.msi](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.0/nd300-x86_64-pc-windows-msvc.msi) | x64 Windows | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.0/nd300-x86_64-pc-windows-msvc.msi.sha256) |
| [nd300-aarch64-unknown-linux-gnu.tar.xz](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.0/nd300-aarch64-unknown-linux-gnu.tar.xz) | ARM64 Linux | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.0/nd300-aarch64-unknown-linux-gnu.tar.xz.sha256) |
| [nd300-x86_64-unknown-linux-gnu.tar.xz](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.0/nd300-x86_64-unknown-linux-gnu.tar.xz) | x64 Linux | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.0/nd300-x86_64-unknown-linux-gnu.tar.xz.sha256) |
| [nd300-x86_64-unknown-linux-musl.tar.xz](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.0/nd300-x86_64-unknown-linux-musl.tar.xz) | x64 MUSL Linux | [checksum](https://github.com/QubeTX/qube-network-diagnostics/releases/download/v4.3.0/nd300-x86_64-unknown-linux-musl.tar.xz.sha256) |


