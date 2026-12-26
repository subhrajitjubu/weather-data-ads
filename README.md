# weather-data-ads

ECMWF ADS/CAMS air-quality (and shared surface) preprocess output for the
heatmap viewer at https://subhrajitjubu.github.io/srcc/geoheatmap.html and
https://subhrajitjubu.github.io/srcc/geomap_multiple.html.

One workflow (`ads.yml`) schedules both runs from one notebook
(`srcc/plott.ipynb`), selected by `ADS_CYCLE`:
- cycle `00`: same-day 00:00 run, north edge 60 (cron 18:00 UTC)
- cycle `12`: previous-day 12:00 run, north edge 50 (cron 00:00 UTC)

Manual runs accept a `cycle` input. The `CDSAPI_KEY` secret is required.
The original notebooks (`srcc/plott_00.ipynb`, `srcc/plott_12.ipynb`) are
kept unchanged as references; they are not run by any workflow.

Data is served from this public repo via
`https://raw.githubusercontent.com/subhrajitjubu/weather-data-ads/main/srcc/`.
