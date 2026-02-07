# # **Oracle base vs Oracle home**

## Oracle home is the location where the Oracle application is installed. We can have multiple Oracle home location in one server.

## Oracle base is used for storing the binary files of the database. We can have multiple Oracle base location in one server. But the standard practice of oracle is to keep one oracle

**ORACLE BASE:**

<img width="613" height="262" alt="image" src="https://github.com/user-attachments/assets/1d5b01db-c064-4ffb-b8bb-3d4b8136d345" />

**One oracle base location can have multiple Oracle home location.**

**echo "$ORACLE_HOME";**

**echo "$ORACLE_SID";**

**If we have pfile not spfile.**

**Do a mv spfileprod.ora spdileprod.ora_2026-01-24**

**After that if we write show spfile in SQL prompt we can see that as the database has already started with spfile.**

**We can't create it as the database has already started with spfile.**

**Now of shutdown the database and start it again the we will see null as the spfile. It means my database has started with pfile not spfile.**

**The database would need at least either spfile or pfile to run.**

**Create spfile from pfile;**

**If both spfile and pfile got deleted then we can create them from the memory as they exist in the database memory when it got started.**

**Create spfile from memory;**

# **Process of starting up database:-**

**1. Startup no mount:-** In this state server reads the parameter file (by default it reads spfile, if it's not present then it will read pfile) and create the blank structure of System global area in memory. Parameter file has all the sizes of different parts of system global area. From there it creates them in memory. It starts all the background processes.**

**2. Startup mount: **alter database mount: reads control file. Parameter has their path. From there it will read the control files. If the multiple control files has different contents then the database will also not start. From there the server learns that what data files are present in database as the control files has the metadata of the data files.**

**Open state:- In open state server reads the data files. If any data file is missing physically which are written in control file then it will also not start. **

Shutdown immediate PS -ef | grep prod

<img width="992" height="247" alt="image" src="https://github.com/user-attachments/assets/9ab9c3ff-2468-4fc8-8dcd-85136d6b0669" />

**No output.**

**Startup no mount**

**PS -ef | grep prod**

<img width="605" height="716" alt="image" src="https://github.com/user-attachments/assets/0f8d8d1d-1d89-4053-82ed-d121a2cb6c3f" />

**Many output. Many processes of prod database.**

<img width="605" height="716" alt="image" src="https://github.com/user-attachments/assets/9f3350f4-126d-4db0-9aeb-032032f4a8c0" />

**All the background processes like log writer, checkpoint and database writer. DBWn there can be multiple the number states which number they are.**

# **Alter database mount;**

<img width="290" height="127" alt="image" src="https://github.com/user-attachments/assets/2f0e2152-3795-49c6-8973-b4e762a72cc8" />


**Mount state server read control file..**

**Alter database open;**

<img width="368" height="116" alt="image" src="https://github.com/user-attachments/assets/948bc857-5227-48be-bbf9-01349924c527" />


**Open state**

**Startup command has these 3 process run together.**

**Show parameter control_files;**

<img width="733" height="182" alt="image" src="https://github.com/user-attachments/assets/ad536837-296f-4278-92c5-be3e7832e2e9" />

**2 types of vew;**

**Dynamic view :- Taking data from control file. So the database even in mount state can show the data. Any view starting with v$ is a dynamic view.**

**Static view: Taking data from data file. So can only show the data when the database is in open state. Any view starting with dba_ is a static view.**

**desc v$datafile**

<img width="737" height="486" alt="image" src="https://github.com/user-attachments/assets/b9c1c8b3-5c55-4b93-af4d-a1b4053f70eb" />


**desc dba_data_file**

<img width="780" height="387" alt="image" src="https://github.com/user-attachments/assets/2b9d3223-42ce-48f3-92d8-1cbee81e09f9" />

**Select name, open_mode from v$database; Startup mount; Alter database open;**

**Select table_name from dict;**

**Select table_name from dict where table_name like 'v$%';**

****Log files:****

**Select member from v$logfile;**

**User present in my database:**

**Select username from dba_users:**

**Desc v$parameter; name, type, value (display these columns and see)**

**Select name, type , value from v$parameter;**

**Select name, type , value from v$parameter where lower(name) like 'process%'; show the process.**

**The value of processes is 300. It means 300 users can be connected at one time to the database.**

**Show parameter spfile;**

**Alter system set processes=400 scope=spfile;**

**Alter system set processes=400 scope=memory;**

**We always change the parameter at the demand of client. Some parameter change will not affect immediately. Some change required database restart.**

**Select name, type, value, ISSYS_MODIFIABLE from v$parameter where lower(name) like 'process%';**

**There are 3 values for ISSYS_MODIFIABLE:**

**False means the process needs restart of database to get the effect of changes.**

**Immediate means the changes will be done immediately.**

**Deferred means it will not require a database re-start just the session restart (log out and log in) to get in effect.**

**If someone comes to me and asks for a process change. Then first check the processbto find whether it needs a database restart to go in effect. If it needs a restart go to management and asks for their permission first for a downtime. (the server will be shutdown then). If the permission is granted then only restart the database.**

**Alter system set processes=400 scope=memory;**

**This change will only get affected after database restart.**