Currently any folder based operations must be created by hand (a blank file will do) in order to be able to fetch them.  The folders are:
* dashboards
* documents
* email
* reports

##Fetch Email Template Example
We are currently working on a better way to do this

This is all relative to your SFDC src directory

1. Make the email directory `mkdir email`
2. Make the folder the email is in (this name is determined by SFDC, just look at the API name) `mkdir email/Case_Templates_internal`
3. Make the metadata file `touch email/Case_Templates_internal-meta.xml`
4. Make one of the emails in the folder (again the API name) `touch email/Case_Templates_internal/Case_Closed_internal.email`
5. Make the metadata file for it `touch email/Case_Templates_internal/Case_Closed_internal.email-meta.xml`
6. Pull the data from salesforce `solenopsis pull-full-to-master`
7. For unfiled emails make the folder `mkdir email/unfiled\$public`