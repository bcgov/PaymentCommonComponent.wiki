* [Tech Stack](#tech-stack)
* [Tools Check](#tools-check)
* [AWS Minio Credentials](#aws-minio-credentials)
* [AWS Minio Config](#aws-minio-config)
* [rclone Config](#rclone-config)
* [Environment Variables](#environment-variables)
* [Yarn](#yarn)

### Tech Stack
- Database: Postgres
- Framework: NestJS
- Deployments: Lambda/Simple Notification Service/App Gateway on AWS
- File Ingestion: SFTP and AWS Transfer Family
- Report and File Storage: AWS S3
- Alerting: GC Notify


#### Tools Check

Run this command to automatically check for the required prereqs or consult the
list below:
```bash
make check
```

These tools can be installed using [homebrew](https://brew.sh/):
```bash
/bin/bash -c “$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)”
```

- docker
- docker-compose
- node v18
- postgres v14
- corepack
- yarn2
- AWS
- jq
- terraform
- minio
- nestjs-cli
- rclone

#### AWS Minio Credentials

Generate or update aws-pcc and minio credentials:
```bash
cp .config/credentials.example ~/.aws/credentials
```

Example:

        [pcc-aws]

        aws_access_key_id = <KEY>
        aws_secret_access_key = <SECRET>

        [minio]

        aws_access_key_id = <KEY>
        aws_secret_access_key = <SECRET>

#### AWS Minio Config

Generate or update AWS config:

```bash
cp .config/config.example ~/.aws/config
```

Example:

        [profile pcc-aws]

        region = ca-central-1
        output = json

        [profile minio]

        region = ca-central-1
        output = json

#### rclone Config

Generate rclone.conf:

```bash
cp .config/rclone.conf.example ~/.config/rclone/rclone.conf
```

Example:

        [s3]

        type = s3
        provider = AWS
        env_auth = true

        [minio]

        type = s3
        provider = Minio
        env_auth = true
        access_key_id = pcc
        secret_access_key = <LOCAL_MINIO_PASSWORD>
        endpoint = http://localhost:9000

#### Environment Variables

To generate the .env file run:

```bash
cp .config/.env.example .env
```

[Example](https://github.com/bcgov/PaymentCommonComponent/blob/CCFPCM-642/.config/.env.example)

Contact the team to fill in any missing variables.

#### Yarn

Yarn V2 needs to be enabled. Follow these steps to get yarn setup locally:
```bash
corepack enable

corepack prepare yarn@stable --activate
```

See
[https://yarnpkg.com/getting-started/install](https://yarnpkg.com/getting-started/install)
for more details.
