[Home](.) > [Features](features) > **Data Submission**
***

This application recieves data from two groups: 

1. The ministry client ie: Service BC
2. Bank and Cash Management

Currently, the only ministry client submitting transaction data is Service BC, but the application has been designed in such a way that other clients could be onboarded in the future.  

Bank and Cash Management submits deposit data only for the currently onboarded/approved ministry-clients who are submitting the transaction records to be matched. 

Once the data is recieved (in the form of files via sftp at this time) the data is parsed and stored in the database. 

The database manages the "state" of these row-items from these files as being either PENDING, IN_PROGRESS, MATCH, or EXCEPTION.