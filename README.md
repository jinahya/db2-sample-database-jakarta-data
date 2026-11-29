# db2-sample-database-jakarta-data

Jakarta Data repositories over the Jakarta Persistence mappings of
[`db2-sample-database-persistence`](https://github.com/jinahya/db2-sample-database-persistence), which maps the IBM Db2
`SAMPLE` database.

A scaffold so far: the build, on the Jakarta EE BOM and Hibernate's platform BOM through
[`jakarta-persistence-applied-book-data-projects`](https://github.com/jinahya/jakarta-persistence-applied-book-data-projects), with
no entity or repository yet. As in the sibling `postgresql-demodb-jakarta-data`, upstream publishes mapped
superclasses and converters, not entities, so the entities are to be this project's own, extending those
superclasses, and `hibernate-processor` is to implement the `@Repository` interfaces.

## Building

The parent is `../pom.xml`, the `pom.xml` of `jakarta-persistence-applied-book-data-projects`. Upstream is a local
SNAPSHOT, of `jakarta-persistence-applied-book-projects`; install it first:

```shell
(cd <jakarta-persistence-applied-book-projects>/db2-sample-database-persistence && ./mvnw -DskipTests install)
./_mvn_test.sh                # unit tests, no database
./_mvn_verify.sh              # and the integration tests, against Db2 at localhost:50000/SAMPLE
./_mvn_verify_notests.sh      # the whole lifecycle, the tests compiled but not run
```

Both halves compile at release 25. Bring the database up with `docker compose up -d` in
`../../projects/db2-sample-database-persistence` before `./_mvn_verify.sh`.

## License

[Apache License 2.0](LICENSE)

