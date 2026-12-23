# Data Dictionary

## Overview

This document describes the fields available in the HR Analytics dataset used for the HR Analytics Dashboard project.

The dataset contains employee information, demographics, job characteristics, satisfaction levels, and attrition status.

## 1. Employee Information

| Column | Description |
|---|---|
| Employee Number | Unique employee identification number. |
| emp no | Employee identifier label. |
| Employee Count | Employee count value used for aggregation. |
| Age | Employee age. |
| Gender | Employee gender. |
| Marital Status | Employee marital status. |
| Over18 | Indicates whether the employee is over 18. |

## 2. Employment Information

| Column | Description |
|---|---|
| Department | Department where the employee works. |
| Job Role | Employee's job position or role. |
| Job Level | Employee's job level within the organization. |
| Business Travel | Employee's business travel frequency. |
| Over Time | Indicates whether the employee works overtime. |
| Years At Company | Number of years the employee has worked at the company. |
| Years In Current Role | Number of years in the current job role. |
| Years With Curr Manager | Number of years working with the current manager. |
| Years Since Last Promotion | Number of years since the last promotion. |
| Total Working Years | Total years of work experience. |
| Num Companies Worked | Number of companies the employee has previously worked for. |
| Training Times Last Year | Number of training sessions attended last year. |

## 3. Education Information

| Column | Description |
|---|---|
| Education | Employee's education level. |
| Education Field | Employee's field of education. |

## 4. Job Satisfaction and Work Environment

| Column | Description |
|---|---|
| Environment Satisfaction | Employee satisfaction with the work environment. |
| Job Satisfaction | Employee satisfaction with their job. |
| Job Involvement | Employee involvement in their work. |
| Relationship Satisfaction | Employee satisfaction with workplace relationships. |
| Work Life Balance | Employee's work-life balance rating. |
| Performance Rating | Employee performance rating. |

## 5. Compensation and Benefits

| Column | Description |
|---|---|
| Daily Rate | Employee daily rate value. |
| Hourly Rate | Employee hourly rate value. |
| Monthly Income | Employee monthly income. |
| Monthly Rate | Employee monthly rate value. |
| Percent Salary Hike | Percentage increase in salary. |
| Stock Option Level | Employee stock option level. |
| Standard Hours | Standard working hours. |
| Distance From Home | Distance between employee's home and workplace. |

## 6. Attrition Information

| Column | Description |
|---|---|
| Attrition | Indicates whether an employee has left the company. |
| CF_attrition label | Custom classification label for employee attrition status. |
| CF_current Employee | Custom indicator for current employee status. |
| CF_age band | Custom age group classification. |

## Notes

- Column names are documented according to the dataset structure.
- Fields prefixed with `CF_` represent custom or calculated fields in the dataset.
- Rating fields should be interpreted according to their original scale.
- Employee identifiers should be checked for uniqueness before being used in employee-level calculations.
- Descriptions should be verified against the original dataset source and its documentation.
