# Granting all the table privilege:

**At first we will check ‘SHADMIN’ schema how many tables have from ‘dba_objects’ view.**
**Get to see three tables maybe it can be 300 tables.**

<img width="940" height="290" alt="image" src="https://github.com/user-attachments/assets/86267af1-6c03-4283-adec-16417aa923a7" />

## Now will check for this schemas all tables which kind of privilege have database users.

<img width="940" height="296" alt="image" src="https://github.com/user-attachments/assets/e8ccac7e-2ec7-462c-ab79-5f1b5ea9cd13" />

## Now create one new user ‘SHAOWNER’ have to provide all the tables privilege, which is having all the users the owner is ‘SHAADMIN’

**‘SHAOWNER’ user got created and able to logged in DB.**

<img width="940" height="419" alt="image" src="https://github.com/user-attachments/assets/fda78e3d-16d9-4aab-89c1-2d31e0cd8268" />

## Now I have to provide all the privilege by script:

<img width="940" height="274" alt="image" src="https://github.com/user-attachments/assets/54460718-8cef-461d-bb83-b1eb1fb756c0" />

**Here its only eight maybe it can be 200 or 500 so for that we have to take it in a sql file and execute that at once all the grant will be executed.**

**For that spool on and run the query and spool off.**

<img width="940" height="263" alt="image" src="https://github.com/user-attachments/assets/4b0534a1-a1af-4e2b-8105-79e605f1d0e1" />


## Above mention path that sql file got created.

<img width="940" height="383" alt="image" src="https://github.com/user-attachments/assets/2e7f7dc3-963d-4921-b73b-dd7814489ccb" />

**Check by cat so query also reflecting heading also reflecting I done want that, have to off heading and off feedback, echo off**

<img width="940" height="220" alt="image" src="https://github.com/user-attachments/assets/f00bb785-5fbc-40dd-be2e-bc602ffb8f9a" />

## Now I off all those and again run.

<img width="940" height="476" alt="image" src="https://github.com/user-attachments/assets/f6f811e9-bdab-41c9-af3c-bac8ea8983f1" />

## Now I run this ‘shaadmin_grant1.sql’ file all the grants will be provided to ‘shaowner’ at once.

<img width="840" height="910" alt="image" src="https://github.com/user-attachments/assets/456f47de-a0ff-4b12-bd3b-eb1640ed5d09" />


**Like that way we can provide all the privileges.**