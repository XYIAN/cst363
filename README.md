# cst363

Student coursework for **CST 363, Database Systems in Java**, CSUMB, **Fall 2020**. It is a series of Java homeworks (hw1 to hw9), SQL homeworks and an exam script run against the H2 database, and a vendored copy of H2 itself.

**Status: frozen, not maintained.** Commits run from 2020-08-24 to 2020-11-17. Nothing here was updated for later Java or H2 versions, and no source, SQL or data files were changed when this README was written.

## Contents

| Path | What it is |
| --- | --- |
| `hw1/` | Eclipse Java project: `InstTable` / `InstTuple`, an in-memory table of instructor tuples with insert and lookup by id, plus a JUnit test. |
| `hw2/` | Eclipse Java project extending the same table with query classes (`Query`, `SelectQuery`) and conditions (`AndCondition`, `OrCondition`, `EqNumCondition`, `EqStringCondition`). Includes an Eclipse `.metadata` folder. |
| `hw3/`, `hw4/` | Eclipse Java projects with a generic `Table` / `Schema` / `Tuple` model, typed fields (`IntField`, `VarcharField`), conditions and `SelectQuery`, with `TableTest`. |
| `hw5/` | The same `table` package again, with a second nested copy of the project in `hw5/cst363_hw5/` (including compiled `.class` files). |
| `hw6/` | The `table` package plus a `Bitmap` class and `BitmapTest`; also holds `cst363_hw5.zip`. |
| `hw7/` | Not a table project: `JdbcDemo.java` (JDBC against an H2 file database) and `AuditGradeTrigger.java` (an H2 `Trigger` implementation). One stray file is named `dw.AudidGradeTrigger.java`. |
| `hw8/` | The `table` package with block-based storage: `Block`, `Bitmap`, `StringUtils`, with `BitmapTest`. |
| `hw9_group/` | Group homework: a `disk_store` package (`BlockedFile`, `BlockBuffer`, `HeapDB`, `OrdIndex`, `HashIndex`, `Record`, field and type classes) with JUnit tests. `HashIndex` is still a skeleton that throws `UnsupportedOperationException`, and some interface files look like they came with the assignment. |
| `hw2.sql`, `hw3.sql`, `hw4.sql`, `hw6.sql`, `hw7.sql` | SQL homework scripts (questions as comments, answers written below them). `hw2.sql` and `hw3.sql` query the 1994 census data, `hw4.sql` and `hw6.sql` the campaign-contribution data, and `hw7.sql` the normalized campaign data. There are no `.sql` files for hw1, hw5, hw8 or hw9. |
| `exam1.sql` | Exam 1 questions with SQL answers, using a student / course / enrollment schema. |
| `h2/src/` | Top-level `table` and `test` sources (`InstTable`, queries, conditions, `InstTableTest`); this is course code, not part of H2. |
| `filler/` | SQL data and schema dumps used by the assignments (census, campaign, courses, exam1 data). The `courses-*` and `exam1_schema_data` files and the datasets were provided with the course. Marked vendored. |
| `h/h2/` and `h2/h2/` | Two copies of the H2 1.4.200 database distribution (source, docs, scripts, `bin/h2-1.4.200.jar`). Third-party, not my code. Marked vendored. `h/h2/bin/` also holds copies of a few data dumps and `AuditGradeTrigger.java`. |
| `java bit operations.PNG`, `mask to set  bit.PNG` | Screenshots of bit-operation notes. |

## H2 and its license

`h/h2/` and `h2/h2/` are copies of [H2](https://h2database.com) 1.4.200. H2 is dual-licensed under the Mozilla Public License 2.0 and the Eclipse Public License 1.0; the license text is included in the copies at `h/h2/docs/html/license.html` and `h2/h2/docs/html/license.html`, and the upstream page is the [H2 license page](https://h2database.com/html/license.html). Both copies are marked `linguist-vendored` in `.gitattributes` so GitHub's language statistics do not count H2's Java and HTML as mine.

## Running the SQL

You need Java.

```sh
java -jar h2/h2/bin/h2-1.4.200.jar
```

This starts the H2 console (a local web page). Create or connect to an embedded database, then run the homework script. The scripts begin with `runscript from '...'` lines that load a file from `filler/` by relative path (for example `1994-census-summary.sql`), so start the console from a directory where those files can be found, or edit the path in a copy of the script. For the `courses-*` data, load `courses-ddl.sql` first. I have not walked through every homework script; I only confirmed that the H2 jar runs and that `courses-small.sql` expects the tables from `courses-ddl.sql` to exist.

The Java homeworks are Eclipse projects (`.project`, `.classpath`) written for 2020-era Java; open them in Eclipse as existing projects. `hw7` needs the H2 jar on its classpath.
