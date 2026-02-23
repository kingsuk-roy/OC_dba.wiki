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


