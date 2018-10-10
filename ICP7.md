Create the table
![](https://github.com/stefanista/ICP/blob/master/ICP7/createTable.png)

Copy data from the csv file into the table
![](https://github.com/stefanista/ICP/blob/master/ICP7/copyData.png)

Select the employee id, employee name, job title, and hire date from the employees table.

Select employee_id, lastname, jobtitle, hiredate from employees;
![](https://github.com/stefanista/ICP/blob/master/ICP7/q1.png)

Select the employee name and salary from the employees table when the employee is a Clerk.

Select lastname, salary from employees where jobtitle = 'Clerk' allow filtering;
![](https://github.com/stefanista/ICP/blob/master/ICP7/q2.png)

Select the employee name, job title, and salary from the employees table who were hired on 2/8/1986 and allow filtering so that it filters by that hire date.

Select lastname, jobtitle, salary from employees where hiredate = '1986-08-02' allow filtering;
![](https://github.com/stefanista/ICP/blob/master/ICP7/q3.png)

Select the employee name and salary from the employees table.

Select lastname, salary from employees;
![](https://github.com/stefanista/ICP/blob/master/ICP7/q4.png)

Select the department and department number from the employees table when the department number is greater than 20 and allow it to filter by the department number. 

Select department, departmentno from employees where departmentno >= 20 allow filtering;
![](https://github.com/stefanista/ICP/blob/master/ICP7/q5.png)

Select the employee name, salary, and their manager from the employees when their salary is $200 and allow it to filter by the salary.

Select lastname, salary, manager from employees where salary = 200 allow filtering;
![](https://github.com/stefanista/ICP/blob/master/ICP7/q6.png)