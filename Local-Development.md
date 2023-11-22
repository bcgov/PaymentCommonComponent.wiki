* [Docker](#docker)
* [Database](#database)
* [Lambdas](#lambdas)
* [Tests](#tests)


#### Docker

Use the make commands under the `root/docker` section to start the project.

Install dependencies:

```bash
yarn
```

Run project:

```bash
make build
```

#### Database

- Make sure the project is up and running by using the docker make commands

Set up minio:

```bash
make minio-init
```

Run migrations:

```bash
make migration-run
```

Get data locally (choose option 1):

```bash
make sync
```

Parse data into the db:

```bash
make parse
```

### Lambdas

This application is consists of several lambdas which are connected together
through various triggers on AWS in production. To run and test the individual
lambdas locally you can run the following commands:

#### Migrate

```bash
make migrations-run
```

#### Parse

```bash
make parse
```

#### Reconcile

- Edit the `apps/backend/fixtures/reconcile.json` file to specify config

```bash
make reconcile
```

#### Alert

```bash
make alert
```

#### Report

- Edit the `apps/backend/fixtures/report.json` file to specify config

```bash
make report
```
#### Docker

Use the make commands under the `root/docker` section to start the project.

Install dependencies:

```bash
yarn
```

Run project:

```bash
make build
```

#### Database

- Make sure the project is up and running by using the docker make commands

Set up minio:

```bash
make minio-init
```

Run migrations:

```bash
make migration-run
```

Get data locally (choose option 1):

```bash
make sync
```

Parse data into the db:

```bash
make parse
```

### Lambdas

This application is consists of several lambdas which are connected together
through various triggers on AWS in production. To run and test the individual
lambdas locally you can run the following commands:

#### Migrate

```bash
make migrations-run
```

#### Parse

```bash
make parse
```

#### Reconcile

- Edit the `apps/backend/fixtures/reconcile.json` file to specify config

```bash
make reconcile
```

#### Alert

```bash
make alert
```

#### Report

- Edit the `apps/backend/fixtures/report.json` file to specify config

```bash
make report
```

#### Tests

Build the test container:
```bash
make run-test
```

Run tests:
```bash
make run-test-pipeline
```