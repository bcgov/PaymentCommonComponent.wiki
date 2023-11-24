[Home](.) > [Development](Development) > [Getting Started](Getting-Started) > **Rclone Config**
***

## Rclone Config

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

