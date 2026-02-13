
# **What is parameter file**

**A parameter file is a file that stores the settings and configuration values of a database.**
# **It tells the database :**
**1. How much memory to use**

**2. what the database name is******

**3. How many users can connect**

**4. Where important files are located**

**5. How background processes should run**

# **Parameter Files = Database settings file**

**In Oracle Database When Oracle starts, it first reads the paramater file. If the parameter file is missing or incorrect the database will not start.**

#  Types of Perameter Files :

**1. PFILE  - It is a simple text file**

**2. SPFILE - It is a Binary file**

# **Process of starting up database:-**

**1. Startup no mount:- In this state server reads the parameter file (by default it reads spfile, if it's not present then it will read pfile) and create the blank structure of System global area in memory. Parameter file has all the sizes of different parts of system global area. From there it creates them in memory. It starts all the background processes.**

**2. Startup mount: alter database mount: reads control file. Parameter has their path. From there it will read the control files. If the multiple control files has different contents then the database will also not start. From there the server learns that what data files are present in database as the control files has the metadata of the data files.**

**3. Open state:- In open state server reads the data files. If any data file is missing physically which are written in control file then it will also not start.**

**Shutdown immediate PS -ef | grep prod**

<img width="992" height="247" alt="image" src="https://github.com/user-attachments/assets/79bf44f1-a452-4560-8144-5d3951fd77f2" />

No output. Only the process of the grep command.

Startup nomount

PS -ef | grep prod

<img width="605" height="716" alt="image" src="https://github.com/user-attachments/assets/d522f0a3-a55f-4dfc-bf0a-473f3d84646f" />

Many output. Many processes of prod database.

<img width="605" height="716" alt="image" src="https://github.com/user-attachments/assets/8c6bf885-85c8-4685-87f6-809920649a3f" />

All the background processes like log writer, checkpoint and database writer. DBWn there can be multiple the number states which number they are.

Alter database mount;

<img width="290" height="127" alt="image" src="https://github.com/user-attachments/assets/6f3933a8-bf82-4d7c-b11c-6f637f041e88" />

Mount state server read control file..

Alter database open;

<img width="290" height="127" alt="image" src="https://github.com/user-attachments/assets/d322d30d-2c5f-4879-a1c4-9724d2996a76" />

Open state

Startup command has these 3 process run together.

Show parameter control_files;

<img width="733" height="182" alt="image" src="https://github.com/user-attachments/assets/40cce1be-6a66-4243-82a5-f56e61804814" />

# **2 types of view;**

# **Dynamic view :- Taking data from control file. So the database even in mount state can show the data. Any view starting with v$ is a dynamic view.**

# **Static view: Taking data from data file. So can only show the data when the database is in open state. Any view starting with dba_ is a static view.**

# **CHANGE PARAMETER **

# **Show parameter spfile;**

**Alter system set processes=400 scope=spfile;**

**All the value written in dynamic view are taken from control files. And all the parameter values are written in parameter file. This command will change that value from 300 to 400. The scope spfile means that the change will be done in parameter spfile itself.**

**Alter system set processes=400 scope=memory;**

**We can also do that. This will not change the parameter value in the spfile itself but in the database memory. This means that the change will be in effect until the database keeps running. If the database restarts then in the time of restart the database will read the old value of the parameter written in the control file. So the change will be temporary.**

**Alter system set processes=400 scope=both;**

**We can also change them both at the same time.**

**We always change the parameter at the demand of client. Some parameter change will not affect immediately. Some change required database restart.**

**But in this case the scope memory will not work. This is why:**

Select name, type, value, ISSYS_MODIFIABLE from v$parameter where lower(name) like 'process%';

<img width="1384" height="171" alt="image" src="https://github.com/user-attachments/assets/5d6eb30e-5dfc-4777-b73b-5682aac4809c" />

# **How to know Downtime Required or not?**

Step 1:

SELECT name, ISSYS_modifiable From v$parameter Where name = 'parameter_name';

# **There are 3 values for ISSYS_MODIFIABLE:**

# **False means the process needs restart of database to get the effect of changes.**

# **Immediate means the changes will be done immediately.**

# **Deferred means it will not require a database re-start just the session restart (log out and log in) to get in effect.**

**so always check issys_modifiable column.**

**Step 1:**

**Show parameter processes;**

**step 2 :**

**Check if static or dynamic.**

**Step 3 and
# **Important: If someone comes to me and asks for a process change. Then first check the processbto find whether it needs a database restart to go in effect. If it needs a restart go to management and asks for their permission first for a downtime. (the server will be shutdown then). If the permission is granted then only restart the database.**

**Step 4 : Change parameter :**

**Alter system set processes=400 scope=spfile;**

**This change will only get affected after database restart.**

<img width="1436" height="785" alt="image" src="https://github.com/user-attachments/assets/3e084432-3a84-44d7-9152-646d2ec21038" />

**Because to change the value of parameter processes the database needs a restart anyway. So even if the change scope is in memory it will not take effect without restart. And a change in memory scope is temporary which is gone the moment the database restarts. So in this case the scope memory is useless. Scope memory will only work with those parameters whose issys_modifiable value is immediate**

<img width="1414" height="469" alt="image" src="https://github.com/user-attachments/assets/4d25bddd-8f1f-4a53-bf14-1860d02b1393" />