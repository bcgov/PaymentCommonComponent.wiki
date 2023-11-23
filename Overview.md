[Home](.) > [Features](features) > **Overview**
***

#### Overview

The primary goal of this application is to simplify the process of reconciling the provincial ministry-client transaction records with the Provincial Treasury's Bank and Cash Management deposit records. Any ministry which recieves payments of any kind (ie: fishing liscence, driver's licensing, etc) will have a record of these transactions and monthly these records must be matched with the BCM deposit records to ensure there are no discrepencies. It is an ardous process to handle manually, especially if you are comparing items on a line-by-line basis.

This application recieves data from two groups: 

1. The ministry client ie: Service BC
2. Bank and Cash Management

Currently, the only ministry client submitting transaction data is Service BC, but the application has been designed in such a way that other clients could be onboarded in the future.  

Bank and Cash Management submits deposit data only for the currently onboarded/approved ministry-clients who are submitting the transaction records to be matched. 

Once the data is recieved (in the form of files via sftp at this time) the data is parsed and stored in the database. 

The database manages the "state" of these row-items from these files as being either PENDING, IN_PROGRESS, MATCH, or EXCEPTION.

PENDING - Data has been parsed, but no attempt to reconcile the data has been made

IN_PROGRESS - Data has been parsed and there has been at least one attempt to reconcile the data. Oftentimes, especially for cash deposits, we will not recieve the deposit records until many days after the transaction records have been submitted. In these cases, the rows remain IN_PROGRESS until they are either matched, or, after a predetermined amount time and/or number of subsequent deposits has passed they are marked as EXCEPTION. 

MATCH - During the process of matching the specific transaction line item has been matched to a corresponding deposit - both the transaction data and deposit data are marked as a match 

EXCEPTION - No match could be found according to the current ministry-client matching heuristics

This process of matching records runs once daily, after all expected files pertaining to a ministry client have been received that day. If there are issues with the file, or if all expected files are not recieved, then the notification service will alert the ministry-client. If the corrected data is resubmitted, or if a missing file is recieved, then the process of matching these records will resume. 

After the daily data matching process has completed an excel spreadsheet containing a summary, an itemized report, and the current state of the CAS report for the month is uploaded to an S3 bucket. 

Once monthly (the first Monday of each month) and email is sent to the ministry-client containing a link to download the report. 



