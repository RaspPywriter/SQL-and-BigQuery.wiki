The following functions are in SQL and some (or all) of the other DB-specific languages. I am only considering these languages: Oracle, DB2, MySQL, SQL Server, PostgreSQL because those are the languages I have experience in and if no

#### Merge

This statement is used to conditionally insert, update, or delete records in a table depending on whether or not corresponding records exist. If a record exists, then update it, if not, insert it. 

##### Languages that have merge function: SQL Server, Oracle, DB2 

merge into emp_commission ec using (Select * for emp) emp 
  on (ec.empno-emp.empno)
when matched then
  update set ec.comm = 1000
  delete where (sal < 2000)
when not matched then
  insert (ec.empno,ec.ename,ec.deptno,ec.comm)
  values(emp.empno,emp.ename,emp.deptno,emp.comm)
