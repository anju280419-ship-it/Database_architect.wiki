**DDL:**

**Create:**

Create table emp1

( empno number // if written like this then it will only allow value upto 13 digit number. As we don't need as many we will use number(3) ename char(10), Salary number (6) // or salary(6, 2) 6 is the number of digits allowed. 2 is the allowed decimal places. );

**With char(10)**

**Internally for each and every record or row it creates a space. With char 10 it will create 10 space. Each space is 1 byte. Now we store a data for example raj. This name will require 3 bytes(each character in a cell 1 byte). But the remaining 7 bytes space will be blank but it will be occupied by char 10. **

Now this space wastage is negligible. But for example in big enterprises if 7 byte is wasted for each record then thats a huge wastage as they have trillions of record.

**With varchar(10).**

**This will allocate 10 space also. After entering raj in that space the remaining blank 7 bytes will not occupied by varchar2. **

**But lets say after 4 months that data is changed to raj sharma. Now this will occupy the total 10 bytes which was originally allocated to the data. But if data more than 10 bytes were entered then it will show an error. **

**This is the difference between char and varchar. Char is static while varchar is dynamic. **

**With varchar2(10).**

**This will allocate 10 space also. After entering raj in that space the remaining blank 7 bytes will not occupied by varchar2. **

**But lets say after 4 months that data is changed to raj sharma. Now this will occupy the total 10 bytes which was originally allocated to the data. But if data more than 10 bytes were entered then it will show an error. **

**This is the difference between char and varchar2. Char is static while varchar is dynamic. **

With varchar a maximum of 2000 can be taken but with varchar2 4000 maximum can be taken.

**Create a table:-**

Create table emp1 ( empno number(3), ename varchar2(40), Salary number (6) );

<img width="409" height="222" alt="image" src="https://github.com/user-attachments/assets/1386b8eb-0af8-4316-9ba1-514c91f0a3e2" />

**Changing an existing table structure:-**

**Add a new column:-**

**Alter table emp1 add doj date;**

<img width="718" height="483" alt="image" src="https://github.com/user-attachments/assets/32e6647b-958c-41f2-819f-42b5147dd2a5" />

**A new column doj with datatype date is added. **

**Rename a column:-**

Alter table emp1 rename column salary to sal;

<img width="742" height="290" alt="image" src="https://github.com/user-attachments/assets/a22bbdc6-ad1b-4a8f-8b79-235a5584b0a8" />

******Remove a column:-******

**Alrer table emp1 drop column doj;**

<img width="727" height="265" alt="image" src="https://github.com/user-attachments/assets/0c5003b5-d17b-4a03-ae2e-d5b447f34001" /

****Added it again. ****

**Alter table add doj number(6);**

<img width="654" height="295" alt="image" src="https://github.com/user-attachments/assets/4fd6458f-9e56-458d-8200-a46a05508a5a" />

****But by mistake added it as number instaed of date. ****

**Modify the type of a column:-**

Alter table emp1 modify doj date;

image
The doj column again becomes date type.

For rename, drop column keyword will be used. (To remember easily)

image
DML:-
Insert data into a table:-
Insert into emp1 (empno, doj, ename, sal) values (1, to_date('10/06/2025', 'dd/mm/yyyy'), 'raj', 236585);
**In insert command we can give the order of column as we wish. **

image
Insert into emp1 (empno, ename, doj, sal) values (&id, '&name', to_date('&dt', 'dd/mm/yyyy'), %salary);
**This will ask the value from user not the programmer. **

image
**Then user can type r and copy the command multiple times and enter a large amount of values. **

image
** If you open another instance of the database (another putty instance) and try to see the data inserted into emp1 with select you can't see anything. But you can see the data into the old instance where you are working. Why is that?**

image
**Because we haven't save the changes made into the data. **

**To save the data, we need **

TCL:
Commit;
image
**After executing any DML we need to use commit (TCL) to save it. **

**After that we can see the data in another instance. **

Lets insert another value

image
Alter table emp1 add deptno number(4);

**Then added a new column. But without committing the new reocord and the altered table structure will show in the new instance **

image
Because DDL is auto commit. DML is not auto commit.
**Here after DML commit we used DDL. So it auto commited the changes without manually commiting it. **

Insert into emp1 (empno, ename) values (5, 'dominic');
**After this the rest 2 columns will have null value in that record. This is how we insert null. **

Update a record
Update em1 set sal = 55000;
**If this is the sql then it will update the field salary in all the records. **

Rollback;
**This TCL is like undo for windows in database. The changes make after the last commit it will undo the database upto the last commit. Committed changes cannon be rollback. **

Update emp1 set set sal =55000 where empno = 4;
**This will only changes the required row. **

image
Delete from emp1 where empno = 3
image image
**Will delete the maching records. **

Truncate table emp1;
**Will delete all the records from the table. **

Truncate is a DDL statement which is auto commit. This cannot be rollback.
Now lets create a script for creating a table.
**Exit the sql temporarily with ! **

Create a file and edit it. The file will have extension .sql
image
Write the create statement for a table

Then write the insert statement

(During writting insert if you dont write the columns in () then it will just insert in the default order so you will have to do it in default order.)

**Write a select statement. **

Now type exit and return to the sql. Then write

@/home/agnivo/filename.sql (@path of the file)

image
This will execute the script.

There are 3 types of constraints:
I. Primary key
2. Unique
3. Foreign key
**To restrict insertion of data into a field we use constraints. **

Constraint is use to restrict the entering of data in a field.

Primary key constraint and unique key constraint is both are almost same that both don't allow duplicate values. The only difference is that primary key constraint also don't allow null value which unique key constraint allow.
To create a primary key constraint during table creation:

create table emp1 ( empno number(3), ename varchar2(40), sal number(10, 2), constraint cname primary key (empno) );

cname is constraint name and it can be any name.

Remove a constraint:
alter table emp1 drop constraint cname;

Add a constraint after table creation:
alter table emp1 add contraint cname2 primary key (empno);

image image image image