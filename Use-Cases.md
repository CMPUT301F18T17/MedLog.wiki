All items marked "<b>DEPENDENT : ITEM </b>" are waiting for that element to be completed.

* [Use case 1: Related User Story: US 01.01.01](#01.01.01) Record Problem
* [Use case 2: Related User Story: US 01.01.02](#01.01.02) Problem Max Title Length
* [Use case 3: Related User Story: US 01.01.03](#01.01.03) Problem Max Description Length
* [Use case 4: Related User Story: US 01.01.04](#01.01.04) Delete Problem
* [Use case 5: Related User Story: US 01.01.05](#01.01.05) Add Records to Problems

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="01.01.01">**01.01.01**</a>  |
| Name | Record Problem |
| Participating Actors|Problem Recorder|
|Goal | Record a problem with a title, the date the problem started, and a brief description. |
|Trigger | <b>DEPENDENT : UI DESIGN</b> |
| Precondition |Patient has account and wants to record a problem.|
| Postcondition|A submission task is created with status "awaiting".   |
|Basic Flow| <b>DEPENDENT : UI DESIGN</b> |
|Alternative Flow|<b>DEPENDENT : UI BASIC FLOW</b> |
|Exception Flow| <b>DEPENDENT : UI BASIC FLOW </b>|
|Related Artifacts| N/A|

| TYPE | DESCRIPTION|
| ------------------  |-------------------------------------------------------|
| ID |   <a name="01.01.02">**01.01.02**</a>  |
| Name | Problem Max Title Length|
| Participating Actors|Problem Recorder|
|Goal | The Problem title should be at least 30 characters long. |
|Trigger | Patient enters at least 30 characters when adding or editing a Problem. |
| Precondition |Patient has account and is editing or creating a new Problem.|
| Postcondition|The Problems title is at least 30 characters long.   |
|Basic Flow| <b>DEPENDENT : UI DESIGN</b> |
|Alternative Flow|N/A |
|Exception Flow| <b>DEPENDENT : BASIC FLOW</b> |
|Related Artifacts| [Use case 1: US 01.01.01](#01.01.01)|

| TYPE | DESCRIPTION|
| ------------------  |-------------------------------------------------------|
| ID |   <a name="01.01.03">**01.01.03**</a>  |
| Name | Problem Max Description Length|
| Participating Actors|Problem Recorder|
|Goal | The Problem description should be at least 300 characters long. |
|Trigger | Patient enters at least 300 characters when adding or editing a Problem. |
| Precondition |Patient has account and is editing or creating a new Problem.|
| Postcondition|The Problems title is at least 300 characters long.   |
|Basic Flow| <b>DEPENDENT : UI DESIGN</b> |
|Alternative Flow|N/A |
|Exception Flow| <b>DEPENDENT : BASIC FLOW</b> |
|Related Artifacts| [Use case 1: US 01.01.01](#01.01.01)|

| TYPE | DESCRIPTION|
| ------------------  |-------------------------------------------------------|
| ID |   <a name="01.01.04">**01.01.04**</a>  |
| Name | Delete Problem|
| Participating Actors|Problem Recorder|
|Goal | Delete a Problem the user wants us to remove |
|Trigger | <b>DEPENDENT : UI DESIGN</b>|
| Precondition |Patient has account and has picked a Problem to be deleted.|
| Postcondition|A delete task is created with status "awaiting".   |
|Basic Flow| <b>DEPENDENT : UI DESIGN</b> |
|Alternative Flow|<b>DEPENDENT : BASIC FLOW</b> |
|Exception Flow| <b>DEPENDENT : BASIC FLOW</b> |
|Related Artifacts| N/A|

| TYPE | DESCRIPTION|
| ------------------  |-------------------------------------------------------|
| ID |   <a name="01.01.05">**01.01.05**</a>  |
| Name | Add Records to Problems |
| Participating Actors|Problem Recorder|
|Goal | Allow the patient to provide photos, a location, and a comment to their problem. |
|Trigger | <b>DEPENDENT : UI DESIGN</b>|
| Precondition |Patient has account and has picked a Problem to have information added to it.|
| Postcondition|An "update data" task is created with status "awaiting".   |
|Basic Flow| <b>DEPENDENT : UI DESIGN</b> |
|Alternative Flow|<b>DEPENDENT : BASIC FLOW</b> |
|Exception Flow| <b>DEPENDENT : BASIC FLOW</b> |
|Related Artifacts| [Use case 1: US 01.01.01](#01.01.01)|
