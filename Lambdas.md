[Home](.) > [Development](Development) > [Running the Project](Running-the-Project) > **Lambdas**
***

## Lambdas

This application is consists of several lambdas which are connected together
through various triggers on AWS in production. To run and test the individual
lambdas locally you can run the following commands.

#### Migrate

```bash
make migrations-run
```

#### Seed

```bash
make migrations-seed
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

## Automation Flow
[[images/automation_flow.jpg]]

