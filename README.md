# Swift Windows JIT Test Builds

This repository is the public documentation and tester-facing distribution page for the Windows x64 Swift Interpreter/JIT validation effort.

## Latest validated build

- **Toolchain:** Swift 6.6-dev + Assertions
- **Target:** `x86_64-unknown-windows-msvc`
- **Source revision:** `62ab0481bdf079430d6511f12f44a47f6f4e99da`
- **Validation:** 8 expanded Interpreter/JIT tests passed, 2 Unsupported, 0 failed; installed Foundation JIT and `swiftc` compile/link/run smoke tests passed.
- **Full report:** [TEST-REPORT.md](./TEST-REPORT.md)
- **Validation workflow:** [GitHub Actions run 50610052335](https://github.com/Taniame-suki/swift-jit-build/actions/runs/50610052335)

## Public download

The verified test package is published as a GitHub pre-release:

- **[Open the public Release](https://github.com/Taniame-suki/swift-jit-test-builds/releases/tag/windows-x64-jit-62ab0481bdf0-50610052335)**
- **[Download the Windows x64 toolchain ZIP](https://github.com/Taniame-suki/swift-jit-test-builds/releases/download/windows-x64-jit-62ab0481bdf0-50610052335/swift-windows-x64-62ab0481bdf0-50610052335.zip)**
- [Download the ZIP SHA256 file](https://github.com/Taniame-suki/swift-jit-test-builds/releases/download/windows-x64-jit-62ab0481bdf0-50610052335/swift-windows-x64-62ab0481bdf0-50610052335.zip.sha256)
- [Publication manifest](https://github.com/Taniame-suki/swift-jit-test-builds/releases/download/windows-x64-jit-62ab0481bdf0-50610052335/swift-windows-x64-62ab0481bdf0-50610052335-publication.json)
- [Excluded hidden-file list](https://github.com/Taniame-suki/swift-jit-test-builds/releases/download/windows-x64-jit-62ab0481bdf0-50610052335/excluded-hidden-files-50610052335.txt)

Package size: **1,016,455,077 bytes** (about 0.95 GiB).

SHA256:

```text
0b780d3fa8622b00cd7e53c0cc78126e60955c964332a43e6ab52006c31f6709
```

The public ZIP contains 2,514 files. Its `SHA256SUMS.txt` verifies all 2,513 payload files; the checksum file itself is not self-listed. One hidden `.gitignore` file was omitted by GitHub Actions artifact upload defaults. The omission is recorded in the publication manifest and separate exclusion list; it does not affect the Swift toolchain runtime.

The original private Actions artifact remains available for internal provenance in [the private build repository](https://github.com/Taniame-suki/swift-jit-build/actions/runs/50610052335/artifacts/17359811604). Its SHA256 digest was verified before the public package was assembled.

## Using the toolchain

Extract the ZIP, open PowerShell in the extracted directory containing `Setup-Swift.ps1`, and run:

```powershell
. .\Setup-Swift.ps1
swift --version
```

Visual Studio 2022 C++ Build Tools are additionally required for native Windows compilation and linking.

## Repository roles

- [swift](https://github.com/Taniame-suki/swift): Swift source code.
- [swift-jit-build](https://github.com/Taniame-suki/swift-jit-build): private build automation, self-hosted runner workflows, and internal build artifacts.
- [swift-jit-test-builds](https://github.com/Taniame-suki/swift-jit-test-builds): public test-build documentation and tester-facing packages.
- [swift-jit-windows-issue-reproduction](https://github.com/Taniame-suki/swift-jit-windows-issue-reproduction): minimal cross-platform reproduction of the original Windows Swift interpreter/JIT issue.

This is an Assertions-enabled development/test build, not an optimized production release.
