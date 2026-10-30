The HLS project has a number of datasets that we use for understanding and validating changes to the HLS atmospheric correction algorithm components within the pipeline. We can distinguish between two types of validation testing:

1. Absolute accuracy against a "truth" reference
    - Goal: compare LaSRC performance against estimated atmospheric parameters or surface reflectance from something we can consider as the "truth"
    - Example: the ACIX-II intercomparison exercise ([Doxani et al, 2023](https://doi.org/10.1016/j.rse.2022.113412)) compared LaSRC against estimates from AERONET sites
2. Relative accuracy against a baseline of performance
    - Goal: compare LaSRC performance from one version against another to evaluate changes in the algorithm, the implementation (code), or the input ancillary data.
    - Example: relative comparison testing in the C-to-Rust port for [Landsat](https://github.com/NASA-IMPACT/espa-surface-reflectance/pull/24) and [Sentinel-2](https://github.com/NASA-IMPACT/espa-surface-reflectance/pull/27)

# Relative Comparison Testing

Relative comparison testing is used to understand if changes to LaSRC implementation details (e.g., code optimizations or input ancillary data) have an impact on the results. For this section, we use the following terms:

- "Baseline" refers to the version of LaSRC prior to the changes
- "Target" refers to the version of LaSRC with changes applied

## Methodology

Using one of the [Datasets](#Datasets) mentioned below, we generate LaSRC product outputs for all granules using the "Baseline" and the "Target" versions of the algorithm.

We always assess the output imagery from both versions by comparing each pixel from both versions and comparing the overall granule level statistics. We compute the difference in the images per spectral band (`(baseline - target)`) and analyze the changes in a few ways:

- Per granule:
    - Histogram plots of per-pixel differences help us understand the overall trends
    - Images showing the per-pixel differences can help us identify patterns based on sun/sensor geometry, elevation, land cover, or other factors
- Across granules:
    - Boxplots help us understand the mean difference across all granule samples per spectral band
    - One to one plots help us identify the number of granules that have "passed" or "failed" validation (see "Acceptance Criteria" below)

These analyses have been developed by @trangthuyvo0109 and are developed in the [hls-application](https://github.com/NASA-IMPACT/hls-application/blob/lasrc_validation/notebooks/LaSRC_container_validation.ipynb) repository.

Depending on the change, we might also compare the computational performance (peak memory consumption, average CPU utilization, and overall runtime) between versions. The HLS product is an operational product produced for the entire globe, so understanding the runtime requirements and cost implications is very important.

## Acceptance Criteria

The HLS product uses a x10,000 scale factor for its outputs, which means that we have a fundamental precision limit of 0.01% surface reflectance. We cannot represent differences in estimates that are smaller than this value due to the output format scaling factor. Additionally, the input data sources themselves are quantized to some bit precision (e.g., Landsat-8 is 12-bits).

As such, if we want to assert that some code implementation or ancillary data change has no discernible impact on the results we expect that results be less than 1 DN in the x10,000 outputs, or less than 0.01% surface reflectance.

# Datasets

## Belmanip2

### Methods

Created by Qiang Zhou ([@zhouqiang06](https://github.com/zhouqiang06)) on June 16, 2026:

>The BELMANIP2 site network provides a globally representative benchmark dataset for evaluating and intercomparing satellite atmospheric correction algorithms across diverse geographic and land-cover conditions. Because BELMANIP2 leverages coregistered AERONET aerosol and water vapor observations, it was also used for evaluating surface reflectance retrieval algorithms, such as LaSRC and Sen2Cor, across extreme aerosol loads, varied background brightness, and diverse biome types. To extract matching HLS data, I first identified tiles overlapping the BELMANIP2 sites. I then filtered for granules with >50% spatial coverage and <30% cloud cover across the sample tiles for January and July. From these compliant subsets, I randomly selected one granule per tile for each month.

* [Belmanip2_HLS_sample_Jul_L1.csv](https://github.com/user-attachments/files/32927494/Belmanip2_HLS_sample_Jul_L1.csv)
* [Belmanip2_HLS_sample_Jan_L1.csv](https://github.com/user-attachments/files/32927495/Belmanip2_HLS_sample_Jan_L1.csv)

>[!NOTE]
>The Sentinel-2 L1C granules in this sample will be copied to a public (request payer) bucket to facilitate reuse and intercomparison by the HLS production team and collaborators.

### Use Cases

This dataset was used for the port of LaSRC from C to Rust involved in the following PRs:

- https://github.com/NASA-IMPACT/espa-surface-reflectance/pull/24
- https://github.com/NASA-IMPACT/espa-surface-reflectance/pull/27
