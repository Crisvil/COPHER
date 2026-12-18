# Antivirus false positives: why they happen and how to clear them

COPHER is an incident-response tool. To do its job it installs a service, starts at logon, runs PowerShell, queries WMI,
reads browser history and quarantines files. Malware does the same things, so heuristic and machine-learning engines
sometimes flag unsigned builds. The fixes, in order of impact:

## 1. Sign every program and installer (biggest effect)
Unsigned .exe files from a new publisher get the harshest scoring. Buy an OV or EV code-signing certificate
(Certum Open Source, SSL.com, Sectigo, DigiCert; EV certificates gain SmartScreen reputation fastest), or use Azure
Trusted Signing. Then sign after `installer/build.sh`, before makensis packs them and again for the setup files:

    scripts/sign-windows.ps1 -Path 'EFD Dashboard.exe','EFD_Tray.exe','EFD_Agent.exe','EFD_Tool.exe','EFD_Setup.exe' `
        -PfxPath cert.pfx -PfxPassword (Read-Host -AsSecureString) -CertificateThumbprint <thumbprint> `
        -TimestampUrl https://timestamp.digicert.com

With signed scripts the Dashboard could also drop `-ExecutionPolicy Bypass` and use `AllSigned`.

## 2. Report the false positive to each vendor that flags it
Upload the exact file and say it is a false positive for a signed/known DFIR tool. Re-check VirusTotal 1-3 days later.
- Kaspersky: https://opentip.kaspersky.com/ (Submit for analysis, mark as false positive)
- Microsoft Defender: https://www.microsoft.com/wdsi/filesubmission (Software developer, Incorrectly detected)
- Rising / Jiangmin / other small engines: use the vendor's e-mail address shown on the VirusTotal detection list.
- SecureAge / Bkav / ML-only engines: these clear on their own once the file is signed and has reputation.

## 3. Keep builds clean
- Do not publish .NET programs with `EnableCompressionInSingleFile` (looks packed).
- Do not compile lists of wallet paths, browser credential files or stealer-like strings into programs; keep detection
  data in rules/IOC files.
- Avoid `-ExecutionPolicy Bypass`, HKLM Run values and launching through explorer.exe from the installer.
