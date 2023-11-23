[Home](.) > [Development](Development) > [Getting Started](Getting-Started) > **Environment Variables**
***


#### Environment Variables

To generate the .env file run:

```bash
cp .config/.env.example .env
```

#### Environment Variables

To generate the .env file run:

 ```bash
 cp .config/.env.example .env
```

**Example:**

        ######################
        # Project
        ######################
        PROJECT=
        ######################
        # SFTP
        ######################
        BCM_SFTP=
        ######################
        # Local Database
        ######################
        DB_HOST=
        DB_NAME=
        DB_USER=
        DB_PASSWORD=
        DB_ROOT_PASSWORD=
        DB_PORT=
        ######################
        # AWS Postgres
        ######################
        AWS_POSTGRES_USERNAME=
        ######################
        # DB Tunnel
        ######################
        DB_HOST_TOOLS=
        DB_HOST_DEV=
        DB_HOST_TEST=
        DB_HOST_PROD=
        BASTION_INSTANCE_ID_TOOLS=
        BASTION_INSTANCE_ID_DEV=
        BASTION_INSTANCE_ID_PROD=
        BASTION_INSTANCE_ID_TEST=
        NODE_ENV=
        RUNTIME_ENV=
        API_URL=
        MAIL_SERVICE_BASE_URL=
        MAIL_SERVICE_KEY=
        MAIL_SERVICE_DEFAULT_TO_EMAIL=
        AUTH_BASE_URL=
        AWS_REGION=
        DISABLE_AUTOMATED_RECONCILIATION=
        AWS_ENDPOINT=
        SNS_TRIGGER_REPORT_TOPIC_ARN=
        SNS_TRIGGER_RECONCILIATION_TOPIC_ARN=
        AWS_ACCOUNT_ID_TOOLS=
        AWS_ACCOUNT_ID_DEV=
        AWS_ACCOUNT_ID_TEST=
        AWS_ACCOUNT_ID_PROD=

Contact the team to fill in any missing variables.
