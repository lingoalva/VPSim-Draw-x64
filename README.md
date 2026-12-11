# VPSim-Draw-x64

Experimental Windows x64 work based on Apache OpenOffice AOO50X. The first preview contains two build patches, the upstream notices, and SHA-256 checksums. The Windows installer is pending a clean installation test and review of its product branding.

## Source revision

- Upstream repository: [apache/openoffice](https://github.com/apache/openoffice).
- Base commit: [`05b519973c2abf2f62c042ccf2500826d1ad64ea`](https://github.com/apache/openoffice/commit/05b519973c2abf2f62c042ccf2500826d1ad64ea).
- Reference build identifier: `5.000.9900`, Windows AMD64, English (United States).

| Patch | Change |
| --- | --- |
| [0001](patches/0001-aoo50x-v142-amd64-crt.patch) | Copies the MSVC v142 AMD64 runtime DLLs during Windows configuration and checks their PE machine type. |
| [0002](patches/0002-aoo50x-dbaccess-nullptr.patch) | Uses `nullptr` to initialize the DB Access process-wait pointer, resolving an overload ambiguity in the v142 build. |

## Verify and apply

Clone the upstream source in a new directory. The commands below use PowerShell and Git.

```powershell
git clone --config core.autocrlf=false https://github.com/apache/openoffice.git openoffice-aoo50x
git -C openoffice-aoo50x checkout --detach 05b519973c2abf2f62c042ccf2500826d1ad64ea
$preview = (Resolve-Path 'VPSim-Draw-x64').Path
git -C openoffice-aoo50x apply --check -- "$preview/patches/0001-aoo50x-v142-amd64-crt.patch" "$preview/patches/0002-aoo50x-dbaccess-nullptr.patch"
git -C openoffice-aoo50x apply -- "$preview/patches/0001-aoo50x-v142-amd64-crt.patch" "$preview/patches/0002-aoo50x-dbaccess-nullptr.patch"
```

Run the commands from the directory that contains the preview checkout or extracted source archive. Set `$preview` to the actual extracted directory name if it differs. Stop if the applicability check fails. [SHA-256 checksums](SHA256SUMS)

The patched files are governed by the [Apache License and third-party license notices](LICENSE). [Upstream attribution](NOTICE) is preserved. Apache OpenOffice is a trademark of the Apache Software Foundation and is used here to identify the source project. This is an independent preview.
