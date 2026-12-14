# SPARQL queries on IISG and dataLegend Linked Data

Saved SPARQL queries on datasets that were served on Druid, the triplestore of
dataLegend and the International Institute of Social History (IISG), at
druid.datalegend.net. That TriplyDB instance ended on 2026-12-31, when Druid
moved to LDMax. The queries were exported before then, and are kept here with
the result each returned in December 2026.

The data itself is archived on DataverseNL, and datasets with
`https://iisg.amsterdam/` IRIs are also loaded into LDMax, under the IISG
organisation. Each folder's README names where its data is.

Queries on dataLegend datasets from early CLARIAH work that did not belong to
IISG, such as the Amsterdam Time Machine pilot, are in
https://github.com/CLARIAH/datalegend-sparql-queries.

Queries that belong to a data story are kept with that story instead, in the
`datalegend-<name>` repositories of the CLARIAH organisation, for example
https://github.com/CLARIAH/datalegend-strikes, or in
https://github.com/CLARIAH/datalegend-stories. The stories themselves are at
https://stories.datalegend.net.

## Folders

One folder per dataset:

| Folder | Dataset on Druid | Queries |
|---|---|---:|
| [`cedar-s/`](cedar-s/) | dataLegend/CEDAR-S | 1 |
| [`clio-infra/`](clio-infra/) | dataLegend/Clio-Infra | 11 |
| [`lippe-brickmakers/`](lippe-brickmakers/) | IISG/lippe-brickmakers-project-lod | 5 |
| [`paramaribo-wijkregister-1846/`](paramaribo-wijkregister-1846/) | vanoortt/Paramaribo-wijkregister-1846 | 11 |

Each folder holds:

- `queries/*.rq`: the last version of each query, with Druid's description and
  settings as comments at the top;
- `results/*.csv`: the result of each query on Druid, December 2026;
- `queries.csv`: one row per query, with its old address on Druid, dates,
  number of versions, variable and default value, and number of result rows;
- `README.md`: what the queries do, where the data is, and known issues.

Only public queries on public datasets are included.

## Running a query

On Druid, a query's variable was filled in through a form. To run a query
elsewhere, replace the variable by a value, and load the data from the
DataverseNL deposit named in the folder's README into any SPARQL store (for
example QLever), or use LDMax where the data is loaded there.

## Licence

CC BY-SA 4.0, as the archived Druid data. See `LICENSE`.
