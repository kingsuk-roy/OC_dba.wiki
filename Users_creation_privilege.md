# Users:

## We will get to know all the users related information from “dba_users” table. Mainly there including sys and hr user total 37 users are there, after that we create user according the requirement mainly it will be done by “sys” user.

### Now I create one user like “Kingsuk”

Create user “Kingsuk” identified by “whatever password”, it will be create under default tablespace users and default temp file temp1.

<img width="940" height="574" alt="image" src="https://github.com/user-attachments/assets/af73fb47-eb82-4ab8-9391-c97618131ad3" />

### Till now not give any kind of privilege means permission or right to the user that’s why when try to logged in getting error. Its showing there are no create session privilege means logged permission not given by admin.

<img width="790" height="189" alt="image" src="https://github.com/user-attachments/assets/677433fc-3a4b-43af-b662-ae6eda07a475" />

### Now giving some privilege to user “kingsuk”, create session, create table and create view. By create session privilege user able to logged in database, can create table and view as well.

<img width="720" height="223" alt="image" src="https://github.com/user-attachments/assets/dfa920c5-412f-4540-ba76-9360ebcad558" />

### Now already logged in with “Kingsuk” user, create one table and inserting some data into it. T2 table created, but when trying to insert some data into the table its through error, as there no permission to store any data into “users” tablespace.

<img width="428" height="194" alt="image" src="https://github.com/user-attachments/assets/d48c8ecf-afcb-4090-a375-ad8220cc1e74" />
<img width="578" height="215" alt="image" src="https://github.com/user-attachments/assets/1748a923-8043-4785-9995-c29056b95b53" />

###  Now have to give the permission to use 10M space in “users” table space, for that again logged in “sys” user command : alter user kingsuk quota 10M on users;. Then again logged in by “Kingsuk” user and able to insert the data, also view the table.

<img width="613" height="626" alt="image" src="https://github.com/user-attachments/assets/42f30d39-e1f5-4ea0-9a50-83247a736d6e" />

### Object privilege: User have to give permission another user table access, like can do some DQL and DML (select, insert, update, delete). “HR” one user , giving the permission to “roy” user, to access from “HR” user employees table to do (select, insert, update, delete) that such kind of activites.

<img width="646" height="215" alt="image" src="https://github.com/user-attachments/assets/4fa54d28-fe51-4a9a-90c4-40e0b51d0059" />

Now connected with “roy” user, but “roy” user don’t have permission or right to access “HR” user tables data. So now give the permission by “sys” user let see below. After giving the permission user “roy ” able to fetch data from “hr” user employees table see below.

<img width="881" height="535" alt="image" src="https://github.com/user-attachments/assets/6840e43e-d73f-47d3-9a1b-c3862c741481" />

### Which user have what kind of object privilege, means on which user which table have what kind of permission like (insert, update, delete etc) that we get to know “dba_tab_privs” table views.
<img width="940" height="178" alt="image" src="https://github.com/user-attachments/assets/f1cbf2f8-8038-4101-8abc-86f0482a56e7" />

### Which user have what kind of system privilege that we get to know from “dba_sys_privs”, like user “kingsuk” have create session, create view, create table that system privilege.
<img width="940" height="173" alt="image" src="https://github.com/user-attachments/assets/f3de71c9-9001-4978-b832-41d8d20ae0bf" />

====================================================================

How to provide any user some kind of admin access, like the user joined as a Manager , providing him some admin privilege that he can provide that privilege some users who are working under his team. For that have to use the command 
# create user manager identified by oracle quota unlimited on users;
# grant create session, create table to manager with admin option;

Role: Maybe at a time there are 30 new people join, so all those user have to provide some privilege, its very difficult to provide one by one  all those 30 users, so for that we create one role, on that role there should be some privilege as a example some basic privilege are there which provide all the users, so that role will provide all the users. Roles like a bunch of privilege.
# create role mgr;
# grant create session, create table to mgr;
# grant mgr to Kingsuk; (whatever user name should be there we want to provide)
So whatever privilege are there in “mgr” role that should be in Kingsuk.
Now granting to “mgr ” role to select on “hr” users “employees” table fetching the data. Then “Kingsuk ” user also get the same privilege, will check below.

<img width="878" height="441" alt="image" src="https://github.com/user-attachments/assets/cdb53cfe-9045-4c3f-afd7-b1d290f2e22f" />

Now we are going to create another role name “dev”, in “dev” role there are some different privilege, we can grant one role to another role, here we grant “dev” to “mgr” , for that whatever privilege are getting user from “mgr” role after that user will get both role privileges.

<img width="846" height="559" alt="image" src="https://github.com/user-attachments/assets/297a8b32-b9a0-48ad-9844-880ad6d06514" />

Now we check which user have what kind of objects(like table, index). From table  “dba_objects” we get know how much tables are there for specific user, apart table also so many objects are there.

<img width="1079" height="308" alt="image" src="https://github.com/user-attachments/assets/a1958985-074b-490d-ac3a-fd900ef4cfbb" />

From that above pic, we can concat as per our requirement, like if we want to provide any user privilege from other users all table maybe there more than hundred table are there if provide one by one it will be very difficult for that use above format.
If we want to store any sql query output for that at first
Create one path : spool /home/oracle/hr_grant.sql 

After that have to run the query, and “spool off” automatically it will get stored in mentioned path from there we can use for future.
## Some views regarding users and users related ##
1)	Regarding how many users are there in our database, all the users default table space, temp tablespace etc from “dba_users”.
2)	Regarding which kind of system privilege have the user that get to know “dba_sys_privs”.
3)	Which kind of object privilege have the user get to know “dba_tab_privs”.
4)	Users have what kind “role” all the details get to know from “dba_role_privs”.
5)	Within roles what kind of roles are there that get to know “role_role_privs”
6)	Any roles have what kind of sys privilege that get to know “role_sys_privs”.
7)	Roles have what kind of object privilege that get to know “role_tab_privs”.
8)	How much quota are there, how much available all the details “dba_ts_quotas”.






