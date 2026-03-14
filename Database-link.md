## We called it as database link, user logged in with one server database, that database connected with other server database user will get data from there, no need to logged in that server database.
## At first I have logged in with one server and must have to create there listner and tnsp, by tnsp database will be internally connected.

We have to start the database, 
“netmgr” command we have create listner, here my listner name is “listener”
And tns name is “tnsprod”

<img width="940" height="415" alt="image" src="https://github.com/user-attachments/assets/5f239f67-843d-4d3a-a84a-47cf35206ea9" />

**then “lsnrctl” prompt will came then we have to put “start listener”**
<img width="806" height="458" alt="image" src="https://github.com/user-attachments/assets/e6623353-8716-4629-bcb6-8a62968b61c3" />

After that  from doller prompt we have to use command “tnsping tnsprod”(tns file name is tnsprod)
<img width="940" height="376" alt="image" src="https://github.com/user-attachments/assets/47c6a532-9833-44e9-b76c-64f60620bc33" />

**After that we have to go db_home admin path, from there we have to secure copy tnsnames.ora to another server(we have to put another server ip) same location as both server network configuration will be same.**
<img width="940" height="46" alt="image" src="https://github.com/user-attachments/assets/00324aaa-f4e9-40e2-b75d-a374f44fecaa" />

**After that we have to logged in with another machine we check that “HR” user exit or not, definitely “HR” user not there, from this machine through DBLINK we get “HR” user employees table data, for that we create one user and give him permission for dblink and get data from other database.**

## We will create user:
## : create user Kingsuk identified by oracle quota unlimited on users;
## : grant create database link to Kingsuk;
## After that logged in with user Kingsuk
## Now create one database link from user Kingsuk
## Create database link prod_link(name) connect to hr identified by oracle using ‘tnsprod’;

<img width="940" height="354" alt="image" src="https://github.com/user-attachments/assets/db72bbb8-7818-4b1c-b687-8f4ed24cbc99" />

**Another way also we can create that database link if we don’t know the tns name, have to go admin there open vi editor tnsnames.ora copy the content and pasted like below.**

<img width="940" height="86" alt="image" src="https://github.com/user-attachments/assets/4aeeedfc-15ca-4e6a-b433-d8b634debefe" />

**For checking the views how many links are there for that “dba_db_links”**