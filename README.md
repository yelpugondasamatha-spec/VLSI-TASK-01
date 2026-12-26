# VLSI-TASK-01
Swynex VLSI Design Internship – Task 01

SWYNEX

VLSI DESIGN INTERNSHIP

README

Task 01 – Specify Logic

Organization: Swynex

##Project: Digital Controller

##Task Number: 01 – Specify Logic

##1. Introduction

This README provides an overview of the work completed for Task 01 – Specify Logic as part of the Swynex VLSI Design Internship.

Main Objective: of this task was to study the supplied digital controller practice dataset, understand the relationship between the input signals and the expected output, and document the corresponding logic specification.


The work involved preparing a truth table, deriving the Boolean expression, documenting clock and reset assumptions, and recording validation cases.

##2. Source Files Provided

The following files were provided as part of the internship task and served as references throughout the work.


2.1 Practice Data – practice-data.csv

Contains 16 sample records with six fields: case_id, reset, enable, input_a, input_b, and expected_output. It was used to understand the input-output relationship and prepare the truth table.


2.2 Data Dictionary – data-dictionary.csv

Describes the fields used in the practice dataset and explains their purpose. It helped in understanding the meaning of each input and output column.


2.3 Validation Template – validation-template.csv

Provides the structure for recording validation cases, including test ID, test case, expected result, observed result, pass/fail status, and supporting evidence.


##3. Project Deliverables

The following three deliverables were prepared as part of Task 01. Each file covers a specific part of the assigned work.


3.1 Truth Table – VLSI_Task01_Working

Click here to view the Truth Table
https://docs.google.com/spreadsheets/d/1teXkDH_FJNWZ9yAztUvU7HseRRgnWnnYnG4L5x1KevU/edit?usp=sharing

Contains all 16 possible input combinations and their corresponding expected output values. It provides the basis for understanding the logic behaviour and deriving the Boolean expression.


3.2 Clock and Reset Assumptions – Task01_Report

Click here to view the Clock and Reset Report
https://docs.google.com/document/d/1ayE6hJGJWNsxU5ePHX4fU0WI5wvAQYnrMsS7qbuUQ-w/edit?usp=sharing


Documents the observed reset behaviour, clock assumptions, reset timing considerations, and limitations based on the information available in the supplied practice dataset.


3.3 Validation File

Click here to view the Validation File
https://docs.google.com/spreadsheets/d/11CCxut8oTdrIBDlEkpH6XLnClZMwv1BsZkwALetLwlk/edit?usp=sharing

Contains the selected validation cases, expected results, observed results, pass/fail status, and supporting evidence. Cases requiring additional specifications or implementation testing are identified accordingly.


##4. Tools Used


The following tools were used to prepare and organize the deliverables:

Google Sheets: Used to prepare the truth table and maintain the validation records.

Google Docs: Used to prepare the technical report and README documentation.


##5. Logic Specification

After reviewing all 16 input combinations in the supplied practice dataset, the following Boolean expression was derived:
Y = R' · E · A · B

Where:
Y – Expected output
R' – Complement of Reset
E – Enable
A – Input A
B – Input B
· – AND operation

The expression indicates that the output becomes HIGH only when Reset is LOW and Enable, Input A, and Input B are all HIGH.


##6. Work Process Followed

The task was completed through the following steps:

Reviewed the supplied practice data and data dictionary.

Examined all 16 input combinations and their corresponding expected outputs.

Prepared the truth table in Google Sheets.

Identified the input conditions required to produce a HIGH output.

Derived the Boolean expression from the truth table.

Documented the clock and reset assumptions in the technical report.

Prepared validation records using the supplied validation template.

Organized the completed deliverables and documented the work in this README.


##7. Assumptions

The following assumptions were considered while preparing the logic specification:

All input signals are treated as binary values, either 0 or 1.

The Boolean expression is derived from the supplied practice dataset.

When Reset is HIGH (1), the expected output is LOW (0).

When Reset is LOW (0), the output becomes HIGH only when Enable, Input A, and Input B are all HIGH.

No clock frequency or active clock edge has been assumed because these details were not provided.

##8. Limitations

The supplied practice data defines the logical relationship between the inputs and expected output. However, it does not provide information about clock frequency, active clock edge, reset timing, or whether the reset is synchronous or asynchronous.

The expected behaviour for missing or invalid input values is also not defined in the supplied specification.

Therefore, these details have been kept unspecified instead of introducing assumptions that are not supported by the provided files.


##9. Validation Note
Validation records were prepared using the supplied template.

The normal input condition can be checked against the truth table and Boolean expression. However, missing-input and invalid-input cases require additional design specifications before their expected behaviour can be confirmed.

Only checks supported by available evidence should be marked as passed. Cases that have not been tested are identified accordingly.


##10. Conclusion

Task 01 helped establish the basic logic specification for the digital controller using the supplied practice dataset.

The truth table and Boolean expression describe the expected input-output relationship, while the technical report records the clock and reset assumptions and the limitations of the available information.

The three prepared deliverables provide a structured record of the work completed and can serve as a reference for subsequent stages of the project.



