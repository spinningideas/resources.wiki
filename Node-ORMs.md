Below is a comparison of the major ORMs (Object Relational Mappers) available in the node js ecosystem and pointers to example POCs of their use and discussion on the trade-offs on each.

# Comparisons

- https://npmcompare.com/compare/knex,prisma,sequelize,typeorm

---

# Sequelize

- https://sequelize.org/

Sequelize is a modern TypeScript and Node.js ORM for Oracle, Postgres, MySQL, MariaDB, SQLite and SQL Server, and more. Featuring solid transaction support, relations, eager and lazy loading, read replication and more.

## Repository Support

As of 12/2022 sequelize itself does not contain a repository but community work is emerging such a thing.

### Community Repos

- 

## Migrations Support

- https://gist.github.com/manuelbieh/ae3b028286db10770c81

- https://stackoverflow.com/questions/27835801/how-to-auto-generate-migrations-with-sequelize-cli-from-sequelize-models

- https://gist.github.com/jsumners/e6b5d0a699f16ba980a3

## Pagination

Has support for skip and limit and can page data.

## Model Management

- https://github.com/sequelize/sequelize-auto

### POCs

- https://github.com/spinningideas/sequelize-ts-poc
- https://github.com/spinningideas/sequelize

---

# Prisma

- https://www.prisma.io/

Next-generation Node.js and TypeScript ORM

- [Prisma in Production: A review (jackpordi.com)](https://jackpordi.com/posts/prisma-in-production)

- https://www.reddit.com/r/node/comments/zc6moq/prisma_in_production_a_review/

## Repository Support 

As of 12/2022 Prisma does not have first class support of "Repository of T" scenarios but conversation is underway and some work is being done by the community.

### Community Repos

- https://www.npmjs.com/package/@krsbx/prisma-repo
- https://github.com/prisma-utils/prisma-utils/tree/main/libs/prisma-crud-generator

### Issues

- https://github.com/prisma/prisma/discussions/3929
- https://github.com/prisma/prisma/issues/5273
- https://github.com/prisma/prisma/issues/5273#issuecomment-1233475825

## Migrations Support

Prisma has first class support for migrations

- https://www.prisma.io/docs/guides/database/developing-with-prisma-migrate

## Model Management

- https://www.prisma.io/docs/concepts/components/prisma-client/working-with-prismaclient/use-custom-model-and-field-names

## Pagination

Has support for standard pagination 

- https://www.prisma.io/docs/concepts/components/prisma-client/pagination

### POCs

- https://github.com/spinningideas/prisma-poc

---

# TypeORM

- https://typeorm.io/

TypeORM is an [ORM](https://en.wikipedia.org/wiki/Object-relational_mapping) that can run in NodeJS, Browser, Cordova, PhoneGap, Ionic, React Native, NativeScript, Expo, and Electron platforms and can be used with TypeScript and JavaScript (ES5, ES6, ES7, ES8). Its goal is to always support the latest JavaScript features and provide additional features that help you to develop any kind of application that uses databases - from small applications with a few tables to large scale enterprise applications with multiple databases.

TypeORM supports both [Active Record](https://typeorm.io/active-record-data-mapper#what-is-the-active-record-pattern) and [Data Mapper](https://typeorm.io/active-record-data-mapper#what-is-the-data-mapper-pattern) patterns, unlike all other JavaScript ORMs currently in existence, which means you can write high quality, loosely coupled, scalable, maintainable applications the most productive way.

## Repository Support 

Has first class support for "Repository of T" that can take a strongly typed model and do CRUD operations and more.

- https://typeorm.io/working-with-repository

## Migrations Support

TypeORM has first class support for migrations

- https://typeorm.io/migrations

### POCs

- https://github.com/spinningideas/typeorm-poc

---

# Knex

- https://knexjs.org/

Knex.js (pronounced [/kəˈnɛks/](https://youtu.be/19Av0Lxml-I?t=521)) is a "batteries included" SQL query builder for PostgreSQL, CockroachDB, MSSQL, MySQL, MariaDB, SQLite3, Better-SQLite3, Oracle, and Amazon Redshift designed to be flexible, portable, and fun to use.

It features both traditional node style [callbacks](https://knexjs.org/#Interfaces-Callbacks) as well as a [promise](https://knexjs.org/#Interfaces-Promises) interface for cleaner async flow control, [a stream interface](https://knexjs.org/#Interfaces-Streams), full-featured [query](https://knexjs.org/#Builder) and [schema](https://knexjs.org/#Schema) builders, [transaction support (with savepoints)](https://knexjs.org/#Transactions), connection [pooling](https://knexjs.org/#Installation-pooling) and standardized responses between different query clients and dialects.

## Repository Support 

- https://knexjs.org/guide/query-builder.html
- https://innovativeteams.net/nodejs-database-repository-using-knex/

## Migrations Support

Knex has support for migrations

- https://knexjs.org/guide/migrations.html
