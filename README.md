# Albert for Windows

Albert is a free, private personal assistant that runs on your own Windows PC. It keeps your notes, patient and health records, receipts, documents and other records in a local database, and it answers questions with local Qwen AI models, so your everyday records stay on your computer. You can type or talk to Albert. Optional extras such as voice, Google Calendar, Tailscale phone access, and paid Grok or Claude connections can be set up later if you want them.

These are the Windows 11 x64 online installers built on January 1, 2027. Setup needs internet access, because it downloads the AI models and other components.

## Which installer do I need?

Choose **one** installer per Windows profile. All editions use the same Albert desktop shortcut and database. They are alternatives, not separate installations.

| Edition | What it's for | Memory | Free disk space | Download |
|---|---|---|---|---|
| **35B** | The original, most capable edition. Uses `qwen3.6:35b` plus the `qwen2.5` helper model. | Plan for 32 GB RAM (or sufficient dedicated GPU memory) | 55 GiB | [AlbertSetup35B.exe](https://github.com/rframerff-blip/Albert-Installers/releases/latest/download/AlbertSetup35B.exe) |
| **V1-8** | A lighter edition for smaller PCs. Uses `qwen3-vl:8b` plus the `qwen2.5` helper model. Compared with 35B, complex answers, command selection and image reading may be less accurate. | Targets 16 GB RAM (not yet verified on a 16 GB PC) | 40 GiB | [AlbertSetupV1-8.exe](https://github.com/rframerff-blip/Albert-Installers/releases/latest/download/AlbertSetupV1-8.exe) |
| **VL-4B** | The smallest edition. Uses `qwen3-vl:4b`, with `qwen2.5:1.5b` for intents and text extraction. More errors are possible with commands, answers and image details. Speech, OCR and large documents may cause severe slowdowns or memory errors on 8 GB PCs. | Experimental on 8 GB RAM | 34 GiB | [AlbertSetupVL-4B.exe](https://github.com/rframerff-blip/Albert-Installers/releases/latest/download/AlbertSetupVL-4B.exe) |

All editions need a Windows 11 x64 PC with current graphics drivers (Vulkan). Actual memory use depends on the workload and available GPU memory. First use of speech and OCR may download additional files.

## Setup guide

- [Albert Windows Setup Guide (PDF)](https://github.com/rframerff-blip/Albert-Installers/releases/latest/download/Albert-Windows-Setup-Guide.pdf): first-time setup, optional sign-ins, Google Calendar, microphone, voice training and optional paid AI services.

Double-click the installer normally, from the Windows account that will use Albert. Windows may ask for administrator approval to install missing system software.

## Windows SmartScreen

Windows SmartScreen may warn because the installer is unsigned. Click **More info**, then **Run anyway**. Do not turn off Windows security checks.

## Check your download (SHA-256)

Each installer has a checksum file:

- [AlbertSetup35B.exe.sha256](https://github.com/rframerff-blip/Albert-Installers/releases/latest/download/AlbertSetup35B.exe.sha256)
- [AlbertSetupV1-8.exe.sha256](https://github.com/rframerff-blip/Albert-Installers/releases/latest/download/AlbertSetupV1-8.exe.sha256)
- [AlbertSetupVL-4B.exe.sha256](https://github.com/rframerff-blip/Albert-Installers/releases/latest/download/AlbertSetupVL-4B.exe.sha256)

To check a downloaded installer, open PowerShell in your Downloads folder and run:

```powershell
Get-FileHash .\AlbertSetup35B.exe -Algorithm SHA256
```

(Use the file name of the installer you downloaded.) The result should match:

| File | SHA-256 |
|---|---|
| AlbertSetup35B.exe | `6b451be17ea994216c09c93a06a3e4dbd8ed96f31809d2596ec70cb2dca1e4f5` |
| AlbertSetupV1-8.exe | `5815ed891056025cae2cd9be2beb354e13eb2ace0fc7c698a1e6db648fdb2f15` |
| AlbertSetupVL-4B.exe | `ad2c4658e254c956a5686b6dee0f8eebfb0eed2cfe544a5d53da255bb18a9993` |

## Support Albert

Albert is free. If it helps you and you would like to support its development, a donation is welcome.

[![Support Albert on Ko-fi](https://img.shields.io/badge/Support%20Albert-Ko--fi-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/lifefaithmatters)

**[Support Albert on Ko-fi](https://ko-fi.com/lifefaithmatters)**


## Original README

The short README that came with the installers is also attached to the release: [README.txt](https://github.com/rframerff-blip/Albert-Installers/releases/latest/download/README.txt).

```text
Albert - private Windows 11 x64 online installer previews

Choose ONE installer per Windows profile:
  AlbertSetup35B.exe  - qwen3.6:35b, 55 GiB free, plan for 32 GB RAM.
  AlbertSetupV1-8.exe - qwen3-vl:8b, 40 GiB free, target 16 GB RAM.
  AlbertSetupVL-4B.exe - qwen3-vl:4b, 34 GiB free, experimental on 8 GB RAM.

8B performance notice: Compared with 35B, complex answers, command selection
and image reading may be less accurate. Low memory can slow responses.

VL-4B performance notice: More errors are possible with commands, answers
and image details. Speech, OCR and large documents may cause severe slowdowns
or memory errors on 8 GB PCs. Close other apps and verify important results.
This edition uses Qwen 2.5 1.5B for intents and text extraction. After full
setup, start speech separately via Start > Albert > Albert Voice. Stop it
with Ctrl+C in its console to free memory.

All editions use the same Albert desktop shortcut and database. They are
alternatives, not separate installations in one Windows profile.

Double-click normally. Windows may ask for administrator approval for
system software. Internet access is required. Actual memory use depends
on the workload and available GPU memory.

For just Albert, Python, PostgreSQL and embeddings: append /Core
For a non-installing package check: append /Check

See windows/installer/README.md in the Windows project for details.
This preview is unsigned. Do not disable Windows security checks.
```

## License

Albert is licensed under the GNU General Public License v3.0 or later (GPL-3.0-or-later). See LICENSE. Copyright (C) 2026 Randal Frame.
