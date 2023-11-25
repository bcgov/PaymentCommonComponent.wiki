[Home](.) > [Features](features) > **Notifications**
***

## Reports

- The reconciliation lambda runs once daily (assuming all files have been submitted for the day)
- After all daily match attempts have been made an excel report is uploaded to the S3 bucket
- On the first Monday of each month a pre-signed url is generated and included an email that is sent to the Ministry-Client
   - This link will download the monthly report
   - The link expires after 7 days, but can be manually retrieved from the AWS S3 report bucket 
