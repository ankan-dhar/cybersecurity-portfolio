# Apply Filters to SQL Queries

## Project Description

As a security professional at an organization, my job is to investigate security issues to help keep the system secure. I recently discovered potential security issues involving login attempts and employee machines. To investigate, I examined the organization's data in the `employees` and `log_in_attempts` tables, using SQL filters to retrieve records from these datasets and investigate the potential security issues. The steps below outline how I approached and completed this task.

## Retrieve After Hours Failed Login Attempts

A potential security incident was flagged involving login activity after normal business hours (after 18:00). Any failed login attempts occurring after this time needed to be pulled for investigation.

The following query filters for failed login attempts that occurred after business hours.

![Retrieve after hours failed login attempts](./retrieve-after-hours-failed-login-attempts.png)

The first part of the screenshot shows the query I ran, and the second part shows a portion of the results. This query selects all columns from the `log_in_attempts` table, then filters using a `WHERE` clause combined with the `AND` operator to apply two conditions at once: `login_time > '18:00'` restricts results to attempts after 6 PM, and `success = FALSE` restricts results to failed attempts only. Since `AND` requires both conditions to be true, a login attempt after hours that succeeded, or a failed attempt during business hours, would not appear in these results.

## Retrieve Login Attempts on Specific Dates

A suspicious event occurred on 2022-05-09. Any login activity that happened on that date or the day before needed to be investigated.

The following query filters for login attempts that occurred on these specific dates.

![Retrieve login attempts on specific dates](./retrieve-login-attempts-on-specific-dates.png)

The first part of the screenshot shows the query I ran, and the second part shows a portion of the results. This query selects all columns from the `log_in_attempts` table, then filters using a `WHERE` clause combined with the `OR` operator to check for either of two dates: `login_date = '2022-05-09'` and `login_date = '2022-05-08'`. Since `OR` was used, a record is included in the results if it matches either date condition, returning all login attempts from both 2022-05-09 and 2022-05-08.

## Retrieve Login Attempts Outside of Mexico

After investigating the organization's login data, a concern was raised about login attempts occurring outside of Mexico. These attempts needed to be pulled for investigation.

The following query filters for login attempts that occurred outside of Mexico.

![Retrieve login attempts outside of Mexico](./retrieve-login-attempts-outside-of-mexico.png)

The first part of the screenshot shows the query I ran, and the second part shows a portion of the results. This query selects all columns from the `log_in_attempts` table, then filters using a `WHERE` clause combined with the `NOT` operator to exclude Mexico from the results. I used `LIKE` with the pattern `MEX%` rather than an exact match, since the dataset records Mexico inconsistently as both `MEX` and `MEXICO`. The `%` wildcard in `LIKE` matches any number of additional characters, so `MEX%` catches both variations. Combined with `NOT`, the query returns every record where the country does not match this pattern, meaning all login attempts from outside Mexico.

## Retrieve Employees in Marketing

The team needed to update computers for certain employees in the Marketing department, requiring information on which employee machines to target.

The following query filters for employee machines belonging to Marketing employees in the East building.

![Retrieve employees in Marketing](./retrieve-employees-in-marketing.png)

The first part of the screenshot shows the query I ran, and the second part shows a portion of the results. This query selects all columns from the `employees` table, then filters using a `WHERE` clause combined with the `AND` operator to apply two conditions at once: `department = 'Marketing'` restricts results to the Marketing department, and `office LIKE 'East%'` restricts results to offices in the East building. I used `LIKE` with the `East%` pattern rather than an exact match, since the `office` column stores specific office numbers alongside the building name (e.g., `East-170`), and the `%` wildcard matches any number of characters following `East`. Since the `AND` was used, a record only appears in the results if both conditions are true — an employee in Marketing but a different building, or an employee in the East building but a different department, would not be included.

## Retrieve Employees in Finance or Sales

Machines for employees in the Finance and Sales departments needed a security update. Since a different update was required for these two departments, information was needed on employees from only Finance and Sales.

The following query filters for employee machines belonging to employees in the Finance or Sales departments.

![Retrieve employees in Finance or Sales](./retrieve-employees-in-finance-or-sales.png)

The first part of the screenshot shows the query I ran, and the second part shows a portion of the results. This query selects all columns from the `employees` table, then filters using a `WHERE` clause combined with the `OR` operator to check for either department: `department = 'Finance'` or `department = 'Sales'`. Since the `OR` was used, a record is included in the results if it matches either condition, returning every employee who belongs to Finance, Sales, or both criteria combined.

## Retrieve All Employees Not in IT

One more security update was needed for employees who are not in the Information Technology department. Information was needed on these employees first, to identify which machines to update.

The following query filters for employee machines belonging to employees outside the Information Technology department.

![Retrieve all employees not in IT](./retrieve-all-employees-not-in-it.png)

The first part of the screenshot shows the query I ran, and the second part shows a portion of the results. This query selects all columns from the `employees` table, then filters using a `WHERE` clause combined with the `NOT` operator to exclude a specific condition: `department = 'Information Technology'`. Since `NOT` was used, the query returns every record where this condition is false, meaning every employee whose department is anything other than Information Technology.

## Summary

As part of investigating potential security issues at my organization, I applied SQL filters across the `log_in_attempts` and `employees` tables to isolate the specific records needed for each task. Using the `AND`, `OR`, and `NOT` operators, I narrowed results ranging from failed after-hours logins to employees by department, combining conditions where multiple criteria needed to be true and separating them where only one needed to match. I also used `LIKE` with the `%` wildcard to handle inconsistent or partial data patterns, such as country name variations and office number formatting. Together, these queries provided the targeted information needed to investigate the login activity and coordinate the required employee machine updates.
