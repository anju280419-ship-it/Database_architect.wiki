# **What are control files**

* Control files is said to be heart of database.

* Control files are binary files which stores physical structure and state of the database.

* With the help of control files database structure are known.

## **Note**

* By default two control files control01.ctl and control02.ctl are created during database creation.

* Both control file will have same content at any point of time.

* During Database Startup, Database mounted means control files has been read.

## **What information does control file stores**

control files holds information about

1.Database Identity (database name and database creation data and time.)

2.metadata of all Data files

3.check point Information

4.Redo Log File Info

5.Archive Log History

6.Backup repository of physical files

7.Tablespace Information

8.Database Structure Metadata like: No of datafiles , No of redo logs

## **Why Control files are required**

* Control file are required to move from NOMOUNT to MOUNT state.

* Without the control file, the database cannot be mounted or opened.

## **Control files Location**

To know where control files are located

SHOW PARAMETER control_files;

## **How to check how many control files are present**

There are two ways to check how many control files are there

## **1. Using Parameter**

SHOW PARAMETER control_files;

## **2. Using Views (v$parameter)**

 SELECT 
    name, value, issys_modifiable 
 FROM v$parameter
 WHERE LOWER(name) LIKE 'control_files';

## **How to add control file (Database started using SPFILE)**

Parameter control_files is Static Parameter having ISSYS_MODIFIABLE = False hence Only SCOPE = SPFILE is allowed.
Using ALTER SYSTEM command you can modify parameter, changes parameter values will be saved inside SPFILE. In-order to apply changes we must restart database.

## **1. Create Directory where you want to store new control file**

mkdir /u01/ctrl

## **2. Add new control file path**

ALTER SYSTEM SET
  CONTROL_FILES = '/U01/app/oracle/oradata/PROD/control01.ctl', 
                  '/U01/app/oracle/oradata/PROD/control02.ctl',
                   'u01/ctrl/control03.ctl'
  SCOPE = SPFILE;

## **3. Restart Database**

 SHUTDOWN IMMEDIATE

## **4. Create new control file from existing control file**

 cp /u01/app/oracle/oradata/PROD/control01.ctl /u01/ctrl/control03.ctl

# To verify
 ls -l /u01/ctrl/

## **5. Restart Database**

 STARTUP

 # See Control file after startup

SHOW PARAMETER control_files;

**Note**

* **If we start database using PFILE then you will see only Default control files (2 count).**

* **Mismatch inside control files, then database will not move into MOUNT State**

* **At this point, We can match control files count inside PFILE by re-creating it from SPFILE**

CREATE PFILE FROM SPFILE

## **Scenario : Suppose after adding control file inside SPFILE Database Started using PFILE**

STARTUP PFILE = '/u01/app/oracle/product/19.0.0/dbhome_1/dbs/initprod.ora';

## Check if database is started using SPFILE or PFILE

SHOW PARAMETER SPFILE

**Note:**

* Since you added a new control file inside SPFILE and there is MISMATCH of control files count inside PFILE. Shutting down and again restart will throw an error because oracle will read old control files

## **How to fix**

Match the Number of Control files in both PFILE and SPFILE.

**1. Add new Control File.**

# Create PFILE

CREATE PFILE='/tmp/init.ora' FROM SPFILE;

# Create new control file from existing control file

 cp /u01/app/oracle/oradata/PROD/control01.ctl /u01/ctrl/control03.ctl

## **2. Shut Down then Restart**

SHUTDOWN IMMEDIATE

STARTUP

## Note:

* Database Mount Will shows Both PFILE and SPFILE have same control files.

## **How to add control file (Database started using PFILE)**

Suppose database is started using PFILE (Parameter file)

STARTUP PFILE='u01/app/oracle/product/19.0.0/dbhome_1/dbs/initprod.ora';

## **1. Check Current Control Files**

SHOW PARAMETER control_files

## **2. Shutdown Database**

SHUTDOWN IMMEDIATE

## **3. Copy Existing Control File to New Location**

Now physically create new control file

cp /u01/app/oracle/oradata/PROD/control01.ctl  /u01/ctrl/control03.ctl

## **4. Modify PFILE(Parameter file)**

Add File Path of new control file inside PFILE

vi /u01/app/oracle/product/19.0.0/dbhome_1/dbs/initprod.ora

  CONTROL_FILES = '/U01/app/oracle/oradata/PROD/control01.ctl', 
                  '/U01/app/oracle/oradata/PROD/control02.ctl',
                   'u01/ctrl/control03.ctl'

ESC + SHIFT + : wq   # Save file

## **5. Start Database**

STARTUP or
STARTUP PFILE = 'u01/app/oracle/product/19.0.0/dbhome_1/dbs/initprod.ora'
Note:

* Database mounted = Control files read successfully# ****