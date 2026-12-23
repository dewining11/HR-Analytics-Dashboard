# Business Rules

## Overview

This document describes the business rules and metric definitions used in the HR Analytics Dashboard.

The rules are based on the available fields in the HR Analytics dataset.

## Key Performance Indicators

### 1. Employee Count

Represents the total number of employees in the dataset.

Calculation:
- Sum of `Employee Count`.

### 2. Attrition Count

Represents the number of employees who have left the company.

Calculation:
- Count employees where `Attrition` = "Yes".

### 3. Attrition Rate

Represents the percentage of employees who have left the company compared to the total employee count.

Calculation:

`Attrition Rate = (Attrition Count / Employee Count) × 100`

### 4. Active Employees

Represents the number of employees who are currently working in the company.

Calculation:
- Sum of `CF_current Employee`.

### 5. Average Age

Represents the average age of employees.

Calculation:
- Average of `Age`.

## Dashboard Analysis Rules

### Attrition by Gender

Groups employee attrition by `Gender` to compare attrition between male and female employees.

### Department-wise Attrition

Groups employees who left the company by `Department`.

### Employee by Age Group

Groups employees based on the existing `CF_age band` field.

### Job Satisfaction by Job Role

Analyzes job satisfaction across different `Job Role` categories using `Job Satisfaction`.

### Education Field-wise Attrition

Groups employee attrition by `Education Field`.

### Attrition by Age and Gender

Examines employee attrition across age groups and gender categories.

## Notes

- All calculations should use the actual fields available in the dataset.
- Employee identifiers should be checked for uniqueness before using them for distinct employee counts.
- Existing calculated fields, such as `CF_age band`, `CF_attrition label`, and `CF_current Employee`, should be reviewed before creating duplicate calculations.
- Metric results should be validated in Tableau against the source dataset.
