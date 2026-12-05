# (Project) Java Mini Applications

A small collection of Java application exercises, currently containing employee-management and banking examples.

## Source files

- `employee project/src/EmployeeProject.java`
- `employee project/src/Bankfinal1.java`

## Getting started

Install a JDK and open the employee project directory in a Java IDE. Review each source file and run its entry point independently.

These are educational examples, not production employee-management or banking systems. Their runtime behavior and input validation have not been independently verified.

## Application overview

| Application | Implemented operations | Storage |
| --- | --- | --- |
| Employee management | Add, list and search employee records by ID | In-memory ArrayList |
| Banking exercise | Select an example account, deposit, withdraw and display | In-memory array of three accounts |

The employee application separates Employee data from EmployeeManager operations. The banking exercise uses private account fields and a shared static bank code. Its withdrawal condition attempts to retain a minimum balance of INR 500.

## Run locally

```sh
cd "employee project/src"
javac EmployeeProject.java Bankfinal1.java
java EmployeeProject
# Or run the separate banking example:
java Bankfinal1
```

## Limitations and test cases

Records are lost when the process exits. Employee IDs are not checked for uniqueness, and numeric input is not robustly validated. The banking example uses floating-point amounts and does not reject negative deposits or withdrawals; it is not suitable for actual financial transactions. Test successful searches, missing IDs, invalid menu choices, minimum-balance boundaries and negative amounts before extending these examples.
