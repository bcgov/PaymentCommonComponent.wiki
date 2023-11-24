This project uses terraform (infrastructure as code) to manage all resources. We are deploying to AWS, and have four environments: Prod, Test (Staging), Dev (for testing), Tools (for developer testing). The terraform backend is configured to use AWS S3/DynamoDB and required credentials in order to run the terraform commands for applying infra changes. See the [Makefile](https://) for more information. 

Assets are bundled with webpack. Checkout the config file [here](https://).

- [Tag Based Deployments](tag-based-deployments)

- [Prod](prod)

- [Test](test)

- [Dev](dev)

- [Tools](tools)