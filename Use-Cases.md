All items marked "<b>DEPENDENT : ITEM </b>" are waiting for that element to be completed.

* [Use case 1: Related User Story: US 01.01.01](#1.01.01) Record Problem
* [Use case 2: Related User Story: US 01.01.02](#1.01.02) Problem Max Title Length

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
|Trigger | Patient enters 30 characters when adding or editing a Problem. |
| Precondition |Patient has account and is editing or creating a new Problem.|
| Postcondition|The Problems title is at least 30 characters long.   |
|Basic Flow| <b>DEPENDENT : UI DESIGN</b> |
|Alternative Flow|N/A |
|Exception Flow| <b>DEPENDENT : BASIC FLOW</b> |
|Related Artifacts| [Use case 1: US 01.01.01](#1.01.01)|
