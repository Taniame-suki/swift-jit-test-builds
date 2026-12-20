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
| Package creation and upload to Actions artifact | PASS |
| SHA-256 manifest generation | PASS |

The two Unsupported tests are not failures. The results demonstrate that the exercised JIT and installed-toolchain smoke-test paths passed; they do not claim that every Windows JIT scenario has been tested.

## Package details

- Artifact name: `swift-windows-x64-62ab0481bdf079430d6511f12f44a47f6f4e99da-50610052335`
- Artifact ID: `17359811604`
- Uploaded size: approximately 1.09 GB
- Expanded package size: approximately 2.57 GiB
- File count: 2,515
- Integrity manifest: `SHA256SUMS.txt`
- Artifact retention: 30 days; GitHub currently reports expiration on 2027-01-19.

### Download

The package is currently stored as a GitHub Actions artifact in the **private** build repository:

[Download the Actions artifact](https://github.com/Taniame-suki/swift-jit-build/actions/runs/50610052335/artifacts/17359811604)

**Access note:** This download requires read access to `Taniame-suki/swift-jit-build`. This public repository currently hosts the test documentation; the binary package has not yet been copied or published here.

## Setup

After downloading and extracting the package, open PowerShell in the directory containing `Setup-Swift.ps1` and run:

```powershell
. .\Setup-Swift.ps1
swift --version
```

For native Windows compilation and linking, Visual Studio 2022 C++ Build Tools are also required. The setup script configures `PATH` and `SDKROOT` for the current PowerShell session.

## Suggested test sequence

1. Download and extract the package.
2. Verify the package using `SHA256SUMS.txt`.
3. Run `Setup-Swift.ps1` in PowerShell.
4. Confirm the compiler version with `swift --version`.
5. Exercise Swift Interpreter/JIT scripts, including scripts that import Foundation.
6. Compile, link, and execute a small program with `swiftc`.

## Scope and limitations

- This is an Assertions-enabled development/test build, not an optimized performance or production release.
- The validation covers the expanded Interpreter/JIT test selection and installed-toolchain smoke tests listed above.
- Two tests were reported as Unsupported; they must not be counted as passing or failing tests.
- No GitHub Release was created as part of this validation.
