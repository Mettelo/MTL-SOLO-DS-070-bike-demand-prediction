# Data acquisition — MTL-SOLO-DS-070

**Start with [Download and access guide](DOWNLOAD_GUIDE.md).** It contains direct/alternative source links and the data readiness gate.


1. **[UCI Bike Sharing dataset](https://archive.ics.uci.edu/dataset/275/bike-sharing-dataset)** — Select Download and extract hour.csv and Readme.txt; use hourly file only, not day.csv. Dataset describes Capital Bikeshare 2011–2012.
   - Rights: CC BY 4.0; credit Hadi Fanaee-T, DOI 10.24432/C5W894.

## Data grain and expected fields
dteday, hr, cnt target; workingday, holiday, weekday, season, month; past cnt only when available at forecast issue; casual and registered components sum to target and must be excluded; check missing hours.

UCI Bike Sharing hour.csv, 2011–2012, chronological 60/20/20 split by timestamp; target total rentals cnt at an hour; forecast one hour ahead using calendar known in advance plus past rentals only; optional observed weather as explicitly retrospective scenario, not core forecast.

## Capture provenance
Save local original files without altering them. Record exact downloaded URL, date, edition, SHA-256 (e.g. `sha256sum filename` or Windows `Get-FileHash filename -Algorithm SHA256`), size, record count, licence, attribution and observed column mapping in [manifest](metadata/SOURCE_MANIFEST.md). No raw data bundled with this challenge; provider-listed download navigation has been checked but binaries/schema not executed. Prefer links and acquisition instructions over redistributing third-party records. If any source terms or version differ, document and resolve before publishing.

See [first steps](../project/GETTING_STARTED.md).


### Direct access and exact file selection

- **[UCI Bike Sharing ZIP](https://archive.ics.uci.edu/static/public/275/bike%2Bsharing%2Bdataset.zip)** — Extract hour.csv and Readme.txt; ignore day.csv.

The direct file URLs above are publisher-listed links; some binary endpoints cannot be opened by the review crawler. If a link changes or a download fails, use the original publisher landing page and the indicated release/file name (do not silently substitute a different vintage). Record actual download, hash and licence. For interactive geographic downloads use the named catalogue or exact title; no raw data is bundled.
