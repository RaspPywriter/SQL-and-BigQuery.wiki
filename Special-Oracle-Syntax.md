This page will focus on Oracle-specific syntax that won't work with MySQL
### ROWNUM
Returning a restricted number of results, in this case 5 rows:

SELECT * from <tablename>
WHERE ROWNUM <= 5;

You can't use ROWNUM = 5 due to how Oracle processes the request, however, if you only want one row returned you can use ROWNUM = 1.

