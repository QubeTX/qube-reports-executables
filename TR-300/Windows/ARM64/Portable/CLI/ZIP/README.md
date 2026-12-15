## TR-300 v5.5.0

```powershell
& { $dest = Join-Path $env:LOCALAPPDATA "QubeTX\Portable\tr300\5.5.0\cli"; Expand-Archive -LiteralPath ".\tr300-aarch64-pc-windows-msvc.zip" -DestinationPath $dest -ErrorAction Stop; & "$dest\tr300.exe" --version }
```
