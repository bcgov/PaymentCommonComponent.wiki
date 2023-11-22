### Command Reference:

Build backend:

```bash
make build-backend
```

Terraform:

```bash
make plan
```
```bash
make apply
```

### Tag Based Deployments:

```bash
make tag-<env>
```

Deployments and builds are initiated via GitHub actions.

We have four environments: tools, dev, test, and prod - with an associated
GitHub Actions YAML file for each.

Deployments should be done on the lower envs prior to deployment to prod.

### TOOLS

- Developers use this environment for testing, deploying open pull requests, and
  debugging purposes
- This is “owned” by the developers
- Data does not automatically sync into this environment
- To upload data manually, you can use the AWS console to add data to the S3
  bucket, or alternatively, you can manually sync production data using the
  GitHub action triggered by a manual workflow called “manually sync prod data
  to tools.”
- Additionally, you have the option to clear out the S3 bucket and database on
  this environment by using the GitHub action triggered manually, named “clear
  all data tools.”
- To deploy to tools:
  - Run make tag-tools from the command line
    - You can deploy open pull requests to the tools environment, allowing you
      to verify the build and deployment process
  - Reminder: For any infrastructure updates via Terraform, you must manually
    run make plan and make apply from the command line.

### DEV

- This environment is where most of the testing will take place and is “owned”
  by the QA analyst
- Data does not automatically sync into this environment
- Only the parsing of files from S3 to the database is automated, all other
  lambdas must be manually triggered
- You may manually upload data via AWS console into the S3 bucket, or you can
  manually sync the prod data in using the GitHub action with a manual workflow
  trigger called “manually sync prod data to dev”
- Similarly, you can clear out the S3 bucket and database on dev by using the
  GitHub action with a manual workflow trigger called “clear all data dev”
- To deploy to dev:
  - First, deploy to tools: run make tag-tools from the command line
    - This deployment to tools can be done with open PRs and used to verify the
      build and deployment process
  - Next, deploy to dev: run make tag-dev from the command line
  - Reminder: For any infrastructure updates via Terraform, you must manually
    run make plan and make apply from the command line.

### TEST

- This is our staging environment which closely mirrors the production
  environment
- The data from prod is automatically synced into test
- Parsing, reconciliation and report generation are all automated in this
  environment (as they are on prod)
- Do not manually trigger the lambdas in this environment
- Testing should be done with the existing data, as it is (vs upload test cases
  etc)
- To deploy to test:
  - First, deploy to dev: run make tag-dev from the command line
    - Verify the build and run any tests that should run on dev
    - Ensure that you have received approval from QA analyst
  - Next, deploy to test: run make tag-test from the command line
  - Reminder: For any infrastructure updates via Terraform, you must manually
    run make plan and make apply from the command line.

### PROD

- Requires an approver
- Initiate the deployment by tagging a release, ie: git tag 2.0.0 && git push
  origin 2.0.0
- To deploy to prod:
  - First, deploy this tag to dev: run make tag-dev from the command line
    - Verify the build and run any tests that should run on dev
  - Next, deploy this tag to test: run make tag-test from the command line
    - Ensure QA sign-off is complete on the release
  - Once approved by the Quality Assurance Analyst, make sure to get approval
    from the Product Owner (PO) before deploying to prod
    - This will initiate the production deployment (P.O. sign off is required)
  - Reminder: For any infrastructure updates via Terraform, you must manually
    run make plan and make apply from the command line.
