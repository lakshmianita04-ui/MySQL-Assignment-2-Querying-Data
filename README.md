# MySQL-Assignment-2-Querying-Data
Solution 

Distinct Values:
 A query to retrieve distinct salaries from the Employees table.
 select distinct salary from  Employees;
DISTINCT is used to identify distinct values.
 Alias (AS):
 Provide aliases for the "age" and "salary" columns as "Employee_Age" and "Employee_Salary", respectively.
 select salary as Employee_Salary,age as Employee_Age from Employees;
To give a temporary name to columns by displaying.
Where Clause & Operators:
Retrieve employees with a salary greater than ₹50000 and hired before 2016-01-01.
select * from Employees where salary>50000 and hire_date <' 2016-01-01';
Find the employee whose designation is missing and fill it with "Data Scientist".
set sql_safe_updates=0;
update Employees set designation ='Data Scientist' where emp_id is null;
update is used to modify values inserted in a table.
Sorting and Grouping Data:
ORDER BY:
Find employees sorted by department ID in ascending order and salary in descending order.
select * from Employees order by Departments_ID ,salary desc;
To arrange the rows in asc or desc order.
LIMIT:
Display the first 5 employees hired in the year 2018.
select * from Employees where hire_date between '2018-01-01'and '2018-12-31' limit 5;
To set a limit while filtering rows.
Aggregate Functions:
Calculate the sum of all salaries in the Finance department.
select Departments_ID,sum(salary) as salary from Employees where Departments_ID=7;

Find the minimum age among all employees.
select Departments_ID,min(age) as min_age from Employees group by Departments_ID;
select * from Employees;

GROUP BY:
List the maximum salary for each location.
GROUP BY is used for data summarisation.
select Location_ID, max(salary) as salary_location from Employees group by Location_ID;

Calculate the average salary for each designation containing the word 'Analyst'.
select designation,avg(salary) as av_salary from Employees where designation like '%Analyst%'group by Designation;
select * from employees ;
WHERE clause in GROUP BY: where clauses filter rows before grouping.like is used to pattern matching.
HAVING:
Find departments with less than 3 employees.
HAVING is used to filter rows after grouping.
select Departments_ID ,count(*) as emp_count from employees group by Departments_ID Having Count(*)<3;

Find locations with female employees whose average age is below 30.
select Location_ID,avg(age) as av_age from  employees where gender='F' group by Location_ID having avg(age)<30;

Joins:
Inner Join:
List employee names, their designations, and department names where employees are assigned to a department.
Joins are used to combine tables.inner join is used to returning rows from both table.
select Employees.Emp_name,Employees.designation,Departments.Departments_ID,Departments.Departments_name
from Employees
inner join Departments
on Employees.Departments_ID=Departments.Departments_ID;

Left Join:
List all departments along with the total number of employees in each department, including departments with no employees.
Left Join:
select Departments.Departments_ID,Departments.Departments_name,Count(Employees.Emp_ID )as empl_num
from Departments
left join Employees
on Employees.Departments_ID=Departments.Departments_ID
group by Departments.Departments_name;


Right Join:
Display all locations along with the names of employees assigned to each location. If no employees are assigned to a location, display NULL for employee name.
Right Join: Returns all rows from the second table and only matching the first table
select Location.Location_ID,Location.Location,Employees.Emp_name
from Employees
right join Location 
on Employees.Location_ID=Location.Location_ID;

