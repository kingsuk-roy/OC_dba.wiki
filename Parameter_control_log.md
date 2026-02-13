### Parameter files: 
Parameter files are the configuration file, stored all the initial settings and parameter how the database instance will operates.
There are two types of parameter files 1)spfile 2)pfile.

<img width="785" height="148" alt="image" src="https://github.com/user-attachments/assets/ddba8323-d2e3-4367-85ee-f01f3002b25a" />
 showing my database running with spfile, when any database instance startup at first it check spfile is there or not, if not there then check foe pfile and get started.

in startup process, there are three steps:

At first no-mount state there only check for parameter files, check for pfile or spfile if its missing not get start,. Read the parameter and instance turned into no-mount state.

If alter database into mount state there read all the control files, all the control files have to be the same content if any discerpency it will not start through error. In mount state we get to see all the dynamic view of database.

Again alter the database into open state then it will read all the datafiles.

<img width="830" height="332" alt="image" src="https://github.com/user-attachments/assets/ccce9d89-6ef2-4c65-a4cd-ce60f8a52c8e" />
