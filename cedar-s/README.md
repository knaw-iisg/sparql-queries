# CEDAR-S: harmonised Dutch population censuses 1859-1920

The one saved SPARQL query on `dataLegend/CEDAR-S` on Druid, dataLegend's
triplestore, in its last version (2 of 2, 2025-11-05), with the result it
returned on Druid in December 2026.

## Files

| File | Contents |
|---|---|
| `queries/total-population-inhabited-houses.rq` | The query, with Druid's description and settings as comments at the top. |
| `results/total-population-inhabited-houses.csv` | Its result on Druid, December 2026: 7,433 rows. |
| `queries.csv` | The query's old address on Druid, dates, number of versions and result rows. |

## The query

`total-population-inhabited-houses.rq` gives the number of inhabited houses
(`cedar:house-BewoondeHuizen`) per municipality and census year, 1859-1920,
summing the observations that are not totals. Its description on Druid names
Ashkan Ashkpour's example queries as its source:
https://gist.github.com/AshkanA/e12202bbe5d145909429. It has no variable.

## Data

*Harmonized Results for the Populations Census of 1859-1920 as Linked Data
(RDF, CEDAR-S)*, doi:10.34894/EAPWYU (DataverseNL, CEDAR collection), the RDF
that was on Druid. The deposit also contains this query and its result. The
query names no graph, so it works on the deposit's file loaded into any SPARQL
store.

The data has no `https://iisg.amsterdam/` IRIs, so it is not loaded into LDMax.
