[Home](.) > [Development](Development) > [Running the Project](Running-the-Project) > **Tests**
***

#### Tests

Tests are built using jest. They are intended to run inside the docker container (the e2e tests will error if you run them otherwise). These tests are run on each push to the repo as part of our pipeline. To run them locally please refer to the following commands:

Build the test container:
```bash
make run-test
```

Run tests:
```bash
make run-test-pipeline
```