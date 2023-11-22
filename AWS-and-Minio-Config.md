[Home](.) > [Development](Development) > [Getting Started](Getting-Started) > **AWS and Minio Config**
***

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

