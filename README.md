# European Fuel Price Open Data and API

Euro Litre publishes European fuel prices as open data and a free, keyless API.

- Homepage: https://eurolitre.eu/
- Open data: https://eurolitre.eu/open-data/
- OpenAPI 3.1 specification: https://eurolitre.eu/open-data/openapi.json (also `openapi.json` in this repository)
- Current prices CSV: https://eurolitre.eu/wp-json/eurolitre/v1/prices.csv
- Dataset snapshot in this repository: `fuel-tax-wedge-2026-12-14.csv`
- Zenodo DOI: https://doi.org/10.5281/zenodo.25306228
- Kaggle: https://www.kaggle.com/datasets/eurolitre/european-fuel-price-open-data-and-api
- Hugging Face: https://huggingface.co/datasets/eurolitre/eurolitre-open-data
- Postman: https://www.postman.com/eurolitre-4364784/euro-litre/overview

## Dataset

Current snapshot: EU Weekly Oil Bulletin dated 2026-12-14, updated 16 Dec 2026. It covers 27 EU countries plus the EU average, with petrol (Euro-super 95), diesel and LPG where published, previous-week prices, weekly change and the tax split (excise duty, VAT and other indirect taxes). Weekly history since 2005, tax components and station summaries are available from the API.

Keywords: fuel prices, Europe, petrol, diesel, API, open data.

## API

Base URL: `https://eurolitre.eu/wp-json/eurolitre/v1`

All endpoints are public, read-only GET requests. No API key is required.

| Endpoint | Returns |
| --- | --- |
| `GET /prices` | Current bulletin prices with tax split (`country`, `fuel`) |
| `GET /prices.csv` | Current prices as CSV |
| `GET /history` | Weekly history since 2005 (`country`, `fuel`, `from`, `to`, `limit`, `offset`) |
| `GET /history.csv` | Weekly history as CSV |
| `GET /tax` | Tax components by country and fuel |
| `GET /stations/summary` | Country-level station summary |

## Citation

Euro Litre, "European Fuel Price Open Data and API", EU Weekly Oil Bulletin dated 2026-12-14, https://eurolitre.eu/open-data/ (accessed 2026-12-16). DOI: 10.5281/zenodo.25306228. See `CITATION.cff`.

## License and credit

Licensed under the Creative Commons Attribution 4.0 International license (CC BY 4.0): https://creativecommons.org/licenses/by/4.0/ — see `LICENSE`.

Credit: Euro Litre (eurolitre.eu), based on European Commission EU Weekly Oil Bulletin data.
