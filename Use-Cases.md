All items marked "<b>DEPENDENT : ITEM </b>" are waiting for that element to be completed.

Rotate between system and user -> Basic Flow is user point of view

Can include notes, open issues, extends and includes if required.

Before submission, check for all instances of "user" and replace with "patient".

* [Use case 1: Related User Story: US 01.01.01](#01.01.01) Record Problem
* [Use case 2: Related User Story: US 01.01.02](#01.01.02) Problem Min Title Length
* [Use case 3: Related User Story: US 01.01.03](#01.01.03) Problem Min Description Length
* [Use case 4: Related User Story: US 01.02.01](#01.02.01) List Problems
* [Use case 5: Related User Story: US 01.03.01](#01.03.01) Edit Problem
* [Use case 6: Related User Story: US 01.04.01](#01.04.01) Delete Problem
* [Use case 7: Related User Story: US 01.05.01](#01.05.01) Add Records to Problems
* [Use case 8: Related User Story: US 02.01.01](#02.01.01) View Records for Problem
* [Use case 9: Related User Story: US 02.02.01](#02.02.01) Add Records to Problems
* [Use case 10: Related User Story: US 02.03.01](#02.03.01) Record Geo-location
* [Use case 11: Related User Story: US 02.04.01](#02.04.01) Record Body Location
* [Use case 12: Create Account : US 03.01.01](#03.01.01) Create Account
* [Use case 13: Edit account Details: 3.02.01](#03.02.01) Edit Account Details

Task Basics
==============

| TYPE | DESCRIPTION|
| ------------------  |---------------------------------------------------------|
| ID |   <a name="01.01.01">**01.01.01**</a>  |
| Name | Record Problem |
| Participating Actors|Problem Recorder, Patient|
|Goal | Record a problem with a title, the date the problem started, and a brief description. |
|Trigger | User clicks the "Record Problem" button. |
| Precondition |Patient has account, is on the home screen, and wants to record a problem.|
| Postcondition|A submission task is created with status "awaiting".   |
|Basic Flow| 1. User taps "Add Problem" </br> 2. User enters date, title and description </br> 3. User clicks save problem. |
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
| ID |   <a name="01.02.01">**01.02.01**</a>  |
| Name | List Problem |
| Participating Actors|Problem Viewer|
|Goal | View all recorded problems with their titles, dates and number of records. |
|Trigger | Patient signs onto account and is on the home screen. |
| Precondition |Patient is signed into their account.|
| Postcondition|The Patients recorded problems with titles, <br>dates and number of records is shown to them.|
|Basic Flow| 1. User signs into account </br> 2. System displays problems recorded.  |
|Alternative Flow|2. The user has no Problems. </br>2.1 The system displays "Nothing Recorded" |
|Exception Flow| N/A |
|Related Artifacts| N/A |

| TYPE | DESCRIPTION|
| ------------------  |-------------------------------------------------------|
| ID |   <a name="01.03.01">**01.03.01**</a>  |
| Name | Edit Problem |
| Participating Actors|Problem Recorder|
|Goal | Update a problems information with the new information provided. |
|Trigger | Patient signs onto their account and taps a Problem. |
| Precondition |Patient is signed into their account.|
| Postcondition|An "update problem" task is sent with status "awaiting" |
|Basic Flow| 1. Patient selects problem. </br> 2. Patient selects item to be modified. </br> 3. Patient enters new information. </br> 4. Patient clicks submit.  |
|Alternative Flow|3. The data does not change. </br> 3.1 Say the data was updated but do not send a signal to </br> update the server. |
|Exception Flow| N/A |
|Related Artifacts| N/A |

| TYPE | DESCRIPTION|
| ------------------  |-------------------------------------------------------|
| ID |   <a name="01.04.01">**01.04.01**</a>  |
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
| ID |   <a name="01.05.01">**01.05.01**</a>  |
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

Record Details
==================

| TYPE | DESCRIPTION|
| ------------------  |-------------------------------------------------------|
| ID |   <a name="02.01.01">**02.01.01**</a>  |
| Name | View Records for Problem |
| Participating Actors|Problem Viewer|
|Goal | Allow the patient to view all records they submitted for a given problem. |
|Trigger | Patient clicks "Records" button after opening a Problem. |
| Precondition |Patient has account and has picked a Problem to view information on.|
| Postcondition| The Patient is able to view all records they have submitted. |
|Basic Flow| <b>DEPENDENT : UI</b> |
|Alternative Flow|<b>DEPENDENT : BASIC FLOW</b> |
|Exception Flow| <b>DEPENDENT : BASIC FLOW</b> |
|Related Artifacts| N/A |

| TYPE | DESCRIPTION|
| ------------------  |-------------------------------------------------------|
| ID |   <a name="02.02.01">**02.02.01**</a>  |
| Name |Add Records to Problems |
| Participating Actors|Record Recorder, Problem Recorder|
|Goal | Allow the patient to add records of their condition to the problem. |
|Trigger | Patient clicks "Add Record" after opening a Problem. |
| Precondition |Patient has account and has picked a Problem to to add a record to.|
| Postcondition|An update task with status "awaiting" is sent to notify the server of the new record. |
|Basic Flow| <b>DEPENDENT : UI</b> |
|Alternative Flow|<b>DEPENDENT : BASIC FLOW</b> |
|Exception Flow| <b>DEPENDENT : BASIC FLOW</b> |
|Related Artifacts| [Use case 1: US 01.01.01](#01.01.01) |
| Note| <b>DEPENDENT : REDUNDANT USE CASE</b>|

| TYPE | DESCRIPTION|
| ------------------  |-------------------------------------------------------|
| ID |   <a name="02.03.01">**02.03.01**</a>  |
| Name | Record Geo-location |
| Participating Actors|Record Recorder|
|Goal | Allows the patient to provide a location of where the record was taken. |
|Trigger | <b>DEPENDENT : UI</b> |
| Precondition |Patient has account and has a record currently being modified.|
| Postcondition| The record contains a location the Patient provided. |
|Basic Flow| <b>DEPENDENT : UI</b> |
|Alternative Flow|<b>DEPENDENT : BASIC FLOW</b> |
|Exception Flow| <b>DEPENDENT : BASIC FLOW</b> |
|Related Artifacts| N/A |

| TYPE | DESCRIPTION|
| ------------------  |-------------------------------------------------------|
| ID |   <a name="02.04.01">**02.04.01**</a>  |
| Name | Record Body Location |
| Participating Actors|Record Recorder|
|Goal | Allows the patient to provide a location on their body of where the Problem is. |
|Trigger | User is on the add record screen and clicks ot set body location. |
| Precondition |Patient has account and has a record currently being modified.|
| Postcondition| The record contains a body location the Patient provided. |
|Basic Flow| 1. Patient clicks set body location. </br> 2. Patient taps on the body location where they have the problem. </br> 3. Patient clicks "Ok" to save or "Cancel" to cancel. |
|Alternative Flow| N/A |
|Exception Flow| 2. Patient clicks on a location not on the body. </br> 2.1. A prompt telling the patient to select a proper location is displayed. |
|Related Artifacts| N/A |

| TYPE | DESCRIPTION|
| ------------------  |-------------------------------------------------------|
| ID |   <a name="03.01.01">**03.01.01**</a>  |
| Name | Create Patient Account |
| Participating Actors|User(s)|
|Goal | Allows the patient to create a user profile with their email address of choice and phone numbers (home, mobile etc) |
|Trigger | Patient clicks the 'create account' button. |
| Precondition |Patient must provide their name, a username, password, and thier contact info.|
| Postcondition| An account with the patient's unique username and contact info is maedd. |
|Basic Flow| 1. Patient clicks the 'sign up' button, and are brought to the 'sign up' menu. </br> 2. Patient gives their name, username, password, confirm password, and contact info to the required fields. </br>  2.1. An optional field prompts the patient to select a profile picture. </br>  2.2 Patient is brought to a new menu where a photo can be selected. Patient is chooses a photo. </br>  2.3 Patient is brought back to the 'sign up' menu where the selected photo has been added to the field. </br> 3. Patient clicks the 'create account' button. </br> 4. System sends a message to the patient notifying them that their account has been created. </br> 5. Patient is brought back to the main menu, where they are logged in to their newly created acount. |
|Alternative Flow| USER DOES NOT SELECT A PHOTO </br> 2. Patient gives their name, username, password, confirm password, and contact info to the required fields, but no photo is selected for the optional field. </br> 3. Patient clicks the 'create account' button. </br> 4. System sends a message to the patient notifying them that their account has been created. </br> 5. Patient is brought back to the main menu, where they are logged in to their newly created acount. </br> USER CANCELS </br> 2. At some point while filling in the required fields, the patient decides not to create a new profile. </br> 3. User clicks the 'cancel' button. </br> 4. Patient is brought back to the 'login' menu. |
|Exception Flow| REQUIRED FIELDS ARE NOT FILLED IN PROPERLY </br> 3. Patient selects 'create account button' </br>   3.1 Patient is notified about required fields that are not filled in or in the wrong format </br>  3.2 Patient fills out required fields again and returns to step 3. </br> USERNAME IS ALREADY TAKEN </br> 3. User selects 'create account button' </br>   3.1 Patient is notified that their chosen username already exists, and must enter a different one. </br>  3.2 Patient enters a different username and returns to step 3. </br>   PHOTO IS TOO LARGE </br> 2. Patient gives their name, username, password, confirm password, and contact info to the required fields. </br>     2.1. An optional field prompts the patient to select a profile picture. </br>     2.2 Patient is brought to a new menu where a photo can be selected. Patient is chooses a photo that is larger than 65536 bytes. </br>   2.3 Patient is brought back to the 'sign up' menu where a message is given stating that their chosen photo was too large and must try again. </br>     2.4 User is given the option to choose another photo, and is returned to step 2.  |
|Related Artifacts| N/A |

| TYPE | DESCRIPTION|
| ------------------  |-------------------------------------------------------|
| ID |   <a name="03.02.01">**03.02.01**</a>  |
| Name | Edit account Details |
| Participating Actors|User(s)|
|Goal | Allow the patient to update their contact information and profile picture |
|Trigger | Patient clicks the 'edit account details' button. |
| Precondition |Patient must be logged into their account|
| Postcondition| Patient's contact info is updated upon returning to the main menu |
|Basic Flow| 1. Patient clicks the 'my account button' and is brought to a menu displaying the patient's account information. </br> 2. The patient clicks the 'edit account details' button </br> 3. The patient's contact info will now be available to edit in their respective fields, and the patient's will now be able to select a different profile picture. </br> 4. The patient updates their contact info by making changes to the field. </br> 5. The patient changes their profile picture. </br> 6. The patient clicks the 'save changes' button. </br> 7. The user's new information is recorded, and message is given stating that the user's changes have been saved, The patient remains on the account menu.  |
|Alternative Flow| USER DOES NOT UPDATE THEIR PROFILE PICTURE </br> 4. The patient updates their contact info by making changes to the field. </br> 6. The patient clicks the 'save changes' button. </br> 7. The user's new information is recorded, and message is given stating that the user's changes have been saved, The patient remains on the account menu. </br> USER DOES NOT CHANGE THEIR CONTACT INFO </br> 5. The patient changes their profile picture.  </br> 6. The patient clicks the 'save changes' button. </br> 7. The user's new information is recorded, and message is given stating that the user's changes have been saved, The patient remains on the account menu. THE USER CANCELS THEIR CHANGES </br> 3. The patient's contact info will now be available to edit in their respective fields, and the patient's will now be able to select a different profile picture. </br>   3.1 The patient changes their contact info. </br>    3.2 The patient updates thier profile picture. </br> 4. The patient clicks the 'cancel changes' button </br> 5. The changes the user made are not saved in the account, and the old information is displayed on screen. The patient cannot edit this information until they click the 'edit account details' button  |
|Exception Flow| REQUIRED FIELDS ARE NOT FILLED IN PROPERLY </br> 6. Patient clicks the 'save changes' button</br>   6.1 Patient is notified about required fields that are not filled in or in the wrong format </br>  6.2 Patient fills out required fields again and returns to step 5. </br> PHOTO IS TOO LARGE </br> 5. The patient changes their profile picture to a picture that is larger than 65536 bytes. </br>     5.1. The patient is brought back to the 'edit account details' menu where a message is given stating that their chosen photo was too large and must try again. </br>     5.2 Patient is given the option to select a new photo, and is returned to step 5 of basic flow |
|Related Artifacts| [Use case 2: US 01.01.02](#01.01.02), [Use case 1: US 01.01.03(#01.01.03)] |
