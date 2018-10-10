Create the table
![](https://github.com/stefanista/ICP/blob/master/ICP7/createTable.png)

Copy data from the csv file into the table
![](https://github.com/stefanista/ICP/blob/master/ICP7/copyData.png)

Select employee_id, lastname, jobtitle, hiredate from employees;
![](https://github.com/stefanista/ICP/blob/master/ICP7/q1.png)

Select lastname, salary from employees where jobtitle = 'Clerk' allow filtering;
![](https://github.com/stefanista/ICP/blob/master/ICP7/q2.png)

Select lastname, jobtitle, salary from employees where hiredate = '1986-08-02' allow filtering;
![](https://github.com/stefanista/ICP/blob/master/ICP7/q3.png)

Select lastname, salary from employees;
![](https://github.com/stefanista/ICP/blob/master/ICP7/q4.png)

Select department, departmentno from employee where departmentno >= 20 allow filtering;
![](https://github.com/stefanista/ICP/blob/master/ICP7/q5.png)

Select lastname, salary, manager from employees where salary = 200 allow filtering;
![](https://github.com/stefanista/ICP/blob/master/ICP7/q6.png)