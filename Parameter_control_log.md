# Parameter files: 
Parameter files are the configuration file, stored all the initial settings and parameter how the database instance will operates.
There are two types of parameter files 1)spfile 2)pfile.

<img width="785" height="148" alt="image" src="https://github.com/user-attachments/assets/ddba8323-d2e3-4367-85ee-f01f3002b25a" />

 showing my database running with spfile, when any database instance startup at first it check spfile is there or not, if not there then check for pfile and get started.

## Database startup process
in startup process, there are three steps:

1. At first no-mount state there only check for parameter files, check for spfile if its missing, then search for pfile and get started with pfile, if both found database will not start. Read the parameter and database instance turned into no-mount state.

2. After that alter database into mount state there read all the control files, all the control files have to be the same content if any miss match it will not start through error. In mount state we get to see all the dynamic view of database no static view available on that time.

3. Again alter the database into open state then it will read all the datafiles also get to see all the static and dynamic view both.

<img width="830" height="332" alt="image" src="https://github.com/user-attachments/assets/ccce9d89-6ef2-4c65-a4cd-ce60f8a52c8e" />

# Log files:
<img width="1011" height="545" alt="image" src="https://github.com/user-attachments/assets/5d0c0674-3013-4705-bdb6-1631a73b85ed" />

When any database created by default there three log file created with one member each group.

1. redo01.log
2. redo02.log
3. redo03.log

logfile also very important part in our database, all the redo entities getting stored there, at the time of instance recovery its help, SMON check in files whatever redo entities not written in control files and header of data files.
From the below images get to see the logfiles

<img width="929" height="616" alt="image" src="https://github.com/user-attachments/assets/3148c9f0-603c-4cf4-895f-269d894b4732" />

## From that two table adding both we can check our group, size, status, member path etc  

<img width="940" height="280" alt="image" src="https://github.com/user-attachments/assets/d3fb53b1-c35c-448a-b9a6-bf9686e32a45" />
<br><br>

## Now we will change the log sequence, manually we can change. 
<img width="940" height="365" alt="image" src="https://github.com/user-attachments/assets/4c37e7b3-6425-4a38-a2f6-f0de549be643" />
<br><br>
## From the archive list get to know my auto archive is enable or disable, we can change it. 
<img width="790" height="191" alt="image" src="https://github.com/user-attachments/assets/8d118b23-6a81-4956-a54f-e88a4cb9ef7f" />
<br><br>

## How we switch the log sequence, we can change it manually, first group 1 was current and sequence no 16 after log switch group 1 in active group 2 current status and sequence no 17.  

<img width="940" height="432" alt="image" src="https://github.com/user-attachments/assets/11487098-2f86-432f-80d4-d763ff37f8a8" />

## Adding the member in the group:  
### Reason for adding member in group for safety and instance recovery, if any disk fail we can get data from another, as in one group all member get same space and written exactly same content with two or three whatever members are there. One more thing each member in group path should be different then we get back the data if one disk damage if in same disk then hard to get back.  

<img width="306" height="267" alt="image" src="https://github.com/user-attachments/assets/54a9dc5b-afa8-4b7d-8fdd-dc2420a9ce9c" />

Here log group 1 two member are there member 1 and member 2, both same size, same content will store, but in different location.

<img width="940" height="342" alt="image" src="https://github.com/user-attachments/assets/50265c63-30f2-42ae-ba78-549dc3a2bb01" />

## Adding the new group 4, more group is required when DDL and DML is in very high frequent.  
<img width="940" height="290" alt="image" src="https://github.com/user-attachments/assets/14a32b6f-78e2-476c-b944-f3c6caede520" />
<br>
<br>
## For changing enable to disable or disable to enable database status should be in MOUNT state.
<img width="663" height="708" alt="image" src="https://github.com/user-attachments/assets/57e568c5-dcf4-4442-af38-0b54151a2801" />
<br><br>

<img width="628" height="553" alt="image" src="https://github.com/user-attachments/assets/cbae77df-68e3-4053-bf45-d8024e4ec228" />
<br>
## Different Method
<br><br><br><br>

### ### Creating control files:
<br>
Control file is the heart of our database, when any database created by default two control file created, but here below image already created one control file ago, we will create another control file for our safety as its more important, if control file got crash or maybe damage then we get back from that file, we will create that file in different path and different name.
<img width="820" height="307" alt="image" src="https://github.com/user-attachments/assets/861449f7-0334-4446-9a58-9bc5d101b8f4" />
<dr>

so here in google database have three control files and its running from spfile. Now we will create another control file. Created control file name control04.ctl, in different path saved that file for that created one directory /u01/app/oracle/ctl in this path.
<dr>
<img width="816" height="297" alt="image" src="https://github.com/user-attachments/assets/3e07b55a-a743-48ad-911f-f731e7737b26" />
<dr>

Creating the the path manually have to copy from control01 to control04
<img width="730" height="112" alt="image" src="https://github.com/user-attachments/assets/ad2107c7-bab8-483f-b67e-57b23735651a" />
<dr><dr>

**Now again startup the database now its showing the new created control file.**
<img width="820" height="411" alt="image" src="https://github.com/user-attachments/assets/b9ad6086-29bd-41dd-a5e0-552968819cc3" />


# Oracle Database Architecture (Starting process, parameter file, system views)

## What is Parameter File?

A parameter file is a file that stores the settings and configuration values of a database.

## It tells the database:

1. How much memory to use  
2. What the database name is  
3. How many users can connect  
4. Where important files are located  
5. How background processes should run  

## Parameter Files = Database Settings File  



kingsuk


 

