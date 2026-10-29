The HLS project has a number of datasets that we use for understanding and validating changes to the HLS production pipeline or algorithm components within the pipeline.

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