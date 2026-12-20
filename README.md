<p align="center"><img src="assets/helllab-logo.png" alt="HellLab" width="160"></p>
<h1 align="center">HellLab</h1>
<p align="center"><strong>BUILT TO RESIST.</strong></p>
<p align="center">Independent software protection research · Release integrity · Offline trust</p>
<p align="center"><a href="https://helliosov.github.io/HellLabSite/">Official website</a> · <a href="https://t.me/HellLab">Telegram</a> · <a href="https://github.com/HellLabHQ">GitHub HQ</a></p>

## Research platform

HellLab MAX is an experimental engineering platform for developers shipping compiled software. Its research focuses on making proprietary logic harder to reconstruct, detecting unauthorized modifications and establishing trust across the release lifecycle.

| Research area | Scope |
| --- | --- |
| Code Shield | Compiler-based obfuscation and selected code virtualization |
| Runtime Guard | Runtime and file integrity research |
| Offline trust | Signed entitlements and publisher identity |
| Release integrity | Authenticated release inventories and provenance |

The documented evaluation platform targets Windows x64 EXE and DLL workloads. The public repository contains documentation, not the private protection engine or a production SDK.

## Engineering evidence

The organization profile documents MAX 8.8 local qualification: 20 rebuilt fixtures, 3,546 native/protected comparisons and 89 preserved historical archive hashes. Internal paired startup measurements reported improvements of 19.2% (EXE) and 22.1% (DLL) relative to MAX 8.7. These are development-host results, not independent security benchmarks.

## Documentation

- [Project overview](docs/overview.md)
- [Trial #003 — original evaluation brief](docs/trial-003.md)
- [Roadmap](https://github.com/HellLabHQ/HellLab/issues/1)
- [Organization research snapshot](https://github.com/HellLabHQ)

- [Research roadmap](docs/roadmap.md)
- [Benchmark evidence](docs/benchmarks.md)
- [Public changelog](CHANGELOG.md)
- [Security policy](SECURITY.md)
- [Research partnerships](docs/partnerships.md)

## Collaboration

We welcome independent researchers, software developers and prospective evaluation partners. Share workload requirements, acceptable overhead or feedback on the evaluation methodology through [GitHub issues](https://github.com/HellLabHQ/HellLab/issues/new/choose). Do not post confidential information publicly.

HellLab remains in active research and development. Local qualification does not establish production readiness, immunity to reverse engineering or superiority over commercial products.

**Independent research. Proprietary technology. Protection by design.**
