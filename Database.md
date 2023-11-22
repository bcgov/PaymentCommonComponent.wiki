[Home](.) > [Development](Development) > [Running the Project](Running-the-Project) > **Database**
***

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

