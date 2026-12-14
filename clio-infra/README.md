# Clio Infra

The eleven saved SPARQL queries on `dataLegend/Clio-Infra` on Druid,
dataLegend's triplestore, each in its last version. They were written in the
dataLegend account between 2019-03-12 and 2020-03-06: GDP per country in 1800,
1900 and 2010, GDP growth, GDP on a map, observations and years per dataset,
and ISO3 codes of the countries.

## Files

| File | Contents |
|---|---|
| `queries/*.rq` | The last version of each query, with Druid's description and settings as comments at the top. |
| `results/iisg-country-iso3.csv` | The only saved result (246 rows). |
| `queries.csv` | One row per query: file, address on Druid, title, number of versions, dates, number of result rows, visualisation, whether it uses CShapes, description. |

Only one result was saved: the export of December 2026 got nothing back for
the others, probably because no Virtuoso service ran for this dataset then,
so the queries went to Druid's default engine. To get their results, load the data into a SPARQL store
and run the `.rq` files there.

## Data

*Clio Infra as Linked Data (RDF, 2018 conversion)*, doi:10.34894/J6KKSW
(https://doi.org/10.34894/J6KKSW), in the Clio Infra collection on DataverseNL
(https://dataverse.nl/dataverse/clioinfra), next to the 73 source datasets. The queries name no graph, so they work on the
deposit's file loaded into any SPARQL store.

Two queries, `countries-datasets-obs.rq` and `gdp-on-map.rq`, also use
CShapes, historical state borders and capitals by Nils B. Weidmann, which was
loaded with Clio Infra on Druid. Because of its licence (CC BY-NC-SA 4.0) it
is deposited separately, in the same collection: *CShapes as Linked Data
(RDF): state borders and capitals, 1946-2016*, doi:10.34894/ICPLZG
(https://doi.org/10.34894/ICPLZG). To run these two queries, load both
deposits. The current CShapes version is at https://icr.ethz.ch/data/cshapes/.

The data has `https://iisg.amsterdam/clio/` IRIs, and is to be loaded into
LDMax, under the IISG organisation, so that they keep resolving.
