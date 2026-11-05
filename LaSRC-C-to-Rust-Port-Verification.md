## Background

The LaSRC algorithm was originally coded in Fortran by the original author (Vermote et al). The USGS ported this to C as part of operationalizing it for the Landsat 8 surface reflectance release ([reference](https://www.usgs.gov/landsat-missions/landsat-collection-2-atmospheric-auxiliary-data)). The HLS project originally launched using the C code from the USGS, but other than a few minor changes the HLS team never took over ownership and maintenance of the C code implementation. Over time this lack of ownership and other technical debt became an operational risk to the HLS project.

While the HLS team did reduce some of the technical debt and reduced some risk through efforts to recompile the LaSRC code against modern dependencies ([hls-science-container#2](https://github.com/NASA-IMPACT/hls-science-container/pull/2)), new requirements for the HLS project and desires for other changes to the C code implementation pushed the HLS project to port the C code to Rust. To recap some of the motivations captured in various presentations ([example](https://developmentseed.org/lasrc_rust_presentation/)):

- Rust has great interoperability with Python
- Rust has excellent developer tooling (cargo) for dependency management, compilation, and lint/formatting
- The Rust compiler helps catch errors like memory safety issues and provides useful feedback. Tools like `rust_analyzer` easily integrate into code editors to assist programmers
- Rust is a modern language with higher level "zero cost abstractions" and excellent documentation, making it an attractive language for growing the community developing the LaSRC implementation

These benefits of the Rust language make it an attractive choice for long term maintenance and continued development of the LaSRC algorithm as we consider implementing roadmap features or fixes, including:

- Performance optimizations to reduce runtime and memory requirements, thereby reducing HLS project costs
- Bug fixes
- Improving scientific accuracy of the algorithm, including reverting simplifications made in the C code to reduce the runtime.
- Supporting new auxiliary datasets that provide water vapor and ozone inputs
- Running the Sentinel-2 correction at the HLS product's 30m resolution, instead of running 9x the pixels at 10m and resampling afterwards
- Supporting other satellites

## Methods

The HLS team ported the LaSRC code from C to Rust using human-in-the-loop LLM assistance in the ["refactor" branch of the espa-surface-reflectance](https://github.com/NASA-IMPACT/espa-surface-reflectance/tree/refactor) repository. The team did an initial, subagent-driven port of the C code by comparing the outputs against C code outputs for a small subset of Sentinel-2 and Landsat granules that were chosen for their quick runtimes. This initial effort reproduced the results from the C code for the vast majority of pixels in the example granules.

For the full verification the HLS team compared results from the C code and Rust port using a large, representative sample of Sentinel-2 and Landsat granules. The team iterated on the Rust port and fixed divergences in the Rust code versus the C code implementation until the outputs passed our acceptance thresholds. For full information on the verification methodology, see https://github.com/NASA-IMPACT/hls-project/wiki/Atmospheric-Correction-Validation.

The team performed some initial, high level performance improvement updates to the Rust code to reduce memory utilization and overall runtime. After this initial performance pass the Rust code uses less memory than the C code and is at least 25% faster. This version of the code became the baseline for the migration into the [lasrc-rs](https://github.com/NASA-IMPACT/lasrc-rs) code repository. The team then began implementing code development best practices, including automated linting, type checking, unit testing, and performance benchmarking for pull requests and tagged releases. Each pull request and tagged release `lasrc-rs` is also built into a Conda package and published to the HLS conda channel for easier use.

## Results

The following results were generated using verification notebooks [2] developed by @trangthuyvo0109:

### Landsat

Pull request: https://github.com/NASA-IMPACT/espa-surface-reflectance/pull/24

<img width="2683" alt="image" src="https://github.com/user-attachments/assets/ebca9c5e-08ef-4331-b5e2-20aa66819f1b" />

<img width="1485" alt="image" src="https://github.com/user-attachments/assets/c02d3aad-2a4d-4683-8b3b-3691446aad5f" />

### Sentinel-2

Pull request: https://github.com/NASA-IMPACT/espa-surface-reflectance/pull/27

<img width="2680" alt="image" src="https://github.com/user-attachments/assets/c9c01ead-ddda-40c3-8462-e8607a2153cb" />

<img width="1807" alt="image" src="https://github.com/user-attachments/assets/c16c334a-34f6-47e2-801a-7a62aaef778c" />

## References

1. Presentation from @sharkinsspatial about the port https://developmentseed.org/lasrc_rust_presentation/
2. Validation notebook https://github.com/NASA-IMPACT/hls-application/blob/4489eba3ce76d17e716f197e46e921b2a90f23dd/notebooks/LaSRC_container_validation.ipynb