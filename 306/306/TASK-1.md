# Where Work Pays

## Focus

**Geographic Divide and Industry Spotlight.** Where did higher-paying industries and occupations concentrate their jobs in 2024? Use QCEW to compare private industry pay, employment, and workplace size across counties. Use OEWS to compare pay and specialization in San Jose, Detroit, Las Vegas, and Washington, DC, and to benchmark metro occupational pay against the U.S. QCEW classifies employers by industry and OEWS classifies jobs by occupation, so these are complementary views of local labor markets.

## Research questions

1. How did weekly pay, employment, and average workplace size vary by region across the selected private industries?
2. Which industries had the largest gap between median county weekly pay and employment-weighted weekly pay, and how close were the county-based estimates to the published U.S. benchmarks?
3. How did each selected metro specialize in computer and mathematical, business and financial, and healthcare occupations, and how did metro median pay for those occupations compare with the U.S. median?
4. Among counties reporting both industries, did weekly wages differ between Information and Retail Trade?
5. Across reporting counties, how were industry and average workplace size associated with weekly pay?

## Data acquisition

From the repository root, run these commands after installing the R packages listed in the course brief.

```text
cd 306/306
Rscript fetch_bls_data.R
```

- `data/bls_qcew_county.csv` contains 2024 county employment, establishments, and wages. Finance and Insurance (NAICS 52) and Professional, Scientific, and Technical Services (54) extend the starter sectors. Information (51), Retail Trade (44–45), and Health Care and Social Assistance (62) provide comparison groups.
- `data/bls_qcew_national.csv` contains the published 2024 U.S. totals (`US000`) for the same QCEW selections and ownership categories. These rows are kept separate from the county observations.
- `data/bls_oews_msa.csv` contains May 2024 metro occupation employment, location quotients, and wage percentiles.
- `data/bls_oews_national.csv` contains comparable May 2024 national occupation wage estimates.

The optional `--include-timeseries` argument downloads the starter's 2015–2025 monthly series.
