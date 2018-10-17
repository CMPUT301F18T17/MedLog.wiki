All items marked "<b>DEPENDENT : ITEM </b>" are waiting for that element to be completed.

Rotate between system and user -> Basic Flow is user point of view

Can include notes, open issues, extends and includes if required.

Before submission, check for all instances of "user" and replace with "patient".

* [Use case 1: Related User Story: US 01.01.01](#01.01.01) Record Problem
* [Use case 2: Related User Story: US 01.01.02](#01.01.02) Problem Min Title Length
* [Use case 3: Related User Story: US 01.01.03](#01.01.03) Problem Min Description Length
* [Use case 4: Related User Story: US 01.01.04](#01.01.04) Delete Problem
* [Use case 5: Related User Story: US 01.01.05](#01.01.05) Add Records to Problems

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="01.01.01">**01.01.01**</a>  |
| Name | Record Problem |
| Participating Actors|Problem Recorder, Patient|
|Goal | Record a problem with a title, the date the problem started, and a brief description. |
|Trigger | User clicks the "Record Problem" button. |
| Precondition |Patient has account, is on the home screen, and wants to record a problem.|
| Postcondition|A submission task is created with status "awaiting".   |
|Basic Flow| 1. User taps "New Problem" </br> 2. User enters date, title and description </br> 3. User clicks save problem. |
|Alternative Flow|3. User clicks cancel and cancels the recording.|
|Exception Flow| 2. User enters invalid information </br> 2.1 System displays message stating the error and discards the invalid input.</br>|
|Related Artifacts|  [Use case 2: US 01.01.02](#01.01.02),  [Use case 1: US 01.01.03](#01.01.03) |

| TYPE | DESCRIPTION|
| ------------------  |-------------------------------------------------------|
| ID |   <a name="01.01.02">**01.01.02**</a>  |
| Name | Problem Min Title Length|
| Participating Actors|Problem Recorder|
|Goal | The Problem title should be at least 30 characters long. |
|Trigger | Patient enters at least 30 characters when adding or editing a Problem. |
| Precondition |Patient has account and is editing or creating a new Problem.|
| Postcondition|The Problems title is at least 30 characters long.   |
|Basic Flow| 1. User enters text into title. </br> 2. System sets problem title to input. |
|Alternative Flow| N/A |
|Exception Flow| 2. The title provided is less than 30 characters. </br> 2.1 System displays that the title is not long enough and discards input.|
|Related Artifacts| [Use case 1: US 01.01.01](#01.01.01)|

| TYPE | DESCRIPTION|
| ------------------  |-------------------------------------------------------|
| ID |   <a name="01.01.03">**01.01.03**</a>  |
| Name | Problem Min Description Length|
| Participating Actors|Problem Recorder|
|Goal | The Problem description should be at least 300 characters long. |
|Trigger | Patient enters at least 300 characters when adding or editing a Problem. |
| Precondition |Patient has account and is editing or creating a new Problem.|
| Postcondition|The Problems description is at least 300 characters long.   |
|Basic Flow| 1. User enters text into description </br> 2. System sets problem description to input. |
|Alternative Flow|N/A |
|Exception Flow| 2. The description is less than 300 characters. </br> 2.1 System displays that the description is not long enough and discards input. |
|Related Artifacts| [Use case 1: US 01.01.01](#01.01.01)|

| TYPE | DESCRIPTION|
| ------------------  |-------------------------------------------------------|
| ID |   <a name="01.01.04">**01.01.04**</a>  |
| Name | Delete Problem|
| Participating Actors|Problem Recorder|
|Goal | Delete a Problem the user wants us to remove |
|Trigger | Patient clicks delete in the top right menu of a Problem. |
| Precondition |Patient has account and has picked a Problem to be deleted.|
| Postcondition|A delete task is created with status "awaiting".   |
|Basic Flow| 1. User clicks the delete button. </br> 2. The system prompts the Patient to confirm their choice. </br> 3. The user confirms. </br> 4. The system moves them back a window and removes the Problem.  |
|Alternative Flow|3. The user does not confirm </br> 3.1 The system closes the prompt and lets the user continue. |
|Exception Flow| N/A |
|Related Artifacts| N/A |

| TYPE | DESCRIPTION|
| ------------------  |-------------------------------------------------------|
| ID |   <a name="01.01.05">**01.01.05**</a>  |
| Name | Add Records to Problems |
| Participating Actors|Problem Recorder|
|Goal | Allow the patient to provide photos, a location, and a comment to their problem. |
|Trigger | Patient clicks "Add Record" button after opening a Problem. |
| Precondition |Patient has account and has picked a Problem to have information added to it.|
| Postcondition|An "update data" task is created with status "awaiting".   |
|Basic Flow| <b>DEPENDENT : UI DESIGN</b> |
|Alternative Flow|<b>DEPENDENT : BASIC FLOW</b> |
|Exception Flow| <b>DEPENDENT : BASIC FLOW</b> |
|Related Artifacts| [Use case 1: US 01.01.01](#01.01.01)|
