[Home](.) > [Features](features) > **Notifications**
***

## Notifications

- During parsing each line from each file is validated. In the case of an exception a notification is generated with an item specific error message and sent to the corresponding party. 

- Additionally, each ministry-client has a corresponding list of daily expected files. If all expected files are not received then an alert is sent. 

- For notifications, we are using GC Notify. The key can be found in the AWS
  Parameter Store

- The API documentation for GC Notify sits
  [here](https://documentation.notification.canada.ca/en/)



