DATASET DESCRIPTION



Data Privacy Notice: Due to institutional privacy regulations and data confidentiality agreements, the original student dataset cannot be publicly disclosed. Instead, a synthetic sample file (output\_data\_partial\_template.xlsx) with an identical schema is provided to demonstrate the data structure and allow reviewers to execute the code.



COLUMN DEFINITIONS



Below is the description of the features included in the dataset template:



\- Code (String): Unique anonymized identifier for each student.

\- A\_GPA (Float): The final Grade Point Average (GPA) obtained in Subject A.

\- A\_Status (Binary: 1 = Passed, 0 = Failed): The completion status of Subject A. Note that a student may still fail (0) even if their overall GPA exceeds the passing threshold (e.g., 5.0), due to failing a mandatory assessment component (score = 0) or being absent from the final exam, ....

\- A\_PRE\_PASSED (Binary: 1 = Eligible, 0 = Not Eligible): Prerequisite waiver status. Indicates whether a student who failed Subject A still achieved a minimum qualifying GPA to enroll in subsequent courses (e.g., Subject B) without delay. However, the student is still required to retake Subject A until passing it.

\- A\_ATTEMPT\_COUNT (Integer, >= 1): The total number of attempts (enrollments) a student has made for Subject A.



Note: Columns 2 through 5 (\*\_GPA, \*\_Status, \*\_PRE\_PASSED, \*\_ATTEMPT\_COUNT) follow the exact same naming convention and definitions for subsequent subjects (e.g., B\_\*, C\_\*, D\_\*, etc.).

