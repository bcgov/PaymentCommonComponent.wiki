[Home](.) > [Application Overview](application-overview) > **Actions and Resources**
***

## Actions and Resources 

&rarr; **Data is submitted via SFTP**
   - SFTP
   - AWS Transfer Family

&rarr; **Parser Lambda is triggered**
   - S3 bucket is configured to trigger the Parser Lambda

&rarr; **Data is parsed**
   - Parser Lambda

&rarr; **Data is validated**
   - Parser Lambda

&rarr; **If validation fails, a notification is sent to the submitter**
   - Alert Lambda 

&rarr; **If validation passes, data is stored in the database**
   - AWS RDS (postgres) instance

&rarr; **Reconciliation is triggered**
   - AWS Simple Notification Service is called after parsing 

&rarr; **If daily file check fails, a notification is sent to the concerned parties**
   - Reconcile Lambda/Alert Lambda

&rarr; **If daily file check passes, data is matched**
   - Reconcile Lambda

&rarr; **Database state is updated**
   - AWS RDS (postgres) instance

&rarr; **Report Lambda is triggered**
   - AWS Simple Notification Service is called after matching

&rarr; **Report is sent to the user (1x monthly)**
   - Alert Lambda 



