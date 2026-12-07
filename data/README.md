# Dataset

Source: [Open Power System Data — Time series](https://data.open-power-system-data.org/time_series/).

Download the hourly single-index CSV named `time_series_60min_singleindex.csv` from the source. Use the historical release matching the recorded notebook (50,401 source rows, with one missing target and 50,400 usable hourly observations from 2015-01-01 00:00 UTC through 2020-09-30 23:00 UTC).

Required columns:

- `utc_timestamp`: observation time in UTC.
- `DE_load_actual_entsoe_transparency`: aggregated German electricity load in MW.

Place the CSV in the repository root next to `AISE4010_Project_Group04.ipynb` (not in this documentation folder), or upload the CSV when prompted in Google Colab. The notebook reads these two columns and drops rows with missing target values.

The raw data file is not included because of its size. Obtain it directly from OPSD and follow the source's applicable data terms.
