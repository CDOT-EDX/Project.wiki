### What data to use in order to predict student's future performance in the course

Data that is already provided by edX (in MySQL, db name: edxapp,table: courseware_studentmodule):
* **Number of Attempts** used by a student to answer a question.
Location (table_name.field): `courseware_studentmodule.state`. This field contains a JSON documents that summarizes student's answers submission. The value that we are interested in is `"attempts"` (integer value).
* **Student's grade** for a particular problem ( Location: `courseware_studentmodule.grade` ) in relation to **Max grade** possible for that problem ( Location: `courseware_studentmodule.max_grade` )
* **Time takes for a student to answer a question**:
The difference in time between the first attempt and the "correct" attempt.( Location: `courseware_studentmodule.created` and `courseware_studentmodule.modified` )  