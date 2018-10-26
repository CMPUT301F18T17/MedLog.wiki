# UML

<img src="https://raw.githubusercontent.com/CMPUT301F18T17/MedLog/master/doc/UML/ModelUML.png" height="1121" width="800">

# CRC Cards

| Patient | |
| --- | --- |
| RESPONSIBILITIES | COLLABORATORS |
| Add Problem  | Problem |
| Retrieve Problems | Body Location |
| Retrieve Contact Info | Record |
| Set Contact Information | Contact Info |
| Retrieve Body Photos |
| Set Body Photos |
| Search Problems and Records | |

| Contact Info | |
| --- | --- |
| RESPONSIBILITIES | COLLABORATORS |
| Get Email | |
| Get Phone Number | |
| Set Email | |
| Set Phone Number | |

| Care Provider| |
| --- | --- |
| RESPONSIBILITIES | COLLABORATORS |
| Add Patient | Patient |
| View Patients | Problem |
| View Patient Problems | Record |
| Add Comment Record | |
| Search Patient Problems and Records | |

| Problem | |
| --- | --- |
| RESPONSIBILITIES | COLLABORATORS |
| Get Title | Record |
| Get Date  | Date   |
| Get Description |  |
| Retrieve Records | |
| Add Record | |

| Date | |
| --- | --- |
| RESPONSIBILITIES | COLLABORATORS |
| Get Date | |
| Set Date | |

| Record | |
| --- | --- |
| RESPONSIBILITIES | COLLABORATORS |
| Get Timestamp | Timestamp |
| Get Title and Comment | Title and Comment |
| Get Map Location | Map Location |
| Get Body Location | Body Location |
| Get Photos | Photo |
| Add Title and Comment | |
| Add Map Location | |
| Add Body Location | |
| Add Photo | |

| Body Location | |
| --- | --- |
| RESPONSIBILITIES | COLLABORATORS |
| Get Related Body Photo | Body Photo |
| Get Location | |
| Set Related Body Photo | |
| Set Location | |

| Map Location | |
| --- | --- |
| RESPONSIBILITIES | COLLABORATORS |
| Get Map Location | |
| Set Map Location | |

| Title and Comment | |
| --- | --- |
| RESPONSIBILITIES | COLLABORATORS |
| Get Title | |
| Get Comment | |
| Set Title | |
| Set Comment | |

| Photo | |
| --- | --- |
| RESPONSIBILITIES | COLLABORATORS |
| Get Photo Data | |
| Set Photo | |
| Take Photo | | 

| Timestamp | |
| --- | --- |
| RESPONSIBILITIES | COLLABORATORS |
| Get Timestamp | |
| Set Timestamp | |


