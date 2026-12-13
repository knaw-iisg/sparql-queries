# Lippe brick-makers project

Five saved SPARQL queries on the Linked Data version of the Lippe brick-makers
project, as they were kept on Druid, dataLegend's triplestore, by the IISG
account. Each is given in its last version, with the result it returned on
Druid in December 2026. The queries are probably by Liliana Melgar-Estrada,
who also wrote the conversion scripts. The data they query is in the three
DataverseNL datasets listed under *Data*.

## Files

| File | Contents |
|---|---|
| `queries/*.rq` | The last version of each query, with Druid's description and settings as comments at the top. |
| `results/*.csv` | The result of each query on Druid, December 2026, with the default value of its variable. |
| `queries.csv` | One row per query: file, address on Druid, title, number of versions, dates, variable and default value, number of result rows, visualisation, description. |

## The queries

| File | What it does | Variable (default) | Rows |
|---|---|---|---:|
| `lippe-database-person.rq` | Finds work events by person name, searching first names and surnames in either order | `searchName` (`Sieckmann`) | 45 |
| `lippe-database-fabrik.rq` | Finds work events by brickworks (`Fabrik`) | `Fabrik` (`Wumkens`) | 513 |
| `lippe-database-file-id.rq` | Meant to find the work events on one page scan | `file` (a scan's IRI) | 0 |
| `lippe-archival-transcriptions.rq` | Finds words in the transcriptions of the archival pages, with a link to the scan in the IISG viewer | `search` (`Baumeister`) | 7 |
| `lippe-sample-geo.rq` | Lists the geocoded places of the sample, with World Historical Gazetteer links; shown as a map on Druid | `placeName` (empty) | 17 |

On Druid a variable was filled in through a form, and the query text was run
with that value in place of the variable. To run a query elsewhere, replace the
variable by a value yourself.

The queries were written between 2023-09-13 and 2024-05-13; `queries.csv`
gives the dates and the number of versions of each. Earlier versions are not
included.

## Data

The queries ran on `IISG/lippe-brickmakers-project-lod` on Druid, which held
three named graphs. The same RDF is in the Lippe brick-makers project
collection on DataverseNL, https://dataverse.nl/dataverse/lippe (compared triple by triple on 2026-12-13):

| Graph on Druid | Deposit |
|---|---|
| `lippe_brickmakers_database_as_lod` | *Lippe brick-makers: database*, doi:10.34894/8GW2MY |
| `lippe-archival-pages-transcriptions_as_lod` | *Lippe brickmakers: archival pages transcriptions*, doi:10.34894/7QDO32 |
| `lippe_brickmakers_database_with_geodata_sample_as_lod` | *Lippe brick-makers database: sample with geodata*, doi:10.34894/AEVPCL |

The only difference: in the sample, Druid wrote the 17 coordinates as
`MultiPoint ((x y))` where the deposit has `MULTIPOINT (x y)`; the coordinates
are the same.

Four queries do not name a graph and work on the three files loaded together
into any SPARQL store. `lippe-sample-geo.rq` reads from the graph
`https://druid.datalegend.net/IISG/lippe-brickmakers-project-lod/graphs/lippe_brickmakers_database_with_geodata_sample_as_lod`:
load the sample under that name, or remove the `GRAPH` clause. The RDF files in the deposits are Turtle,
although their names end in `.nt`.

The data is also to be loaded into LDMax, under the IISG organisation, so that its
`https://iisg.amsterdam/vocab/data/lippe/` IRIs keep resolving.

## Known issues

- `lippe-database-file-id.rq` returns no rows with its default value. Its
  variable `?file` is also the subject of the query's only triple pattern, so
  the value is probably put where the data has an IRI.
- The description of `lippe-database-fabrik.rq` on Druid says it searches names;
  the query itself searches the `Fabrik` column.
- The descriptions link the data by their old handles (hdl:10622/ZKS9BA,
  1RNBFT, MPOWES); these resolve to the DOIs above.
- The Druid addresses in the files stop working when Druid's TriplyDB instance
  ends on 2026-12-31.
