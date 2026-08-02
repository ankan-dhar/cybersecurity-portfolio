# Apply Filters to SQL Queries

## Project Description

## Project Description

As a security professional at an organization, my job is to investigate security issues to help keep the system secure. I recently discovered potential security issues involving login attempts and employee machines. To investigate, I examined the organization's data in the `employees` and `log_in_attempts` tables, using SQL filters to retrieve records from these datasets and investigate the potential security issues. The steps below outline how I approached and completed this task.

## Retrieve After Hours Failed Login Attempts

A potential security incident was flagged involving login activity after normal business hours (after 18:00). Any failed login attempts occurring after this time needed to be pulled for investigation.

The following query filters for failed login attempts that occurred after business hours.

