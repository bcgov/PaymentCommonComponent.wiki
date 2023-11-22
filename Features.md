[Home](.) > **Features** 
***

#### File Parsing

- Files are pushed to SFTP and transferred to S3 which triggers a lambda to
  parse the data into the db
- Files may also be directly dropped into the S3 bucket
- Amazon SNS is used to trigger the reconciliation lambda

#### Data Reconciliation

- Lambda searches for discrepancies in the data and updates the “status” of each
  row item
- After this process has completed another lambda is triggered to generate and
  output a report to another S3 bucket

#### Reporting

- Daily report is triggered by the Reconciliation Lambda/SNS
- Report is generated and uploaded to the S3 bucket

#### Notifications

- Notifies users if data files are missing, or if there are errors in the files
  during parsing
- For notifications, we are using GC Notify. The key can be found in the AWS
  Parameter Store
- The API documentation for GC Notify sits
  [here](https://documentation.notification.canada.ca/en/)

[[images/application_flow.png]]

#### Authentication

The app includes an authentication layer for all endpoints but health check
using by using the BCGov API Portal located at https://api.gov.bc.ca

Accounts will need to be generated on the portal by a user with API Provider
permissions. This will generate a client id and secret for the payments API.
This ID and Secret then must be used as the username/password in requests with
Basic Auth.

An AuthGuard then makes a request to the API Portal using those credentials to
retrieve a token if the account is valid. The AuthGuard is globally applied,
except for instances defined by the @Public() decorator.

[[images/role_based_access.png]]


#### API

## API Flow
[[images/api_flow.png]]

#### Versioning

Run `make version-major` to update the version for releases - this will also
update the api path.

Run `make version-minor` to update small changes in which we do not want to
update the api path.

Run `make version-patch` to update the version after implementing fixes for bugs
etc - this will not update the api path. This is used to track fixes for testing
etc.