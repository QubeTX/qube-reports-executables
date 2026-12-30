## ND-300 v4.3.0

```powershell
& { $dest = Join-Path $env:LOCALAPPDATA "QubeTX\Portable\nd300\4.3.0\cli"; Expand-Archive -LiteralPath ".\nd300-x86_64-pc-windows-msvc.zip" -DestinationPath $dest -ErrorAction Stop; & "$dest\nd300.exe" --version }
```
