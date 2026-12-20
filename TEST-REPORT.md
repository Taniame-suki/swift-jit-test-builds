# Windows x64 Swift JIT Test Build — Test Report

## Build identity

- Swift source repository: [Taniame-suki/swift](https://github.com/Taniame-suki/swift)
- Source revision: `62ab0481bdf079430d6511f12f44a47f6f4e99da`
- Toolchain: Swift 6.6-dev + Assertions
- Target: `x86_64-unknown-windows-msvc`
- Validation workflow: [Run 50610052335](https://github.com/Taniame-suki/swift-jit-build/actions/runs/50610052335)
- Build type: Assertions-enabled validation build; not an optimized release build.

## Validation results

| Check | Result |
|---|---:|
| Expanded Interpreter/JIT tests passed | 8 |
| Unsupported tests | 2 |
| Failed tests | 0 |
| Installed `swift.exe` Foundation JIT smoke test | PASS |
| Installed `swiftc.exe` compile/link/run smoke test | PASS |
| Package creation and upload to private Actions artifact | PASS |
| Original artifact SHA-256 verification before public repackaging | PASS |
| Public Release upload and publication | PASS |

The two Unsupported tests are not failures. The results demonstrate that the exercised JIT and installed-toolchain smoke-test paths passed; they do not claim that every Windows JIT scenario has been tested.

## Public package

The tester-facing package is published as a GitHub pre-release:

- **[Public Release page](https://github.com/Taniame-suki/swift-jit-test-builds/releases/tag/windows-x64-jit-62ab0481bdf0-50610052335)**
- **[Download the Windows x64 toolchain ZIP](https://github.com/Taniame-suki/swift-jit-test-builds/releases/download/windows-x64-jit-62ab0481bdf0-50610052335/swift-windows-x64-62ab0481bdf0-50610052335.zip)**
- [ZIP SHA256 file](https://github.com/Taniame-suki/swift-jit-test-builds/releases/download/windows-x64-jit-62ab0481bdf0-50610052335/swift-windows-x64-62ab0481bdf0-50610052335.zip.sha256)
- [Publication manifest](https://github.com/Taniame-suki/swift-jit-test-builds/releases/download/windows-x64-jit-62ab0481bdf0-50610052335/swift-windows-x64-62ab0481bdf0-50610052335-publication.json)
- [Excluded hidden-file list](https://github.com/Taniame-suki/swift-jit-test-builds/releases/download/windows-x64-jit-62ab0481bdf0-50610052335/excluded-hidden-files-50610052335.txt)

| Property | Value |
|---|---|
| Release tag | `windows-x64-jit-62ab0481bdf0-50610052335` |
| Public ZIP | `swift-windows-x64-62ab0481bdf0-50610052335.zip` |
| ZIP size | 1,016,455,077 bytes |
| ZIP SHA256 | `0b780d3fa8622b00cd7e53c0cc78126e60955c964332a43e6ab52006c31f6709` |
| Files in public ZIP | 2,514 |
| Verified payload checksum entries | 2,513 |
| Excluded hidden files | 1 |

### Package provenance and hidden-file note

The public ZIP was assembled from the private Actions artifact after the downloader's SHA256 digest matched GitHub's artifact metadata.

- Original private artifact name: `swift-windows-x64-62ab0481bdf079430d6511f12f44a47f6f4e99da-50610052335`
- Original artifact ID: `17359811604`
- Original uploaded size: 1,092,899,448 bytes
- Original artifact SHA256: `11a59033b26d1a346683f7bd6e0ef0dc0c09f1b91fb16263875c98bd29de5a05`
- Original expanded package count before artifact upload: 2,515 files

GitHub Actions artifact upload excludes hidden dotfiles by default. One `.gitignore` file was therefore absent from the downloaded artifact. The public ZIP contains 2,514 files, and its `SHA256SUMS.txt` was filtered to match every file actually included. The omitted path is recorded in the publication manifest and the separate exclusion-list asset. No non-hidden checksum-listed file was missing, and all 2,513 included payload files passed SHA256 verification.

The original private Actions artifact remains available for internal provenance. Its download requires read access to `Taniame-suki/swift-jit-build`; the public Release above does not require private-repository access.

## Setup

Extract the public ZIP, open PowerShell in the extracted directory containing `Setup-Swift.ps1`, and run:

```powershell
. .\Setup-Swift.ps1
swift --version
```

For native Windows compilation and linking, Visual Studio 2022 C++ Build Tools are also required. The setup script configures `PATH` and `SDKROOT` for the current PowerShell session.

## Suggested test sequence

1. Download and extract the public ZIP.
2. Verify the package using `SHA256SUMS.txt`.
3. Run `Setup-Swift.ps1` in PowerShell.
4. Confirm the compiler version with `swift --version`.
5. Exercise Swift Interpreter/JIT scripts, including scripts that import Foundation.
6. Compile, link, and execute a small program with `swiftc`.

## Scope and limitations

- This is an Assertions-enabled development/test build, not an optimized performance or production release.
- The validation covers the expanded Interpreter/JIT test selection and installed-toolchain smoke tests listed above.
- Two tests were reported as Unsupported; they must not be counted as passing or failing tests.
