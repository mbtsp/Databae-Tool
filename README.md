## The latest version[2026.6.0](https://plugins.jetbrains.com/plugin/19161-database-tool)
**Databee** is a database client that lives in your IDE: browse your schemas, write SQL the editor understands, run it, and edit the results in place. Works in IntelliJ IDEA and other IntelliJ-based IDEs.

**Databases:** MySQL, MariaDB, TiDB, and OceanBase (MySQL mode); PostgreSQL, CockroachDB, and YugabyteDB; Oracle, Microsoft SQL Server, SQLite, DuckDB, and ClickHouse; MongoDB; Redis and Valkey.

**SQL editor** — every dialect has its own parser, so the editor reads what you wrote instead of guessing:

-   Completion of tables, columns, aliases and CTEs from the schema you are connected to
-   Table and column names the connected data source does not have are marked in the editor, plus an inspection for checking a whole directory at once
-   `DELETE` / `UPDATE` without a `WHERE` is flagged while you type; `TRUNCATE` and `DROP` are confirmed before they run
-   Formatting, code folding, comment/uncomment, live templates, Oracle PL/SQL packages (`.pkb` / `.pks`)
-   SQL inside Java, Kotlin and XML string literals gets the same highlighting and completion. A MyBatis mapper `<select>`, `<insert>`, `<update>` or `<delete>` is one statement even when `<if>` / `<where>` split the text
-   Ctrl+Enter runs the statement under the caret, and every top-level statement has a run icon in the gutter. From a mapper or a Java / Kotlin string, a dialog asks for the connection, schema and `#{}` / `${}` / `?` values; `<if>` / `<foreach>` / `<include>` follow MyBatis BoundSql
-   SQL in code knows which data source it is for: the run dialog's last choice, a project default in Settings → Tools → Databee → SQL in Code, or the one data source your Spring `application.yml` / `.properties` points at. The dialect follows that data source
-   JPA (`@Table`, `@Column`, `@JoinColumn`...) and MyBatis-Plus (`@TableName`, `@TableId`, `@TableField`) names Ctrl+B to the table or column in the tree. Names the data source does not have can be marked too (off by default, since `ddl-auto` creates tables later)
-   The dialect is a project setting and can be overridden per file

**Data**

-   Browse databases, schemas, tables, views, columns and indexes
-   Edit result-grid cells, insert and delete rows, then submit the DML; paging, sorting and filtering included
-   Create / alter / rename / drop / truncate, with the SQL shown before it is applied
-   Export Data... on the tree writes tables or a schema to CSV, TSV, JSON, Excel or a SQL script (CREATE TABLE, indexes, foreign keys and views). Export All Rows... from the result tab writes the full result without the page limit. A query or a table can still be exported as `INSERT` / `UPDATE`; import CSV
-   Run SQL Script... runs a `.sql` file one statement at a time (MySQL `DELIMITER`, SQL Server `GO`, Oracle `/`, PostgreSQL `$$`)
-   Back Up / Restore for MySQL, MariaDB and PostgreSQL call `mysqldump` / `mysql` / `pg_dump` / `psql` / `pg_restore`, including through SSH. Back Up can write `.sql.gz`; Restore lists recent files and decompresses `.sql.gz` automatically. Passwords never go on the command line

**Connections**

-   JDBC drivers download from Maven in one click, or point at your own jars
-   SSH tunnels, SSL with custom CA and client certificates
-   Passwords live in the IDE password safe, never in the project files

**MCP** (IDE 2025.2+): `dbtool_*` tools for connections, metadata, query and execute, export/import and drivers — enable them in Settings → Tools → MCP Server. Passwords are never returned.

How to use: open the Databee window → add a data source → open a SQL file → pick the connection → Ctrl+Enter.

[GitHub](https://github.com/mbtsp/Databae-Tool) · [Issues](https://github.com/mbtsp/Databae-Tool/issues)

demo:
 ![分页](https://user-images.githubusercontent.com/31949635/179384725-3de56feb-0d99-4a9f-a649-14ff9e59f4da.gif)
 ![dropAndDrag](https://user-images.githubusercontent.com/31949635/233034183-83c65d76-9463-4270-902d-e586d13dcc4c.gif)

