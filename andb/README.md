# ANDB and ADB

Saved SPARQL queries on the Linked Data version of the membership and apprentice
cards of the Algemene Nederlandse Diamantbewerkersbond (ANDB) and the Algemene
Diamantbewerkersbond van België (ADB), as they were kept on Druid, dataLegend's
triplestore. There are 39 public queries, 23 of which returned rows. Each is given
in its last version, with the result it returned on Druid in December 2026. The
data they query is in the DataverseNL deposit named under *Data*.

## Files

| File | Contents |
|---|---|
| `queries/*.rq` | The last version of each query, with Druid's description and settings as comments at the top, including the data story it was used in (`druid-story`). |
| `results/*.csv` | The result of each query on Druid, December 2026, for the 23 queries that returned rows. |
| `queries.csv` | One row per query: file, address on Druid, title, account, dataset, number of versions, dates, variables and default values, number of result rows, how the result was obtained, visualisation, description, story, note. |

## The queries

26 queries are by the ANDB project account (`andb`). The other 13 were saved by
individual users, most of them for the data stories listed in `queries.csv`. 30
run on `andb/ANDB-ADB-all` (the 2021 data model) and 9 on `andb/andb` (the 1.0
model). They were written between 2019-09-18 and 2026-12-13; earlier versions are
not included.

| File | Account | Dataset | Variables (default) | Rows |
|---|---|---|---|---:|
| `age.rq` | andb | ANDB-ADB-all |  | rejected |
| `apprentice-addresses.rq` | andb | ANDB-ADB-all | `factoryLabel` (`Ed. van Dam`) | 325 |
| `apprentice-count.rq` | andb | ANDB-ADB-all |  | 1 |
| `apprentices-1904.rq` | andb | ANDB-ADB-all | `input` (`brillantslijpen`), `year` (`1904`) | 38 |
| `brothers-sisters.rq` | andb | ANDB-ADB-all | `input` (`Gerritse`) | 2 |
| `conflicting-occupations.rq` | andb | ANDB-ADB-all |  | 579 |
| `dissimilar-examination-membership-dates.rq` | andb | ANDB-ADB-all |  | 815 |
| `loman-examiner-where-mapped.rq` | andb | ANDB-ADB-all |  | rejected |
| `male-and-female.rq` | andb | ANDB-ADB-all |  | rejected |
| `member-count-1.rq` | andb | ANDB-ADB-all |  | 1 |
| `Name-search.rq` | andb | ANDB-ADB-all | `name` (`andries gerritse`) | 4 |
| `occupational-activity-for-given-person-1.rq` | andb | ANDB-ADB-all | `lastName` (`Cohen`) | rejected |
| `occupational-activity-for-given-person.rq` | andb | andb | `lastName` (`Faanhof`), `occActivity` (`roosjesverstellen`) | 2 |
| `occupations-1.rq` | andb | ANDB-ADB-all | `year` (`1906`) | 10 |
| `occupations.rq` | andb | andb |  | 9 |
| `parents-1.rq` | andb | ANDB-ADB-all |  | 4 |
| `parents.rq` | andb | ANDB-ADB-all | `input` (`Gerritse`) | 3 |
| `people-place-of-birth.rq` | andb | ANDB-ADB-all |  | 10 |
| `Personen-en-lidmaatschap-zoeker.rq` | andb | ANDB-ADB-all | `naam` (empty), `nummer` (empty) | 0 |
| `place-names.rq` | andb | ANDB-ADB-all |  | 638 |
| `Siblingcount.rq` | andb | ANDB-ADB-all |  | 3 |
| `streets-histogram.rq` | andb | ANDB-ADB-all |  | 5872 |
| `student-occupations-1.rq` | andb | ANDB-ADB-all |  | 9 |
| `student-occupations.rq` | andb | ANDB-ADB-all |  | 9 |
| `union-names.rq` | andb | ANDB-ADB-all |  | rejected |
| `Workshops.rq` | andb | ANDB-ADB-all |  | 167 |
| `Query-2.rq` | BotterK | ANDB-ADB-all |  | rejected |
| `Query-6.rq` | BotterK | ANDB-ADB-all |  | 0 |
| `After-wwii.rq` | Janssen | andb |  | 0 |
| `ANDB-20.rq` | Janssen | andb |  | 0 |
| `interbellum.rq` | Janssen | andb |  | 0 |
| `over-the-years-line.rq` | Janssen | andb |  | 0 |
| `pre-wwII.rq` | Janssen | andb |  | 0 |
| `Unrest-before-WWII-1933-1940.rq` | Janssen | andb |  | 0 |
| `World-War-I-1914-1918.rq` | Janssen | andb |  | 0 |
| `ADNB-Gender-Distribution-over-Occupation.rq` | MutsaersB | ANDB-ADB-all |  | rejected |
| `Gender-division.rq` | Posthumus | ANDB-ADB-all |  | 3 |
| `migration.rq` | Posthumus | ANDB-ADB-all | `Name` (empty) | 6407 |
| `places-birth.rq` | Posthumus | ANDB-ADB-all |  | 50 |

"Rejected" means Druid refused to run the query; the reason is in the `note`
column of `queries.csv`. "0" means the query ran but returned no rows.

**How the results were obtained.** A query with variables was run through
Druid's saved-query runner, which fills in the default values but ignores the
query's own `LIMIT`. Every other query was run as its text was saved, so its
`LIMIT` holds. The `run_with` column says which.

On Druid a variable was filled in through a form. To run a query elsewhere,
replace the variable by a value yourself.

## Data

*ANDB and ADB membership and apprentice cards as Linked Data (RDF)*,
doi:10.34894/QKUIWF, in the ANDB collection on DataverseNL
(CC BY-SA 4.0). It holds the RDF of all three ANDB datasets on Druid:

| Dataset on Druid | Folder in the deposit |
|---|---|
| `andb/ANDB-ADB-all` (2021 model) | `andb-adb-all/` |
| `andb/andb` (1.0 model) | `andb-1.0/` |
| `andb/andb-adamlink` | `andb-adamlink/` |

The queries name no graph, so they work on the dataset's file loaded into any
SPARQL store, for example QLever. The data is not served live; its
`https://iisg.amsterdam/` IRIs are to be brought in line with the IISG URI
strategy first.

## Known issues

- Seven queries were rejected by Druid, five of them as syntactically invalid.
  `loman-examiner-where-mapped.rq` calls a `SERVICE` on AdamNet's dataset on Druid
  (`adamnet/all`), which Druid's federation could not reach. For
  `occupational-activity-for-given-person-1.rq` Druid answered that it found no
  Virtuoso service to run the query on.
- The seven queries by `Janssen` on `andb/andb` and `Query-6.rq` returned no rows;
  why was not investigated.
- `Personen-en-lidmaatschap-zoeker.rq` is the search form of the story
  *ANDB-personenzoeker*; with its empty defaults it returns nothing.
- The Druid addresses in the files stop working when Druid's TriplyDB instance
  ends on 2026-12-31.
