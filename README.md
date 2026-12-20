# Swift Windows JIT Test Builds

This repository is the public documentation and test-build landing page for the Windows x64 Swift Interpreter/JIT validation effort.

## Latest validated build

- **Toolchain:** Swift 6.6-dev + Assertions
- **Target:** `x86_64-unknown-windows-msvc`
- **Source revision:** `62ab0481bdf079430d6511f12f44a47f6f4e99da`
- **Validation:** 8 expanded Interpreter/JIT tests passed, 2 Unsupported, 0 failed; installed Foundation JIT and `swiftc` compile/link/run smoke tests passed.
- **Full report:** [TEST-REPORT.md](./TEST-REPORT.md)
- **Workflow results:** [GitHub Actions run 50610052335](https://github.com/Taniame-suki/swift-jit-build/actions/runs/50610052335)

## Download status

The validated package is currently stored in a GitHub Actions artifact in the private build repository:

[Open the artifact download page](https://github.com/Taniame-suki/swift-jit-build/actions/runs/50610052335/artifacts/17359811604)

**Important:** Downloading this artifact requires read access to the private repository `Taniame-suki/swift-jit-build`. The binary package has not yet been published in this public repository. This repository currently provides the public test documentation and validation summary.

## Using the toolchain

After downloading and extracting the package, run the following in PowerShell from the directory containing `Setup-Swift.ps1`:

```powershell
. .\Setup-Swift.ps1
swift --version
```

Visual Studio 2022 C++ Build Tools are additionally required for native Windows compilation and linking.

## Repository roles

- [swift](https://github.com/Taniame-suki/swift): Swift source code.
- [swift-jit-build](https://github.com/Taniame-suki/swift-jit-build): private build automation, self-hosted runner workflows, and internal build artifacts.
- [swift-jit-test-builds](https://github.com/Taniame-suki/swift-jit-test-builds): public test-build documentation and, when deliberately published, tester-facing build information and packages.
- [swift-jit-windows-issue-reproduction](https://github.com/Taniame-suki/swift-jit-windows-issue-reproduction): minimal cross-platform reproduction of the original Windows Swift interpreter/JIT issue.

This is an Assertions-enabled development/test build, not an optimized production release. No GitHub Release has been created.
