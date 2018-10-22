* [Use case 1: Related User Story: US 01.01.01](#01.01.01) Record Problem
* [Use case 2: Related User Story: US 01.01.02](#01.01.02) Problem Max Title Length
* [Use case 3: Related User Story: US 01.01.03](#01.01.03) Problem Max Description Length
* [Use case 4: Related User Story: US 01.02.01](#01.02.01) List Problems
* [Use case 5: Related User Story: US 01.03.01](#01.03.01) Edit Problem
* [Use case 6: Related User Story: US 01.04.01](#01.04.01) Delete Problem
* [Use case 7: Related User Story: US 01.05.01](#01.05.01) Add Records to Problems
* [Use case 8: Related User Story: US 02.01.01](#02.01.01) View Records for Problem
* [Use case 9: Related User Story: US 02.02.01](#02.02.01) Add Records to Problems
* [Use case 10: Related User Story: US 02.03.01](#02.03.01) Record Geo-location
* [Use case 11: Related User Story: US 02.04.01](#02.04.01) Record Body Location
* [Use case 12: Related User Story: US 02.05.01](#02.05.01) Add Title and Comment to Record
* [Use case 13: Related User Story: US 02.06.01](#02.06.01) Add Photo to Record
* [Use case 14: Related User Story: US 02.07.01](#02.07.01) Add Care Provider Comment Record to Problem
* [Use case 15: Related User Story: US 02.08.01](#02.08.01) Record Timestamp
* [Use case 16: Related User Story: US 02.09.01](#02.09.01) Consistent Photo Helper
* [Use case 17: Related User Story: US 02.10.01](#02.10.01) Slideshow Mode
* [Use case 18: Related User Story: US 03.01.01](#03.01.01) Create Account
* [Use case 19: Related User Story: US 03.02.01](#03.02.01) Edit Account Details
* [Use case 20: Related User Story: US 03.03.01](#03.03.01) Display Contact Info of Selected Username
* [Use case 21: Related User Story : US 04.01.01/04.02.01/4.03.01](#04.01.01) Search For Problems
* [Use case 22: Related User Story: US 06.01.01](#06.01.01) List Current Patients
* [Use case 23: Related User Story: US 07.01.01](#07.01.01) Add Patient
* [Use case 24: Related User Story: US 07.01.02](#07.01.02) View Patient Problems
* [Use case 25: Related User Story: US 07.01.03](#07.01.03) Comment On Patient Problems

* [Use case 30: Related User Story: US 08.01.01](#08.01.01) Syncing Offline Problem and Record Editing
* [Use case 31: Related User Story: US 09.01.01](#09.01.01) Add Photograph to Record
* [Use case 32: Related User Story: US 09.01.02](#09.01.02) Max Photos per Record
* [Use case 33: Related User Story: US 09.02.01](#09.02.01) View Record Photos
* [Use case 34: Related User Story: US 09.03.01](#09.03.01) Max Photo Size
* [Use case 35: Related User Story: US 10.01.01](#10.01.01) Add Geo-location
* [Use case 36: Related User Story: US 10.02.01](#10.02.01) View Geo-location
* [Use case 37: Related User Story: US 10.03.01](#10.03.01) View All Geo-locations Associated with a Patient's Records
* [Use case 38: Related User Story: US 11.01.01](#11.01.01) Add Body Photos
* [Use case 39: Related User Story: US 11.02.01](#11.02.01) Body Location References
* [Use case 40: Related User Story: US 11.03.01](#11.03.01) Max Body Photos
* [Use case 41: Related User Story: US 11.04.01](#11.04.01) Point Location Indicator

Task Basics
==============

| TYPE | DESCRIPTION|
| ------------------ |---------------------------------------------------------|
| ID | <a name="010101">**01.01.01**</a> |
| Name | Record Problem |
| Participating Actors|Problem Recorder, Patient|
|Goal | Record a problem with a title, the date the problem started, and a brief description. |
|Trigger | Patient clicks the "Add Problem" button. |
| Precondition |Patient has an account, is logged into the home screen, and wants to record a problem.|
| Postcondition|A submission task is created with status "awaiting" in preparation to send the new data. |
|Basic Flow| 1. User taps "Add Problem" <br>

2. System displays Add Problem menu. <br>

3. User enters date, title and description. <br>

3.1 User clicks save problem. <br>

4. System prompts the user to either view the new problem, add another, or return to the main menu. |
|Alternative Flow|3. User clicks cancel and cancels the recording.|
|Exception Flow| 2. User enters invalid information <br>

2.1 System displays message stating the invalid information and discards the invalid input.<br>

|
|Related Artifacts| [Use case 2: US 01.01.02](#01.01.02), [Use case 3: US 01.01.03](#01.01.03) |

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="010102">**01.01.02**</a> |
| Name | Problem Max Title Length|
| Participating Actors|Problem Recorder, Patient|
|Goal | The Problems title should no larger than 30 characters long. |
|Trigger | Patient submits title text. |
| Precondition |Patient has account and is editing or creating a Problem.|
| Postcondition| The Problems title is at most 30 characters long. |
|Basic Flow| 1. User enters text into title. <br>

2. System sets problem title to input if greater than or equal to 30 characters. |
|Alternative Flow| N/A |
|Exception Flow| 2. The title provided is greater than 30 characters. <br>

2.1 System displays that the title is not long enough and allows the user to modify their input.|
|Related Artifacts| [Use case 1: US 01.01.01](#01.01.01)|

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="010103">**01.01.03**</a> |
| Name | Problem Max Description Length|
| Participating Actors|Problem Recorder, Patient|
|Goal | The Problem description should be no larger than 300 characters long. |
|Trigger | Patient submits description text. |
| Precondition |Patient has account and is editing or creating a Problem.|
| Postcondition|The Problems description is at most 300 characters long. |
|Basic Flow| 1. User enters text into description <br>

2. System sets problem description to input. |
|Alternative Flow| N/A |
|Exception Flow| 2. The description is more than 300 characters. <br>

2.1 System displays that the description is not long enough and allows the user to modify their input. |
|Related Artifacts| [Use case 1: US 01.01.01](#01.01.01)|

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="010201">**01.02.01**</a> |
| Name | List Problem |
| Participating Actors|Problem Viewer, Patient|
|Goal | View all recorded problems with their titles, dates and number of records. |
|Trigger | Patient signs onto account and is on the home screen. |
| Precondition |Patient is signed into their account and is on the Main Menu.|
| Postcondition|The Patients recorded problems with titles, <br>

dates and number of records is shown to them.|
|Basic Flow| 1. Patient taps "View Problems" <br>

2. System displays problems recorded. |
|Alternative Flow|2. The user has no Problems. <br>

2.1 The system displays "Nothing Recorded" in the same field the Problems would have been shown in. |
|Exception Flow| N/A |
|Related Artifacts| N/A |

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="010301">**01.03.01**</a> |
| Name | Edit Problem |
| Participating Actors|Problem Updater, Patient|
|Goal | Update a problems information with the new information provided. |
|Trigger | Patient clicks on edit (title/date/description) in the top right menu of a Problem when viewing in detail. |
| Precondition |Patient is currently viewing a list of their problems. |
| Postcondition|An "update problem" task is sent with status "awaiting". |
|Basic Flow| 1. Patient selects problem. <br>

2. System displays problem in a more descriptive view. <br>

3. Patient opens menu and clicks on the information they want to edit. <br>

5. System displays window to edit information. <br>

6. Patient enters new information and clicks submit. <br>

7. System saves new information.|
|Alternative Flow|6. The data does not change. <br>

6.1 Say the data was updated but do not send a signal to <br>

update the server.|
|Exception Flow| N/A |
|Related Artifacts| [Use case 4: US 01.02.01](#01.02.01) |

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="010401">**01.04.01**</a> |
| Name | Delete Problem|
| Participating Actors|Problem Updater, Patient|
|Goal | Delete a Problem the user wants us to remove. |
|Trigger | Patient clicks delete in the top right menu of a Problem when viewing in detail. |
| Precondition |Patient is currently viewing a list of their problems.|
| Postcondition|A delete task is created with status "awaiting" and the Patient is moved back to a list of their Problems. |
|Basic Flow| 1. Patient selects a Problem they wish to delete. <br>

2. System displays the Problem in greater detail. <br>

3. Patient clicks the delete button. <br>

4. The system prompts the Patient to confirm their choice. <br>

5. The user confirms. <br>

6. The system moves them back a window and removes the Problem. |
|Alternative Flow|5. The user does not confirm. <br>

5.1 The system closes the prompt and leaves the Patient on the current window. |
|Exception Flow| N/A |
|Related Artifacts| [Use case 4: US 01.02.01](#01.02.01) |

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="010501">**01.05.01**</a> |
| Name | Add Records to Problems |
| Participating Actors|Problem Updater, Patient|
|Goal | Allow the patient to provide photos, a location, and a comment to their problem. |
|Trigger | Patient clicks "Add Record" button after opening a Problem. |
| Precondition |Patient has picked a Problem to have information added to it.|
| Postcondition|An "update data" task is created with status "awaiting". |
|Basic Flow| 1. Patient selects "Add Record". <br>

2. System displays choices of records the user may choose. <br>

3. Patient picks the record type they wish to add. <br>

4. System displays an input menu for that record type. <br>

5. Patient enters the record information and clicks save. <br>

6. System saves the newly added Record. |
|Alternative Flow| 5. Patient does not click save and instead hits back. <br>

5.1 System ignores added information and returns Patient to their viewed Problem. |
|Exception Flow| N/A |
|Related Artifacts| [Use case 1: US 01.01.01](#01.01.01)|

Record Details
==================

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="020101">**02.01.01**</a> |
| Name | View Records for Problem |
| Participating Actors|Problem Viewer, Patient, Care Provider|
|Goal | Allow the patient or care provider to view all records they submitted for a given problem. |
|Trigger | User clicks "View Records" button after opening a Problem. |
| Precondition | User has picked one a Problem to view information on and has permission to access the information. |
| Postcondition| The User is able to view all records for the selected Problem. |
|Basic Flow| 1. User clicks "View Records". <br>

2. System displays a list of the records with their respective identifier. |
|Alternative Flow| N/A |
|Exception Flow| 2. There are no records to show the Patient. <br>

2.1 In the space provided display "No Records for this Problem". |
|Related Artifacts| N/A |

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="020201">**02.02.01**</a> |
| Name |Add Records to Problems |
| Participating Actors|Record Recorder, Problem Updater, Patient|
|Goal | Allow the patient to add records of their condition to the problem. |
|Trigger | Patient clicks "Add Record" after opening a Problem. |
| Extends | [Use case 7: US 01.05.01](#01.05.01) |
| Precondition |Patient has picked a Problem to to add a record to and is on the detailed view of the Problem.|
| Postcondition|An update task with status "awaiting" is sent to notify the server of the new record. |
|Basic Flow| 1. Patient selects "Add Record". <br>

2. System displays choices of records the user may choose. <br>

3. Patient picks the record type they wish to add. <br>

4. System displays an input menu for that record type. <br>

5. Patient enters the record information and clicks save. <br>

6. System saves the newly added Record. |
|Alternative Flow| 5. Patient does not click save and instead hits back. <br>

5.1 System ignores added information and returns Patient to their viewed Problem. |
|Exception Flow| N/A |
|Related Artifacts| N/A |

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="020301">**02.03.01**</a> |
| Name | Record Geo-location |
| Participating Actors|Record Recorder, Patient|
|Goal | Allows the patient to provide a location of where the record was taken. |
|Trigger | Patient selects geo-location from the list of record types they can choose. |
| Precondition |Patient has account and has a record currently being modified.|
| Postcondition| The record contains a location the Patient provided. An update task is created, and the user is return to the add record subtype menu. |
|Basic Flow| 1. Patient selects geo-location. <br>
2. System displays a map. <br>
3. Patient selects the location they would like to record<br>
4. System drops pin on location to show selected location. <br>
5. User clicks ok. <br>
6. System updates location on record and adds it to the Problem. |
|Alternative Flow| 5. Patient clicks cancel. <br>
5.1 System returns Patient back to the record subtype menu with nothing recorded. |
|Exception Flow| 3. Patient does not select a location. <br>
3.1 System prompts user to input a valid location.|
|Related Artifacts| [Use case 7: US 01.05.01](#01.05.01) |

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="020401">**02.04.01**</a> |
| Name | Record Body Location |
| Participating Actors|Record Recorder, Patient|
|Goal | Allows the patient to provide a location on their body of where the Problem is. |
|Trigger | Patient is on the add record screen and clicks to set body location. |
| Precondition |Patient has account and has a record currently being modified.|
| Postcondition| The record contains a body location the Patient provided. |
|Basic Flow| 1. Patient clicks set body location. <br>

2. System displays a cut out of a person. <br>

3. Patient taps on the body location where they have the problem. <br>

4. System circles the choice to show Patient. <br>

5. Patient clicks ok to save. |
|Alternative Flow| 5. Patient clicks cancel. <br>

5.1 System does not record the location and returns user to previous menu. |
|Exception Flow| 3. Patient clicks on a location not on the body. <br>

3.1 A prompt telling the patient to select a proper location is displayed. |
|Related Artifacts| N/A |

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="020501">**02.05.01**</a> |
| Name | Add Title and Comment to Record|
| Participating Actors| Record Recorder, Patient|
|Goal | Allows the patient to provide a title and a comment to one of their records. |
|Trigger | Patient clicks on title and comment image in the "Add Record" window. |
| Precondition | Patient is currently in the process of adding a record.|
| Postcondition| The record contains a title and comment. |
|Basic Flow| 1. Patient clicks add title and comment. <br>

2. System displays an edit dialogue. <br>

4. Patient enters a title and description. <br>

5. System displays the text they entered. <br>

6. Patient clicks ok. <br>

7. System submits the title and comment for the current record and returns the Patient to the previous menu. |
|Alternative Flow| 6. Patient clicks on cancel. <br>

6.1 the information entered is discarded and the Patient is returned to the previous menu. |
|Exception Flow | 4. Patient leaves a box empty or it consists of spaces. <br>

4.1 System prompts Patient to enter a valid title and description, disables ok button until its valid.|
|Related Artifacts| N/A |

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="020601">**02.06.01**</a> |
| Name | Add Photo to Record |
| Participating Actors| Record Recorder, Patient|
|Goal | Allows the patient to provide a photo to one of their records. |
|Trigger | Patient clicks on Photo image in the "Add Record" window. |
| Precondition | Patient is currently in the process of adding a record and Patient provided camera permissions.|
| Postcondition| The record contains a photo. |
|Basic Flow| 1. Patient clicks add photo. <br>

2. System displays a multi-image upload view. <br>

4. Patient clicks "+" to add a photo. <br>

5. System opens camera. <br>

6. Patient takes a photo. <br>

7. System adds photo to the multi-viewer. <br>

8. Patient clicks on ok. <br>

9. System submits the photos for the current record and returns the Patient to the preivous menu. |
|Alternative Flow| 8. Patient clicks on cancel. <br>

8.1 the photos are removed Patient is returned to the previous menu. <br>

8. Patient clicks on "+" again. <br>

8.1 Goto step 5. |
|Exception Flow | 5. Patient did not provide camera permissions. <br>

5.1 System displays that it cannot take photos without the permission and requests the Patient for it. <br>

5.2 if the Patient ignores it, return to the previous menu. <br>

8. Patient did not take any photos. <br>

8.1 System returns to the previous menu and ignores photo.|
|Related Artifacts| N/A |

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="020701">**02.07.01**</a> |
| Name | Add Care Provider Comment Record to Problem |
| Participating Actors| Record Recorder, Care Provider|
|Goal | Allows a Care Provider to provide a comment to a Patients record. |
|Trigger | Care Provider clicks "Add Comment Record" |
| Precondition | Care Provider has permission for a Problem and is currently looking at it iun the detailed view.|
| Postcondition| The Problem has a comment record added to it. An update task is created with status "awaiting". |
|Basic Flow| 1. Care Provider clicks "Add Comment Record" <br>

2. System displays a comment record creator. <br>

3. Care Provider enters title and comment. <br>

4. System displays entered text in the boxes. <br>

5. Care Provider clicks ok. <br>

6. System creates a record for only the comment and then updates the Problem. |
|Alternative Flow| 5. Care Provider clicks on cancel. <br>

5.1 The input is discarded and the Care Provider is returned to the Problem detailed view. |
|Exception Flow | 3. Care Provider leaves fields empty. <br>

3.1 System prompts Care Provider to enter a valid title and comment. Disables ok button until its valid. |
|Related Artifacts| [Use case 12: US 02.05.01](#02.05.01) |

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="020801">**02.08.01**</a> |
| Name | Record Timestamp |
| Participating Actors| Record Recorder, Patient|
|Goal | Record the timestamp of when the record was created. |
|Trigger | Patient clicks ok after creating a new record. |
| Precondition | Patient has filled out a valid record and clicked "save" to add it to a Problem.|
| Postcondition| The record will contain a timestamp of when it was created. |
|Basic Flow| 1. Patient clicks save. <br>

2. System records the date and time and adds it to the currently being added record.       |
|Alternative Flow| N/A |
|Exception Flow | N/A |
|Related Artifacts| N/A |

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="020901">**02.09.01**</a> |
| Name | Consistent Photo Helper |
| Participating Actors| Record Recorder, Patient|
|Goal | Help the Patient take consistent photos of the same location. |
|Trigger | Patient is taking photos of the same Problem location. |
| Precondition | Patient has taken a photo of the location before. System has been granted camera permissions. |
| Postcondition| The Patient will have consistent photos of the same location. |
|Basic Flow| 1. Patient goes to record a photo. <br>

2. System displays camera, alongside image of body location Patient provided previously. |
|Alternative Flow| N/A |
|Exception Flow | 2. System has not been granted camera permissions.<br>

2.1 System notifies user that it requires camera permissions to continue and returns to previous screen. |
|Related Artifacts| [Use case 13: US 02.06.01](#02.06.01) |

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="021001">**02.10.01**</a> |
| Name | Slideshow Mode |
| Participating Actors| Patient/Care Provider, Problem Viewer, Slideshow Manager|
|Goal | Display a slideshow of all photos taken for a given record. |
|Trigger | User clicks on view attacked photos on a record. |
| Precondition | Record has photos associated with it and the User has permission to view Problem. |
| Postcondition| The Problems photos will be displayed in a slideshow to demonstrate to the Care Provider the changes. |
|Basic Flow| 1. User selects record. <br>

2. System displays record in detail. <br>

3. User clicks on the slideshow button. <br>

4. System displays all photos to record with options to go to the next photo or back to a previous one. |
|Alternative Flow| N/A |
|Exception Flow | 4. There are no photos associated with the record. <br>

4.1 System tells user there are no photos associated with the record and returns user to previous screen. |
|Related Artifacts| [Use case 13: US 02.06.01](#02.06.01) |

User Profile
==================

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="030101">**03.01.01**</a> |
| Name | Create Patient Account |
| Participating Actors|User(s)|
|Goal | Allows the patient to create a user profile with their email address of choice and phone numbers (home, mobile etc) |
|Trigger | Patient clicks the 'create account' button. |
| Precondition |Patient must provide their name, a username, password, and their contact info.|
| Postcondition| An account with the patient's unique username and contact info is made. |
|Basic Flow| 1. Patient clicks the 'sign up' button, and are brought to the 'sign up' menu. <br>

2. Patient gives their name, username, password, confirm password, and contact info to the required fields. <br>

2.1. An optional field prompts the patient to select a profile picture. <br>

2.2 Patient is brought to a new menu where a photo can be selected. Patient is chooses a photo. <br>

2.3 Patient is brought back to the 'sign up' menu where the selected photo has been added to the field. <br>

3. Patient clicks the 'create account' button. <br>

4. System sends a message to the patient notifying them that their account has been created. <br>

5. Patient is brought back to the main menu, where they are logged in to their newly created account. |
|Alternative Flow| USER DOES NOT SELECT A PHOTO <br>

2. Patient gives their name, username, password, confirm password, and contact info to the required fields, but no photo is selected for the optional field. <br>

3. Patient clicks the 'create account' button. <br>

4. System sends a message to the patient notifying them that their account has been created. <br>

5. Patient is brought back to the main menu, where they are logged in to their newly created account. <br>

USER CANCELS <br>

2. At some point while filling in the required fields, the patient decides not to create a new profile. <br>

3. User clicks the 'cancel' button. <br>

4. Patient is brought back to the 'login' menu. |
|Exception Flow| REQUIRED FIELDS ARE NOT FILLED IN PROPERLY <br>

3. Patient selects 'create account button' <br>

3.1 Patient is notified about required fields that are not filled in or in the wrong format <br>

3.2 Patient fills out required fields again and returns to step 3. <br>

USERNAME IS ALREADY TAKEN <br>

3. User selects 'create account button' <br>

3.1 Patient is notified that their chosen username already exists, and must enter a different one. <br>

3.2 Patient enters a different username and returns to step 3. <br>

PHOTO IS TOO LARGE <br>

2. Patient gives their name, username, password, confirm password, and contact info to the required fields. <br>

2.1. An optional field prompts the patient to select a profile picture. <br>

2.2 Patient is brought to a new menu where a photo can be selected. Patient is chooses a photo that is larger than 65536 bytes. <br>

2.3 Patient is brought back to the 'sign up' menu where a message is given stating that their chosen photo was too large and must try again. <br>

2.4 User is given the option to choose another photo, and is returned to step 2. |
|Related Artifacts| N/A |

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="030201">**03.02.01**</a> |
| Name | Edit account Details |
| Participating Actors|User(s)|
|Goal | Allow the patient to update their contact information and profile picture |
|Trigger | Patient clicks the 'edit account details' button. |
| Precondition |Patient must be logged into their account|
| Postcondition| Patient's contact info is updated upon returning to the main menu |
|Basic Flow| 1. Patient clicks the 'my account button' and is brought to a menu displaying the patient's account information. <br>

2. The patient clicks the 'edit account details' button <br>

3. The patient's contact info will now be available to edit in their respective fields, and the patient's will now be able to select a different profile picture. <br>

4. The patient updates their contact info by making changes to the field. <br>

5. The patient changes their profile picture. <br>

6. The patient clicks the 'save changes' button. <br>

7. The user's new information is recorded, and message is given stating that the user's changes have been saved, The patient remains on the account menu. |
|Alternative Flow| USER DOES NOT UPDATE THEIR PROFILE PICTURE <br>

4. The patient updates their contact info by making changes to the field. <br>

6. The patient clicks the 'save changes' button. <br>

7. The user's new information is recorded, and message is given stating that the user's changes have been saved, The patient remains on the account menu. <br>

USER DOES NOT CHANGE THEIR CONTACT INFO <br>

5. The patient changes their profile picture. <br>

6. The patient clicks the 'save changes' button. <br>

7. The user's new information is recorded, and message is given stating that the user's changes have been saved, The patient remains on the account menu. THE USER CANCELS THEIR CHANGES <br>

3. The patient's contact info will now be available to edit in their respective fields, and the patient's will now be able to select a different profile picture. <br>

3.1 The patient changes their contact info. <br>

3.2 The patient updates their profile picture. <br>

4. The patient clicks the 'cancel changes' button <br>

5. The changes the user made are not saved in the account, and the old information is displayed on screen. The patient cannot edit this information until they click the 'edit account details' button |
|Exception Flow| REQUIRED FIELDS ARE NOT FILLED IN PROPERLY <br>

6. Patient clicks the 'save changes' button<br>

6.1 Patient is notified about required fields that are not filled in or in the wrong format <br>

6.2 Patient fills out required fields again and returns to step 5. <br>

PHOTO IS TOO LARGE <br>

5. The patient changes their profile picture to a picture that is larger than 65536 bytes. <br>

5.1. The patient is brought back to the 'edit account details' menu where a message is given stating that their chosen photo was too large and must try again. <br>

5.2 Patient is given the option to select a new photo, and is returned to step 5 of basic flow |
|Related Artifacts| [Use case 12: US 03.01.01](#03.01.01) |

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="030301">**03.03.01**</a> |
| Name | Display Contact Info Of Username |
| Participating Actors| User|
|Goal | Display the contact info of account with selected username |
|Trigger | Patient clicks another patient's username |
| Precondition | Another patient's username is displayed to the patient |
| Postcondition| Contact info of the selcted patient is displayed on screen |
|Basic Flow|1. Patient clicks on another patient's username. <br>

2.Patient is brought to a new menu where the selected patient's username, profile picture, and contact info are displayed. <br>

3. The user clicks the 'back' button and is returned to the main menu. |
|Alternative Flow| N/A |
|Exception Flow | N/A |
|Related Artifacts| [Use case 18: US 03.01.01](#03.01.01) |

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="040101">**04.01.01**</a> |
| Name | Search For Problems |
| Participating Actors| Patient|
|Goal | Display list of problems including keywords/geo-location/body region specified by the patient |
|Trigger | Patient clicks 'search' button |
| Precondition | Patient has entered keywords/geo-location/body region |
| Postcondition| Problems are displayed on screen, if they contain keywords, are close to geo-location, or within body region |
|Basic Flow|1. System searches for problems containing inputted keywords, close to geo-location, or close to body region. <br>

2. System Displays list on screen <br>

3. System allows user to scroll through list and view solutions to each problem|
|Alternative Flow| NO SEARCH RESULTS
1. System searches for problems containing keywords/geo-location/body region, but cannot find any <br>

2. System displays a message stating that no search results were found|
|Exception Flow | N/A |
|Related Artifacts| N/A |

Patient Assigned
================

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="060101">**06.01.01**</a> |
| Name | List Current Patients|
| Participating Actors| Care Provider|
|Goal | Display list of patients care provider cares for |
|Trigger | Care provider clicks 'list patients' button|
| Precondition | Care provider has at least one patient |
| Postcondition| List of patients is displayed on screen |
|Basic Flow|1. Care provider clicks on the 'list patients' button. <br>

2. Care provider is brought to a new menu where a list of current patients. <br>

3. The care provider clicks the 'back' button and is returned to the main menu. |
|Alternative Flow| CARE PROVIDER HAS NO PATIENTS <br>
1. Care provider clicks on the 'list patients' button. <br>
2. System displays a message stating that the care provider has no patients. The care provider remains on the main menu. |
|Exception Flow | N/A |
|Related Artifacts| N/A |

Care Provider
=============

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="070101">**07.01.01**</a> |
| Name |Add Patients|
| Participating Actors| Care Provider|
|Goal | Add a new patient|
|Trigger | Care provider clicks 'add patient' button|
| Precondition | Care provider enters a valid patient username |
| Postcondition| Patient is added to the list of current patients |
|Basic Flow|1. Care provider clicks on the 'add patient' button. <br>

2. Care provider is brought to a new menu where they can enter a patient's username. <br>
3. The care provider enters a username
4. The patient with the entered username, along with all their info, is added to the list of current patients, and can be viewed in the 'list patients' menu |
|Alternative Flow| N/A |
|Exception Flow | INVALID USERNAME INPUT 3. The care provider enters a username <br>
4. A message is displayed stating that no patient with that username exists |
|Related Artifacts| [Use case 22: US 06.01.01](#06.01.01) |

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="070102">**07.01.02**</a> |
| Name |Browse Patient Problems|
| Participating Actors| Care Provider|
|Goal | View list of patient problems|
|Trigger | Care provider clicks patient's name in 'list patients' menu|
| Precondition | Care provider has at least one patient |
| Postcondition| Care provider can now see patient's problems |
|Basic Flow|1. Care provider clicks on the 'list patients' button. <br>

2. Care provider is brought to a new menu with a list of current patients. <br>
3. The care provider clicks on a patient's name
4. The patient's profile info, and list of problems are dipslayed on screen, if there are any recorded|
|Alternative Flow| N/A |
|Exception Flow | N/A |
|Related Artifacts| [Use case 22: US 06.01.01](#06.01.01) |

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="070103">**07.01.03**</a> |
| Name |Comment On Patient Problems|
| Participating Actors| Care Provider|
|Goal | Record a comment for a patient's problem|
|Trigger | Care provider clicks 'edit comment' button beside the patient's problem|
| Precondition | Patient has at least one problem |
| Postcondition| Comment has been recorded and can be viewd again later |
|Basic Flow|1. Care provider clicks on the 'list patients' button. <br>

2. Care provider is brought to a new menu where a list of current patients. <br>
3. The care provider clicks on a patient's name
4. The patient's profile info, and list of problems are dipslayed on screen, if there are any recorded <br>
5. Care provider clicks the 'edit comment' button <br>
6. Care provider edits their comment <br>
6.1 When a problem has been created, a comment with string value '' is created along with it <br>
7. The care provider clicks the 'submit' button <br>
8. The comment has been saved and can be viewed, or edited again|
|Alternative Flow| CARE PROVIDER CANCELS COMMENT EDIT <br>
6. Care provider edits their comment <br>
7. Care provider clicks the 'cancel' button <br>
8. The comment on the patient's problem remains the same as it was before edits were made |
|Exception Flow | N/A |
|Related Artifacts| [Use case 22: US 06.01.01](#06.01.01) |

Offline behavior
==================

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="080101">**08.01.01**</a> |
| Name | Syncing Offline Problem and Record Editing |
| Participating Actors|Patient|
|Goal | Allow the patient to edit problems and records offline, and sync them once they connect online. |
|Trigger | Patient disconnects from the network and edits problems/records. |
| Precondition |Patient must be logged into their account. Patient must be disconnected from network.|
| Postcondition| The patient's edits are synced after regaining connectivity. |
|Basic Flow| 1. While offline, patient adds or edits a problem and saves his/her changes. <br>

2. The patient adds a record and saves his/her changes. <br>

3. The patient re-connects to the network. <br>

3.1 The patient's changes are synced.|
|Alternative Flow| N/A |
<<<<<<< HEAD
|Exception Flow| <br>

NETWORK CONNECTIVITY LOST WHILE SYNCING <br>

3. The patient re-connected to the network, but connectivity was lost while syncing. <br>

3.1. The sync is cancelled. The patient's changes are still kept offline, and will be sync after connecting again. |
=======
|Exception Flow| NETWORK CONNECTIVITY LOST WHILE SYNCING <br>
3. The patient re-connected to the network, but connectivity was lost while syncing. <br>
3.1. The sync is cancelled. The patient's changes are still kept offline, and will be sync after connecting again. |
>>>>>>> 336fb9162a42b8c2fb619ef4a7c6bff748235c18
|Related Artifacts| [Use case 1: US 01.01.01](#01.01.01), [Use case 5: US 01.03.01](#01.03.01), [Use case 9: US 02.02.01](#02.02.01) |

Photographs
==============

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="090101">**09.01.01**</a> |
| Name | Add Photograph to Record |
| Participating Actors|Patient|
|Goal | Allow the patient to add a photo to a record. |
|Trigger | Patient clicks on the photo button when adding a record. |
| Precondition |Patient must be logged into their account.|
| Postcondition| The selected photo is added to the record. |
<<<<<<< HEAD
|Basic Flow| 1. Patient clicks the photo button on the add record screen. The add photo dialogue opens. <br>

2. The patient clicks on the + sign button. The add body photo prompt appears. <br>

2.1.1 The patient clicks on "Choose existing". The patient will be able to select a picture that is stored on their phone. <br>

2.1.2 The patient selects a picture. The picture is added to the list in the add photo prompt. <br>

2.2.1. The phone camera is opened. <br>

2.2.2 The patient takes a picture with the camera. The picture is added to the list in the add photo prompt. <br>

3. The patient clicks on "OK". A message is given stating that the user's changes have been saved. The patient remains on the add record menu. |
|Alternative Flow| USER CANCELS THEIR CHANGES <br>

3. The patient clicks on "CANCEL". A message is given stating that the user's changes have not been saved. The patient is remains on the add record menu. |
|Exception Flow| <br>

PHOTO IS TOO LARGE <br>

2.2. The patient tries to add a photo that is 65536 or more bytes in size. <br>

5.1. A message is given stating that the chosen photo was too large and the patient must try again. The patient is returned to the add photo prompt. |
=======
|Basic Flow| 1. Patient clicks the photo button on the add record screen. The add photo dialogue opens. <br>
2. The patient clicks on the + sign button. The add body photo prompt appears. <br>
2.1.1 The patient clicks on "Choose existing". The patient will be able to select a picture that is stored on their phone. <br>
2.1.2 The patient selects a picture. The picture is added to the list in the add photo prompt. <br>
2.2.1. The phone camera is opened. <br>
2.2.2 The patient takes a picture with the camera. The picture is added to the list in the add photo prompt. <br>
3. The patient clicks on "OK". A message is given stating that the user's changes have been saved. The patient remains on the add record menu. |
|Alternative Flow| USER CANCELS THEIR CHANGES <br>
3. The patient clicks on "CANCEL". A message is given stating that the user's changes have not been saved. The patient is remains on the add record menu. |
|Exception Flow| PHOTO IS TOO LARGE <br>
2.2. The patient tries to add a photo that is 65536 or more bytes in size. <br>
3. A message is given stating that the chosen photo was too large and the patient must try again. The patient is returned to the add photo prompt. |
>>>>>>> 336fb9162a42b8c2fb619ef4a7c6bff748235c18
|Related Artifacts| [Use case 13: US 02.06.01](#02.06.01) |

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="090102">**09.01.02**</a> |
| Name | Max Photos per Record |
| Participating Actors|Patient|
|Goal | The patient should be able to upload at least 10 photos per record. |
|Trigger | Patient uploads photos. |
| Extends | [Use case 31: US 09.01.01](#09.01.01) |
| Precondition |Patient must be logged into their account. |
| Postcondition|The patient can have at least 10 photos uploaded for a single record. |
<<<<<<< HEAD
|Basic Flow| 1. The patient opens the add photo dialogue. <br>

2. The patient adds a photo, using the regular process as described for US 09.01.01 <br>

3. The new photo is shown alongside the previously existing body photos in the add body photo dialogue. <br>

3.1. At least 10 body photos can be uploaded and attached to a single record. |
|Alternative Flow|N/A |
=======
|Basic Flow| 1. The patient opens the add photo dialogue. <br>
2. The patient adds a photo, using the regular process as described for US 09.01.01 <br>
3. The new photo is shown alongside the previously existing body photos in the add body photo dialogue. <br>
3.1. At least 10 body photos can be uploaded and attached to a single record. |
|Alternative Flow| N/A |
>>>>>>> 336fb9162a42b8c2fb619ef4a7c6bff748235c18
|Exception Flow| N/A |
|Related Artifacts|[Use case 13: US 02.06.01](#02.06.01)|

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="090201">**09.02.01**</a> |
| Name | View Record Photos |
| Participating Actors|Patient or Care Provider|
|Goal | Allow the patient to add a geo-location to a record. |
|Trigger | Patient clicks on the map button, either when adding a record or viewing a record. |
| Precondition |User must be logged into their account.|
| Postcondition| The geo-location associated with a record can be viewed. |
<<<<<<< HEAD
|Basic Flow| 1. The user clicks the photo button on the view record screen. The view photo dialogue opens. <br>

2.The user can scroll through all of the photos associated with the record. <br>

3. The user clicks outside of the dialogue to close it, and remains on the view record menu. |
|Alternative Flow| NO PHOTOS ARE ASSOCIATED WITH THE RECORD <br>

1. The photo button is greyed out, showing it cannot be selected. Nothing will happen if the user clicks on it. |
=======
|Basic Flow| 1. The user clicks the photo button on the view record screen. The view photo dialogue opens. <br>
2.The user can scroll through all of the photos associated with the record. <br>
3. The user clicks outside of the dialogue to close it, and remains on the view record menu. |
|Alternative Flow| NO PHOTOS ARE ASSOCIATED WITH THE RECORD <br>
1. The photo button is greyed out, showing it cannot be selected. Nothing will happen if the user clicks on it. |
>>>>>>> 336fb9162a42b8c2fb619ef4a7c6bff748235c18
|Exception Flow| N/A |
|Related Artifacts| [Use case 13: US 02.06.01](#02.06.01) |

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="090301">**09.03.01**</a> |
| Name | Max Photo Size |
| Participating Actors| Patient|
|Goal | The patient should not be able to upload photos that are 65536 or more bytes in size. |
|Trigger | Patient uploads a photo that is too large. |
| Extends | [Use case 13: US 02.06.01](#02.06.01), [Use case 38: US 11.01.01](#11.01.01) |
<<<<<<< HEAD
| Precondition |Patient must be logged into their account. |
| Postcondition|The patient cannot add a photo that is 65536 or more bytes in size. |
|Basic Flow| 1. The patient opens the add photo dialogue. <br>

2. The patient tries to add a photo that is 65536 or more bytes in size. <br>

5.1. A message is given stating that the chosen photo was too large and the patient must try again. The patient is returned to the add photo prompt.|
|Alternative Flow|N/A |
=======
| Precondition | Patient must be logged into their account. |
| Postcondition| The patient cannot add a photo that is 65536 or more bytes in size. |
|Basic Flow| 1. The patient opens the add photo dialogue. <br>
2. The patient tries to add a photo that is 65536 or more bytes in size. <br>
5.1. A message is given stating that the chosen photo was too large and the patient must try again. The patient is returned to the add photo prompt.|
|Alternative Flow| N/A |
>>>>>>> 336fb9162a42b8c2fb619ef4a7c6bff748235c18
|Exception Flow| N/A |
|Related Artifacts| N/A |

Geolocation and Maps
======================

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="100101">**10.01.01**</a> |
| Name | Add Geo-location |
| Participating Actors|Patient|
|Goal | Allow the patient to add a geo-location to a record. |
|Trigger | Patient clicks on the map button when adding a record. |
| Precondition | Patient must be logged into their account.|
| Postcondition| The selected geo-location is added to the record. |
|Basic Flow| 1. Patient clicks the map button on the add record screen. The map dialogue opens. <br>
2. The patient clicks a location on the map, and the location is shown as being selected. <br>
3. The patient clicks on "OK". A message is given stating that the user's changes have been saved. The patient is remains on the add record menu. |
|Alternative Flow| USER CANCELS THEIR CHANGES <br>
3. The patient clicks on "CANCEL". A message is given stating that the user's changes have not been saved. The patient is remains on the add record menu. |
|Exception Flow| N/A |
|Related Artifacts| [Use case 9: US 02.02.01](#02.02.01) |

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="100201">**10.02.01**</a> |
| Name | View Geo-location |
| Participating Actors|Patient or Care Provider|
|Goal | Allow the user to view a record's geo-location. |
|Trigger | User clicks on the map button when viewing a record. |
| Precondition | User must be logged into their account.|
| Postcondition| The geo-location associated with a record can be viewed. |
|Basic Flow| 1. User clicks the map button on the view record screen. <br>
2. The map dialogue opens. A marker is visible on the map at the record's associated geo-location. <br>
3. The user clicks outside of the dialogue to close it. The user remains on the view record menu. |
|Alternative Flow| NO GEO-LOCATIONS ARE ASSOCIATED WITH THE RECORD <br>
1. The map button is greyed out, showing it cannot be selected. Nothing will happen if the user clicks on it. |
|Exception Flow| N/A |
|Related Artifacts| [Use case 35: US 10.01.01](#10.01.01) |

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="100301">**10.03.01**</a> |
| Name | View All Geo-locations Associated with a Patient's Records |
| Participating Actors|Patient or Care Provider|
|Goal | Allow the patient to see all of the geo-locations associated with their records. |
|Trigger | User clicks on the map button when viewing the patient's profile. |
| Precondition | Patient must be logged into their account.|
| Postcondition| All of the geo-locations associated with the patient's records can be viewed. |
|Basic Flow| 1. User clicks the map button on the view profile screen. <br>
2. The map dialogue opens. A marker is shown in every geo-location associated with the patient's records. <br>
3.The user clicks outside of the map. The dialogue closes and the patient remains on the view profile screen. |
|Alternative Flow| N/A |
|Exception Flow| N/A |
|Related Artifacts| [Use case 35: US 10.01.01](#10.01.01) |

Body-locations
================

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="110101">**11.01.01**</a> |
| Name | Add Body Photos |
| Participating Actors|Patient|
|Goal | Allow the patient to upload body photos. |
|Trigger | Patient chooses to manage their body photos, either when viewing their profile or on the post-login prompt. |
| Precondition |Patient must be logged into their account.|
| Postcondition| Patient's body photos are updated upon closing the add body photo prompt. |
<<<<<<< HEAD
|Basic Flow| 1. Patient logs in, or clicks the stick figure button when viewing their profile. The body photo addition dialogue appears. <br>

2. The patient clicks on the + sign button. The add body photo prompt appears. <br>

2.1.1 The patient clicks on "Choose existing". The patient will be able to select a picture that is stored on their phone. <br>

2.1.2 The patient selects a picture. The picture is added to the list in the add body photo prompt. <br>

2.2.1. The phone camera is opened. <br>

2.2.2 The patient takes a picture with the camera. The picture is added to the list in the add body photo prompt. <br>

3. The patient clicks on "OK". A message is given stating that the user's changes have been saved. The patient is taken to the main menu, or remains on the profile menu. |

|Alternative Flow| USER HAS NOT LOGGED IN BEFORE <br>

1.1 After logging in, the patient is given a welcome prompt that asks whether they want to add custom body pictures. <br>

1.2 The patient clicks 'Yes' in the prompt and the body photo addition dialogue appears. <br>

USER CANCELS THEIR CHANGES <br>

3. The patient clicks on "CANCEL". A message is given stating that the user's changes have not been saved. The patient is taken to the main menu, or remains on the profile menu. |

|Exception Flow| PHOTO IS TOO LARGE <br>

2.2 The patient tries to add a body photo that is 65536 or more bytes in size. <br>

2.3 The patient is brought back to the add body photo prompt, and a message is given stating that their chosen photo was too large and must try again. |
=======
|Basic Flow| 1. Patient logs in, or clicks the stick figure button when viewing their profile. The body photo addition dialogue appears. <br>
2. The patient clicks on the + sign button. The add body photo prompt appears. <br>
2.1.1 The patient clicks on "Choose existing". The patient will be able to select a picture that is stored on their phone. <br>
2.1.2 The patient selects a picture. The picture is added to the list in the add body photo prompt. <br>
2.2.1. The phone camera is opened. <br>
2.2.2 The patient takes a picture with the camera. The picture is added to the list in the add body photo prompt. <br>
3. The patient clicks on "OK". A message is given stating that the user's changes have been saved. The patient is taken to the main menu, or remains on the profile menu. |
|Alternative Flow| USER HAS NOT LOGGED IN BEFORE <br>
1.1 After logging in, the patient is given a welcome prompt that asks whether they want to add custom body pictures. <br>
1.2 The patient clicks 'Yes' in the prompt and the body photo addition dialogue appears. <br>
USER CANCELS THEIR CHANGES <br>
3. The patient clicks on "CANCEL". A message is given stating that the user's changes have not been saved. The patient is taken to the main menu, or remains on the profile menu. |
|Exception Flow| PHOTO IS TOO LARGE <br>
2.2 The patient tries to add a body photo that is 65536 or more bytes in size. <br>
2.3 The patient is brought back to the add body photo prompt, and a message is given stating that their chosen photo was too large and must try again. |
>>>>>>> 336fb9162a42b8c2fb619ef4a7c6bff748235c18
|Related Artifacts| [Use case 12: US 03.01.01](#03.01.01) |

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="110201">**11.02.01**</a> |
| Name | Body Location References |
| Participating Actors|Patient|
|Goal | Allow a patient to associate a body location with a point location on a body photo. |
|Trigger | Patient clicks the stick figure button on the add record screen or view record screen. |
| Precondition |Patient must be logged into their account.|
| Postcondition| The record is associated with a point location on a body photo. |
|Basic Flow| 1. Patient clicks the stick figure button and the body location dialogue appears. <br>
1.1 If a point location is already associated with the record, this location is initially selected. <br>
2. The patient selects a point location on a body photo. <br>
3. The patient clicks on "OK". A message is given stating that the user's changes have been saved. The patient remains on the add record or view record menu. |
|Alternative Flow| USER CANCELS THEIR CHANGES <br>
3. The patient clicks on "CANCEL". A message is given stating that the user's changes have not been saved. The patient remains on the add record or view record menu. |
|Exception Flow| USER DOES NOT SELECT A POINT LOCATION <br>
3. Patient clicks on "OK". <br>
3.1 The patient is notified that no point location has been set, and returns to step 3. |
|Related Artifacts| [Use case 9: US 02.02.01](#02.02.01) |

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="110301">**11.03.01**</a> |
| Name | Max Body Photos|
| Participating Actors|Patient|
|Goal | The patient should be able to upload multiple body photos. |
|Trigger | Patient uploads body photos. |
| Extends | [Use case 39: US 11.01.01](#11.01.01) |
| Precondition |Patient must be logged into their account. Patient already has at least one body photo.|
| Postcondition|The patient can have multiple body photos uploaded. |
|Basic Flow| 1. The patient opens the body photo addition dialogue <br>
2. The patient adds a body photo, using the regular process as described for US 11.01.01 <br>
3. The new body photo is shown alongside the previously existing body photos in the add body photo dialogue |
|Alternative Flow| N/A |
|Exception Flow| N/A |
|Related Artifacts|[Use case 12: US 03.01.01](#03.01.01)|

| TYPE | DESCRIPTION|
| ------------------ |-------------------------------------------------------|
| ID | <a name="110401">**11.04.01**</a> |
| Name | Point Location Indicator |
| Participating Actors|Patient|
|Goal | Allow a patient to see a point location on a body location picture as associated with a record's body location. |
|Trigger | Patient clicks the stick figure button on the add record screen or view record screen. |
| Extends | [Use case 39: US 11.02.01](#11.02.01) |
| Precondition |Patient must be logged into their account. |
| Postcondition| The record's associated point location is visible on on a body photo. |
|Basic Flow| 1. Patient clicks the stick figure button and the body location dialogue appears. <br>
1.1 If a point location is already associated with the record, a red asterix is shown in this location. <br>
2. The patient selects a point location on a body photo. The red asterix is moved to this location to show that the point location has changed. <br>
3. The patient closes the dialogue by clicking "OK" or "CANCEL". The patient remains on the add record or view record menu. |
|Alternative Flow| N/A |
|Exception Flow| N/A |
|Related Artifacts| [Use case 9: US 02.02.01](#02.02.01) |
