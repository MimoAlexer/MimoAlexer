# Alexander Lehmann / MimoAlexer

**Software development · Systems programming · Computational research**

I build software with a focus on Rust, correctness and performance. I'm especially interested in how algorithms behave at scale, how systems fit together, and how to turn computational experiments into reproducible results.

[Research journal ↗](https://alexanderlehmann.dev) · [Repositories ↗](https://github.com/MimoAlexer?tab=repositories)

## Research & open-source contributions

### Covering arrays — CA(73; 3, 28, 3)

Contributed a 73-row strength-three ternary covering array for 28 factors to [ca-tools](https://github.com/chrispbsmolen/ca-tools).

- **74 → 73 rows:** improved the repository's listed upper bound at the time of submission.
- **88,452 interactions:** all verified exhaustively by the upstream checker.
- **Merged upstream:** [Pull request #90](https://github.com/chrispbsmolen/ca-tools/pull/90), November 2026.

The construction builds on earlier work by Alexander LaVerdi and Christopher Smolen. The improvement is a verified upper bound, not a proof of optimality.

[Research write-up ↗](https://alexanderlehmann.dev/posts/73-row-covering-array/)

### Computational geometry

Exploring square packing through numerical optimization, independent geometric checks and reproducible experiments. The search did not establish a smaller packing; the write-up documents the approach and verification limits.

[Chasing a 1979 square-packing record ↗](https://alexanderlehmann.dev/posts/chasing-a-1979-square-packing-record/)

### December computational studies

Thirteen reproducible computational experiments published with methods, results tables, research PDFs and explicit limitations. The studies use simulated or synthetic workloads rather than claiming new physical measurements.

| Study | Selected result |
| --- | --- |
| [Variance at One Tick](https://alexanderlehmann.dev/posts/variance-at-one-tick/) | A balanced floating-point merge returned 2,048× the exact variance on a constructed input. |
| [Where did the plate go?](https://alexanderlehmann.dev/posts/where-did-the-plate-go/) | A sampled distance field lost thin geometry; merely reducing tracing steps could not recover missing zero crossings. |
| [Eleven turns ahead](https://alexanderlehmann.dev/posts/eleven-turns-ahead/) | An orbital integrator's accurate-looking endpoint concealed almost eleven excess revolutions in the tested model. |
| [The second rounding](https://alexanderlehmann.dev/posts/the-second-rounding/) | Resizing and requantizing reversed the advantage of blue-noise dithering in a tested gradient. |
| [Project Mender](https://alexanderlehmann.dev/posts/project-mender-when-scratches-move/) | Concentrating simulated repair sites helped predictable damage and hurt when that damage moved. |
| [Project Prism](https://alexanderlehmann.dev/posts/project-prism-red-cabbage-ph/) | Color calibration transferred poorly across published red-cabbage pigment series in a simulated camera. |

[All thirteen research articles and PDFs ↗](https://alexanderlehmann.dev/#posts)

## Selected projects

| Project | Description | Stack |
| --- | --- | --- |
| [**OpenTrack**](https://github.com/MimoAlexer/OpenTrack) | Self-hosted workspace for issues, projects, documents and team collaboration across web and Linux desktop. | Rust, Axum, PostgreSQL, React, Tauri |
| [**Ratio**](https://github.com/MimoAlexer/ratio) | Developer-focused issue tracker with notes, milestone dependencies and release insights. | Rust, Axum, SQLx, Maud |
| [**EconomySim**](https://github.com/MimoAlexer/EconomySim) | Deterministic, data-driven economy simulation with an interactive terminal interface. | Rust, Ratatui, XML |
| [**Advent of Code**](https://github.com/MimoAlexer/advent-of-code-2026) | Algorithmic puzzle implementations, test cases and documented solution techniques. | Rust |

[2023](https://github.com/MimoAlexer/advent-of-code-2023) · [2024](https://github.com/MimoAlexer/advent-of-code-2024) · [2026](https://github.com/MimoAlexer/advent-of-code-2026)

## Open-source tools

MIT-licensed projects from the December engineering batch.

| Area | Projects |
| --- | --- |
| Systems and languages | [Edgeweave](https://github.com/MimoAlexer/edgeweave) · digital circuit simulator; [Chalkstep](https://github.com/MimoAlexer/chalkstep) · compiler, bytecode VM and debugger; [Queueforge](https://github.com/MimoAlexer/queueforge) · scheduling simulator |
| Developer tooling | [Lockpaths](https://github.com/MimoAlexer/lockpaths) · Cargo dependency analysis; [Pathquill](https://github.com/MimoAlexer/pathquill) · directory snapshots; [Rankline](https://github.com/MimoAlexer/rankline) · directed graph visualization |
| Graphics and simulation | [Glyphloom](https://github.com/MimoAlexer/glyphloom) · glyph atlas packing; [Seamcheck](https://github.com/MimoAlexer/seamcheck-stl) · mesh topology inspection; [Tablewave](https://github.com/MimoAlexer/tablewave) · shallow-water simulation |
| Data and signals | [Rivulet](https://github.com/MimoAlexer/rivulet-csv-sql) · CSV query engine; [Tidepcap](https://github.com/MimoAlexer/tidepcap) · offline capture analysis; [Sweepglass](https://github.com/MimoAlexer/sweepglass) · WAV analysis and spectrograms |

[**Computational experiments**](https://github.com/MimoAlexer/computational-experiments) — source code and reproduction notes for twelve of the December research studies.

## Technical interests

- **Systems:** concurrency, storage engines, networking and performance engineering.
- **Graphics & compute:** GPU programming, CUDA, Vulkan and real-time rendering.
- **Algorithms:** combinatorial optimization, simulation, numerical methods and verification.
- **Software engineering:** reliable backends, developer tools, automated testing and interactive interfaces.

## Tools

![Rust](https://img.shields.io/badge/Rust-202020?style=flat-square&logo=rust&logoColor=white)
![C#](https://img.shields.io/badge/C%23-202020?style=flat-square&logo=dotnet&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-202020?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-202020?style=flat-square&logo=postgresql&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-202020?style=flat-square&logo=linux&logoColor=white)
![Git](https://img.shields.io/badge/Git-202020?style=flat-square&logo=git&logoColor=white)

Rust first, with other languages and tools chosen to fit the problem. I use AI-assisted development where useful and value verifiable tests, clear documentation and honest reporting of limitations.
