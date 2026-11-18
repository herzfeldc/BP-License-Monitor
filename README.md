# BP License Monitor

Windows x64 desktop installer distribution. This repository contains downloads and installation instructions only, not the application source or business data.

## Install

1. Download **BP-License-Monitor-1.0.0-Setup-x64.exe** from [the latest release](https://github.com/herzfeldc/BP-License-Monitor/releases/latest).
2. Optionally compare its SHA256 with the published SHA256SUMS.txt using PowerShell: `Get-FileHash .\BP-License-Monitor-1.0.0-Setup-x64.exe -Algorithm SHA256`.
3. Run the installer for your Windows user, then launch **BP License Monitor** from the Start menu. No administrator rights, Node.js, Python or Excel installation is needed.

The installer is **unsigned**. Windows SmartScreen or your organization's policies may require IT approval. Follow your organization's software policy.

## First launch

- Use **Open database** to select your existing BluePrism session `.sqlite` database. Obtain an authorized database separately; none is included in this public download.
- Enter your Tenant ID and Dataset ID in the Power BI section, then sign in with your own account. Your account needs access to the selected Power BI dataset.
- Optional connection defaults and MappingList model: choose **File > Open connection configuration folder**, edit `powerbi-config.json` (`tenantId`, `datasetId`, `mappingModelId`, optional `clientId`), and restart.
- Do not put passwords or access tokens in this configuration file. Power BI sign-in tokens are held in memory.

The app runs locally on Windows 10/11 x64 using `127.0.0.1:5184`. If that port is occupied, close the conflicting application and relaunch. Session databases remain at the locations you select. Settings are per-user under `%APPDATA%\BP License Monitor`; uninstalling keeps settings and your databases.

GitHub is used only to distribute the installer. Your databases and settings are not uploaded to GitHub. Power BI access uses Microsoft's services under your own account.

## Verification

The exact installer payload was extracted and tested for application startup, SQLite, local API, React rendering, the bundled Python/Excel reader, pop-out windows, and renderer isolation. Power BI import tests used mocked responses; no production sign-in or database writes were performed during verification.