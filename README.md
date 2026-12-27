SWYNEX TECHNOLOGIES

VLSI DESIGN INTERNSHIP

README

Task 01 – Specify Logic

Organization: Swynex

Project: Digital Controller

Task Number: 01 – Specify Logic
---
1. Introduction

This README explains the work I completed for Task 01 – Specify Logic as part of the
Swynex VLSI Design Internship.

The main purpose of this task was to understand how a digital controller works by studying
the input signals and their corresponding expected outputs from the provided dataset.

I went through the given CSV files, studied the different input combinations, prepared a truth
table, and derived the Boolean expression based on the observed logic behaviour. I also
documented the clock and reset assumptions and prepared validation cases to check the
specified logic.


2. Source Files Provided

Before starting the task, I referred to the three files provided by Swynex. Each file helped me
understand a different part of the assigned work.

2.1 Practice Data – "practice-data.csv"
This file contains 16 sample records with six fields: "case_id", "reset", "enable", "input_a",
"input_b", and "expected_output".

I used this dataset to examine all the input combinations and understand how the expected
output changes according to the given inputs.

2.2 Data Dictionary – "data-dictionary.csv"

This file explains the meaning and purpose of each field used in the practice dataset.

I referred to it to understand the role of every input and output signal before preparing the
logic specification.

2.3 Validation Template – "validation-template.csv"

This file provides a standard format for recording validation cases.

It includes details such as test ID, test case, expected result, observed result, pass/fail
status, and supporting evidence. I used this template to organize the validation results
systematically.


3. Project Deliverables

As part of this task, I prepared three deliverables to document my understanding and the
work completed.

3.1 Truth Table – VLSI_Task01_Working

https://1drv.ms/x/c/727876fa921460bc/IQCdxioNiMVWSbrZPe6xdFhqAW4skE26wOAS_v6-6MCUvsA?e=DHXAQd

I prepared the truth table using all 16 input combinations from the supplied dataset. This
helped me clearly understand the conditions under which the output becomes HIGH or LOW.

I also used the truth table as the starting point for deriving the Boolean expression.

3.2 Clock and Reset Assumptions – Task01_Report

https://docs.google.com/document/d/1wlTpdX21EoQ3xeHllldQ3tZEs0TcX-1vqaQnXN1XoqQ/edit?usp=sharing

This report explains the reset behaviour observed from the dataset and documents the clock
and reset assumptions considered during the task.

I also mentioned the details that were not available in the given files instead of making
unsupported assumptions about the design.

3.3 Validation File

https://1drv.ms/x/c/727876fa921460bc/IQC9o5OVKSLYRY93TIxGu2IFAcoVwf7e6ZBgRp9goQpkkOo?e=EvfR5b

I prepared the validation file using the template provided by Swynex. It includes the selected
test cases, expected results, observed results, and their validation status.

I also identified the cases that need additional design information before their expected
behaviour can be confirmed.


4. Tools Used
I used the following tools to prepare and organize my task deliverables:

- Google Sheets: Used to prepare the truth table, examine input combinations, and organize
validation records.

- Google Docs: Used to write the clock and reset report and prepare the README
documentation.


5. Logic Specification

After carefully examining all 16 input combinations in the practice dataset, I identified the
relationship between the input signals and the expected output.

The Boolean expression obtained from the dataset is:
Y = R' · E · A · B

Where:
- Y – Expected output
- R' – Complement of Reset
- E – Enable signal
- A – Input A
- B – Input B
- · – AND operation

From this expression, I understood that the output becomes HIGH only when Reset is LOW
and all three signals (Enable, Input A, and Input B) are HIGH.

If Reset is HIGH or any one of the other input signals is LOW, the expected output remains
LOW.


6. Work Process Followed

I completed this task step by step to make sure that the logic specification was based on the
information provided.

1. First, I opened and reviewed the practice data and data dictionary files.

2. I understood the purpose of each input and output signal.

3. I examined all 16 input combinations and their expected outputs.

4. Based on the given data, I prepared the complete truth table in Google Sheets.

5. I observed the conditions under which the output changes between HIGH and LOW.

6. Using these observations, I derived the Boolean expression.

7. I documented the clock and reset assumptions in a separate report.

8. Finally, I prepared the validation records using the supplied template and organized all the
deliverables.

7. Assumptions

While preparing the logic specification, I considered the following assumptions based on the
available practice data:

- All input signals are considered binary, with values of either 0 or 1.

- The Boolean expression is derived from the 16 records provided in the practice dataset.

- When Reset is HIGH (1), the expected output is LOW (0).

- When Reset is LOW (0), the output becomes HIGH only when Enable, Input A, and Input B
are all HIGH.

- The clock frequency and active clock edge are not specified in the provided files, so I have
not assumed any particular values.


8. Limitations

During this task, I found that the provided dataset was sufficient to understand the basic
input-output relationship and derive the Boolean expression.

However, some design details were not available in the supplied files. These include:

- Clock frequency.

- Active clock edge (positive or negative).

- Whether the reset is synchronous or asynchronous.

- Reset timing requirements.

- Expected behaviour for missing or invalid input values.

Since these details were not specified, I have kept them undefined rather than making
assumptions that may not match the actual design requirements.


9. Validation Note

I prepared the validation records using the template supplied for this task.
The normal input combinations can be checked using the truth table and the derived
Boolean expression. However, cases involving missing or invalid inputs need additional
specifications before their expected results can be determined.

I have kept the validation status based on the checks actually performed. Cases that have
not been tested or do not have sufficient specifications are identified accordingly.


10. Conclusion

Through Task 01, I gained a better understanding of how to study a digital logic requirement
and convert it into a clear logic specification.

By working with the supplied practice dataset, I prepared the truth table, identified the input-
output relationship, and derived the corresponding Boolean expression. I also documented
the clock and reset assumptions, along with the limitations and validation cases.

Overall, this task helped me understand the initial stage of a digital controller design process
and provided a foundation for moving towards the next stages of the VLSI design workflow.
Prepared for: Swynex – VLSI Design Internship
Task: 01 – Specify Logic
