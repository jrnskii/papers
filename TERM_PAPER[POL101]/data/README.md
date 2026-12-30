## Data for the paper

- The paper downloads the World Bank indicators for fuel exports
  (`TX.VAL.FUEL.ZS.UN`) and education expenditure (`SE.XPD.TOTL.GB.ZS`) on
  first render and caches them here as Parquet files. `wb_economies.csv` is
  used to exclude aggregate entries.
- Before rendering, download V-Dem's Country-Year Core v16 data. Place
  `V-Dem-CY-Core-v16_csv.zip` in this directory, or extract
  `V-Dem-CY-Core-v16.csv` here. The paper accepts either file.
