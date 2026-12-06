# HR People Analytics: Employee Retention & Job Satisfaction Insights

**Tools:** MySQL · PopSQL · Relational Database Design · Tableau  
**Portfolio:** [cristianorwood.com](https://cristianorwood.com)

---

## Executive Summary

**Business Objective:** Following an organization-wide dip in employee satisfaction scores, this project models and queries relational HR workforce data to uncover key drivers of employee engagement, compensation equity, business travel strain, and promotion bottlenecks.

### Relational Database Architecture (`MySQL`)
Raw HR CSV extracts were normalized into three relational tables joined on `EmployeeID`:

| Table | Primary Key | Key Attributes |
| :--- | :--- | :--- |
| **`hr`** | `EmployeeID` | `Emp_Name`, `Age`, `Department`, `JobRole`, `MonthlyIncome`, `YearsAtCompany`, `YearsSinceLastPromotion`, `TotalWorkingYears`, `BusinessTravel`, `DistanceFromHome`, `MaritalStatus`, `EducationField` |
| **`survey`** | `EmployeeID` | `JobSatisfaction`, `EnvironmentSatisfaction`, `WorkLifeBalance` |
| **`manager`** | `EmployeeID` | `PerformanceRating`, `JobInvolvement` |

---

## Exploratory SQL Analysis (20 Business Queries)

### 1. Workforce Demographics & Structure

**1. Retrieve the total number of employees in the dataset.**
```sql
SELECT COUNT(EmployeeID) AS Total_Employees
FROM hr;
```

**2. List all unique job roles in the dataset.**
```sql
SELECT DISTINCT JobRole
FROM hr;
```

**3. Find the average age of employees.**
```sql
SELECT ROUND(AVG(Age)) AS AVG_Age
FROM hr;
```

**4. Retrieve the names and ages of employees who have worked at the company for more than 5 years.**
```sql
SELECT Emp_Name, Age
FROM hr
WHERE YearsAtCompany > 5;
```

**5. Get a count of employees grouped by their department.**
```sql
SELECT Department, COUNT(EmployeeID) AS Number_of_Employees
FROM hr
GROUP BY Department;
```

**8. List employees who have `'Travel_Rarely'` as their `BusinessTravel` type.**
```sql
SELECT Emp_Name, BusinessTravel
FROM hr
WHERE BusinessTravel LIKE 'Travel_Rarely';
```

**9. Retrieve the distinct `MaritalStatus` categories in the dataset.**
```sql
SELECT DISTINCT MaritalStatus
FROM hr;
```

**12. Find the average distance from home for employees in each department.**
```sql
SELECT Department, AVG(DistanceFromHome) AS Avg_Distance
FROM hr
GROUP BY Department;
```

**16. Find employees who share the same `JobRole` and `MaritalStatus` (self-join).**
```sql
SELECT DISTINCT h1.Emp_Name, h1.JobRole, h1.MaritalStatus
FROM hr h1
INNER JOIN hr h2
  ON h1.JobRole = h2.JobRole
 AND h1.MaritalStatus = h2.MaritalStatus
 AND h1.EmployeeID != h2.EmployeeID;
```

**19. Retrieve the most common `EducationField` among employees.**
```sql
SELECT EducationField, COUNT(*) AS TotalCount
FROM hr
GROUP BY EducationField
ORDER BY TotalCount DESC
LIMIT 1;
```

---

### 2. Compensation & Performance Benchmarks

**7. Find the highest `MonthlyIncome` in the dataset.**
```sql
SELECT MAX(MonthlyIncome) AS Highest_Income
FROM hr;
```

**13. Retrieve the top 5 employees with the highest `MonthlyIncome`.**
```sql
SELECT Emp_Name, MonthlyIncome
FROM hr
ORDER BY MonthlyIncome DESC
LIMIT 5;
```

**17. List employees with the highest `TotalWorkingYears` who also hold a `PerformanceRating` of 4.**
```sql
SELECT Emp_Name, PerformanceRating, TotalWorkingYears
FROM hr
INNER JOIN manager ON hr.EmployeeID = manager.EmployeeID
WHERE PerformanceRating = 4;
```

---

### 3. Employee Satisfaction & Travel Impact

**6. List employees who have 'High' `JobSatisfaction` (score $\ge 4$).**
```sql
SELECT Emp_Name, JobSatisfaction
FROM hr
INNER JOIN survey ON hr.EmployeeID = survey.EmployeeID
WHERE survey.JobSatisfaction >= 4;
```

**15. List the employees with the highest (`4`) and lowest (`0`) `EnvironmentSatisfaction`.**
```sql
SELECT
  hr.Emp_Name,
  survey.EnvironmentSatisfaction,
  CASE survey.EnvironmentSatisfaction
    WHEN 0 THEN 'Lowest'
    WHEN 4 THEN 'Highest'
    ELSE 'Other'
  END AS SatisfactionLevel
FROM hr
INNER JOIN survey ON hr.EmployeeID = survey.EmployeeID
WHERE survey.EnvironmentSatisfaction IN (0, 4);
```

**18. Calculate the average `Age` and `JobSatisfaction` for each `BusinessTravel` tier.**
```sql
SELECT
  ROUND(AVG(Age)) AS AvgAge,
  ROUND(AVG(JobSatisfaction)) AS AvgJobSatisfaction,
  BusinessTravel
FROM hr
INNER JOIN survey ON hr.EmployeeID = survey.EmployeeID
GROUP BY BusinessTravel;
```

---

### 4. Tenure, Mobility & Promotion Velocity

**10. Get a list of employees with more than 2 years of work experience but less than 4 years.**
```sql
SELECT Emp_Name, TotalWorkingYears
FROM hr
WHERE TotalWorkingYears > 2
  AND TotalWorkingYears < 4;
```

**11. List employees across shared job roles (`HAVING` group filter).**
```sql
SELECT Emp_Name, JobRole
FROM hr
GROUP BY JobRole
HAVING COUNT(Emp_Name) > 1;
```

**14. Calculate the percentage of employees who received a promotion in the last year.**
```sql
SELECT SUM(YearsSinceLastPromotion = 1) * 100.0 / COUNT(*) AS Pct_Promoted_Last_Year
FROM hr;
```

**20. List the longest-tenured employees who have not yet received a promotion.**
```sql
SELECT Emp_Name, YearsAtCompany
FROM hr
WHERE YearsSinceLastPromotion = 0
ORDER BY YearsAtCompany DESC;
```

---

## Key Takeaways & Next Steps

* **Promotion Bottlenecks:** Identifying high-tenure contributors (`YearsAtCompany`) with zero recent promotions flags key retention risks for manager review.
* **Travel & Environment Segmentation:** Comparing `JobSatisfaction` across `BusinessTravel` tiers and isolating extreme `EnvironmentSatisfaction` scores enables targeted workplace interventions.
* **Visual Storytelling:** Query outputs feed into an interactive **Tableau** executive dashboard tracking satisfaction by department, tenure, and compensation band (available via [cristianorwood.com](https://cristianorwood.com)).
