# Netrix releases

Official Windows installers, Portable ZIP, release notes, checksums and issue reports for [Netrix](https://netrix-console.com), a local desktop terminal and connection manager.

## Download

The current Windows x64 prerelease is **0.3.0-beta.14**.

**[Download Lightweight for Windows x64 (9.2 MB)](https://github.com/chighladze/netrix-releases/releases/download/v0.3.0-beta.14/Netrix_0.3.0-beta.14_x64-lightweight-setup.exe)** · [Offline Full with WebView2 (306.9 MB)](https://github.com/chighladze/netrix-releases/releases/download/v0.3.0-beta.14/Netrix_0.3.0-beta.14_x64-offline-full-setup.exe) · [Portable ZIP (10.1 MB)](https://github.com/chighladze/netrix-releases/releases/download/v0.3.0-beta.14/Netrix_0.3.0-beta.14_x64-portable.zip)

Choose **Lightweight** for most PCs. It uses the installed WebView2 runtime or downloads it from Microsoft if needed. Choose **Offline Full** for a disconnected PC. Both installers contain the same application.

Extract **Portable ZIP** to a writable local NTFS folder and open `Netrix.exe`. A new workspace needs hard links. Each PC needs WebView2 Evergreen. Close Netrix before moving the entire folder, including `Netrix.portable` and `Data`. Use the original master password on the next PC.

Back up your workspace before upgrading. The beta.14 Portable build reopened a copy of a beta.13 workspace on the same Windows computer. The saved host, font preferences and Vault item survived two restarts. See the release notes for the scope of testing.

The Netrix executables and installers are unsigned. [Release notes](https://github.com/chighladze/netrix-releases/releases/tag/v0.3.0-beta.14).

| Windows x64 download | Bytes | SHA-256 |
| --- | ---: | --- |
| Lightweight | 9,221,989 | `285990cb8b683da8a3ec3c210bc88b00cd2848eeb32c449e0f9f89b04bcb0e08` |
| Offline Full | 306,924,788 | `094b57ff1278a18b37d46225ca65fd00407261c86d92d5d020cfb7ad6314b717` |
| Portable ZIP | 10,131,962 | `bca281c020b438be85d598aa4887334aa7c90b198463a9cb3deadfbd388dd5aa` |

[Checksum manifest](https://github.com/chighladze/netrix-releases/releases/download/v0.3.0-beta.14/installer-hashes.sha256) · [Release metadata](https://github.com/chighladze/netrix-releases/releases/download/v0.3.0-beta.14/release.json) · [All releases](https://github.com/chighladze/netrix-releases/releases)

Under **Assets**, select a named Netrix EXE or the **Portable ZIP**. GitHub’s **Source code** archives on this release contain the distribution repository. The application source and build guides are available in [netrix-desktop](https://github.com/chighladze/netrix-desktop).

## Verify a download

In PowerShell, use the filename of the EXE or ZIP you downloaded.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Netrix_0.3.0-beta.14_x64-lightweight-setup.exe'
```

Compare the result with `installer-hashes.sha256` from the same release. Read its notes for the exact signing and testing status. Unsigned beta builds are explicitly marked as prereleases and may show a Windows unknown-publisher warning. A checksum lets you verify the downloaded bytes. Publisher signatures are verified separately.

## Installation help

**Beta.8 startup failure:** use the displayed recovery guidance and **Copy diagnostics** option. Exit code 1 alone does not identify the cause. Keep the exact error and your workspace files intact; do not reset the vault to troubleshoot startup. Beta.8 no longer imports the external Visual C++ redistributable DLLs found in beta.5. Its WebView2 setup checks whether the runtime can be opened and attempts offline recovery when needed, but installation from an absent-runtime baseline has not yet been tested.

**Beta.5: backend terminated with `-1073741515` / `0xC0000135`:** Windows could not load a required DLL. Beta.5's backend requires `VCRUNTIME140.dll`, and this prerequisite is not installed by the Netrix installer. Close Netrix, install or repair the official [Microsoft Visual C++ Redistributable x64](https://aka.ms/vc14/vc_redist.x64.exe), restart Windows if Microsoft's installer requests it, then reopen Netrix. The owner confirmed that this removed the reported backend error on another test computer. Keep your Netrix workspace and vault intact. If the error persists, report the exact message; this Windows status can also refer to other missing DLLs.

**Missing WebView2 in beta.5:** if Netrix reports `Could not find the WebView2 Runtime`, close Netrix and install **Evergreen Standalone Installer — x64** from [Microsoft's official WebView2 page](https://developer.microsoft.com/en-us/microsoft-edge/webview2/). Confirm that the runtime installer is published by Microsoft, then reopen Netrix under the same Windows user. Keep your Netrix data and vault intact; deleting hosts, app data or resetting your password is not needed. This recovery restored launch on the computer reported by the owner. Beta.5 includes the full runtime installer, but a broken existing runtime registration can still cause it to skip installation. Automatic recovery from this condition is not fixed in beta.5. If Microsoft's installer fails or says the runtime is already installed, retain its exact message and report the issue.

**Unknown publisher / SmartScreen:** Netrix beta builds are unsigned, so Windows or the browser may warn about its publisher or download reputation. Verify the official release and checksum. Do not disable Windows protection or add blanket exclusions. A named malware detection is a separate issue; report its exact detection name and the installer hash without uploading private workspace files. Trusted code signing is planned, but [Microsoft notes](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation) that new signed files can still show reputation warnings. Microsoft's signature on the bundled WebView2 installer does not sign Netrix.

## Source and customization

The public [Netrix desktop project](https://github.com/chighladze/netrix-desktop) contains the application source under MIT. Fork it to build and customize your own version.

- [Build and run from source](https://github.com/chighladze/netrix-desktop/blob/main/docs/build_instructions.md).
- [Customize Netrix](https://github.com/chighladze/netrix-desktop/blob/main/docs/CUSTOMIZATION.md).
- [Contribute a change](https://github.com/chighladze/netrix-desktop/blob/main/CONTRIBUTING.md).

Use this releases repository for ready-made installers and existing bug reports. Source archives downloaded from netrix-desktop contain application code; source archives here contain distribution documentation.

## Bugs and requests

Search [existing issues](https://github.com/chighladze/netrix-releases/issues), then use the appropriate form:

- [Report a bug](https://github.com/chighladze/netrix-releases/issues/new?template=bug-report.yml): include the Netrix version, Windows version, steps to reproduce, expected result and actual result.
- [Request a feature](https://github.com/chighladze/netrix-releases/issues/new?template=feature-request.yml): describe the problem, proposed improvement and any current workaround.

Reports are public. Remove passwords, tokens, private keys, personal data and private server details from screenshots or logs before posting. Do not upload workspace databases or vault files. Application source and pull requests are available in [netrix-desktop](https://github.com/chighladze/netrix-desktop); public release notes describe the changes delivered to users.

## License

Netrix's existing [MIT license](LICENSE) is included here and in the Windows installer. Third-party components retain their respective licenses.
