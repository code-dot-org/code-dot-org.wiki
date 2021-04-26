### What is Contact Rollups?

Contact rollups is a daily process that we use to aggregate emails that we've collected in various ways across our site (eg, Hour of Code signups, Code Studio account signups, Professional Development enrollments). We also aggregate metadata about each email (eg, what grades do they teach, where are they, etc.) Finally, we pass this information to our marketing platform (Pardot).

### What do we sync to Pardot?



| Field name in Pardot      | Field name  | Sources (preferred source listed first) | Possible values (if relevant) |
| -----------               | ---------   | ------  | -------         |
| db_City      | City       | school location > account sign up IP address > form submission IP address |
| db_Postal_Code | | school postal code > user postal code > form geo postal code |
| db_State | | school state > user state > form geo state |
| db_Country   | Country    | account sign up IP address > form submission IP address |
| db_Has_Teacher_Account | | Whether this email has a teacher account on Code.org | "true" (blank otherwise) |
| db_Form_Roles   | Roles    | Hour of Code Signups, Access Report Submissions on code.org/yourschool, Petition on https://code.org/promote, other forms on our site | teacher, administrator, parent, volunteer, other, educator, engineer, student |
| db_Forms_Submitted | | | Census (aka "Access Report"), ...lots |
| db_Roles | | | Teacher, Petition Signer, CSP Teacher, CSD Teacher, CSF Teacher, Form Submitter, Parent, Facilitator, Workshop Organizer, District Contact
| db_Professional_Learning_Enrolled | | | CS Fundamentals, CS Discoveries, CS Principles, Counselor, Admin, Facilitator, CS in Science, CS in Algebra, Exploring Computer Science |
| db_Professional_Learning_Attended | | | CS Fundamentals, CS Discoveries, CS Principles, Counselor, Admin, Facilitator, CS in Science, CS in Algebra, Exploring Computer Science |
| db_Hour_of_Code_Organizer |List of Years Organized HoC Event | |2013-2020 |
| db_Opt_In| | | Yes/No |
| opted_out| | | 
| email| | |
| id

