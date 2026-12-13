# Paramaribo ward register of 1846

The eleven public SPARQL queries on `vanoortt/Paramaribo-wijkregister-1846` on
Druid, dataLegend's triplestore, by Thunnis van Oort, who also converted the
data to RDF. Each is given in its last version, with the result it returned on
Druid in December 2026 where it ran. Seven more queries on the dataset were
visible to Druid users only, and are left out.

Several of these queries make up the data story *Paramaribo wijkregister 1846*,
kept as a PDF at https://stories.datalegend.net/#vanoortt--Paramaribo-wijkregister-1846.

## Files

| File | Contents |
|---|---|
| `queries/*.rq` | The last version of each query, with Druid's description and settings as comments at the top. |
| `results/*.csv` | The result of each query that ran on Druid, December 2026. |
| `queries.csv` | One row per query: file, address on Druid, title, number of versions, dates, number of result rows, visualisation, and the status and error message of the December 2026 run. |

## The queries

| File | Rows | Status, December 2026 |
|---|---:|---|
| `heads-of-households-by-skin-color-and-sex.rq` | 3 | ran |
| `sex-free-persons.rq` | 3 | ran |
| `description-of-entities-in-the-dataset.rq` | 36 | ran |
| `amount-of-slaves-per-household.rq` | 959 | ran |
| `map.rq` | 1,399 | ran (a map on Druid) |
| `free-inhabitants-by-ethnicity-per-district.rq` | | error: `?color` is bound twice |
| `enslaved-persons-per-district.rq` | | error: `?enslaved` is bound twice |
| `listed-occupations-of-free-females.rq` | | error: it calls the SPARQL service of `HistoryOfWork/historyOfWork-all-latest` on Druid, which no longer ran |
| `count-of-types.rq` | | error: its `FROM` clauses name graph versions of 2022-09-21 that are not in the data |
| `map-slave-forces-of-over-20-persons.rq` | | not run |
| `nr-of-enslaved-per-district.rq` | | not run |

The two queries that were not run are not part of the story.

## Data

*Paramaribo ward register of 1846*, by Thunnis van Oort and Philip Dikland,
doi:10.34894/MWPM55 (DataverseNL, HDSC collection). Its file
`Paramaribo-wijkregister-1846.trig.gz` holds the RDF that was on Druid: the
same 20 named graphs and 166,260 triples (compared on 2026-12-13). Load it into
any SPARQL store that reads TriG, keeping the graph names, since several
queries name graphs.

The values differ from Druid's copy in notation only. The deposit types 7,719
household labels such as `"Household 161"` as `xsd:integer`, which they are
not; Druid stored them as plain strings. A query that compares these labels as
strings may need `str()` on the deposit's data.

The data has no `https://iisg.amsterdam/` IRIs, so it is not loaded into LDMax.
