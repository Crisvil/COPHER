# COPHER 3.7.1 / Admin Console 1.4.1 (antivirus false-positive reduction)

COPHER 3.7.0's EFD_Setup.exe was flagged by 6 of 66 engines on VirusTotal (Kaspersky "Trojan-PSW.MSIL.Stealer.gen",
Microsoft "Wacatac.B!ml", machine-learning and cloud verdicts). Nothing malicious was added; the flags came from how the
programs were packaged and from a few patterns that real malware also uses. This release removes those patterns without
removing features.

| What triggered antivirus | Change in 3.7.1 |
|---|---|
| Dashboard, Agent, Tray and Console were published as *compressed* single-file bundles, which look packed/obfuscated (EFD_Tool.exe, built without compression, was 0/66) | Windows programs are built without single-file compression. The installer still compresses with LZMA, so EFD_Setup.exe got smaller (120 MB to 100 MB). |
| A list of crypto-wallet folders and wallet browser-extension IDs was compiled into every .NET program (unused there), which reads like a wallet stealer | Removed from the compiled code. The CryptoWallet check in EFD_Threats.ps1 is unchanged. |
| Setup ran PowerShell with `-ExecutionPolicy Bypass` (Sigma: insecure policy change) | Removed. The inline `-Command` never needed it. |
| Setup wrote an HKLM `Run` value "EFD Tray" (Sigma: autorun key) | The tray icon now starts from a shortcut in the all-users Startup folder; the old Run value is removed on upgrade and uninstall. |
| Setup started the tray through `explorer.exe` (Sigma: explorer process tree break) | Removed from setup. The Dashboard already starts the tray icon when it opens. |
| Missing company/copyright version info | CompanyName, LegalCopyright and Description added to every program and both installers. |

Still expected (these are what an IR tool does, and only code signing plus vendor whitelisting fully settles them):
services (EFDAgent), downloading Sysinternals from Microsoft during setup, WMI queries, debugger/VM checks in .NET runtime
code, and the Dashboard running the collection scripts with a process-scoped execution policy.

See docs/ANTIVIRUS_FALSE_POSITIVES.md for code signing and how to report false positives to vendors.
