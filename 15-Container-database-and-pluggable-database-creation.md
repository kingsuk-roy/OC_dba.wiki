# Container database and pluggable database:

**At first we have to create one container database it little bit difference from normal database in creation time, within container database we can create pluggable database, this all database will use one instance, that’s the main benefit here.**

**For creation container database by dbca all the steps till remain same only one thing we have check below in container database section, generally we unchecked that for normal database.**

<img width="940" height="685" alt="image" src="https://github.com/user-attachments/assets/b2335971-6cae-4057-b26a-b74d6f8e3290" />

### After creation we will logged in container database we will check something, here I have two database ‘condb’ and ‘sha’, ‘sha’ is the normal database ‘condb’ is the container database how we will get to know that. One view is there v$database from there name, cdb, con_id, logmode etc.

**Here its showing cdb(container data base) is yes.**

<img width="771" height="246" alt="image" src="https://github.com/user-attachments/assets/092e6f35-efe6-4439-9cca-bf57721006d0" />

<img width="879" height="294" alt="image" src="https://github.com/user-attachments/assets/c738fb35-fdef-41e5-91fd-485fead4929e" />

### When we created one container database in oradata location, two  directory also created one is ‘pdbseed’ and ‘test’. This ‘pdbseed ’ kind of template when we create any pluggable database inside this container it will help. In the pic below ‘pdb1’ already I created one pluggable database its reflecting over there.

<img width="940" height="408" alt="image" src="https://github.com/user-attachments/assets/95fc5877-edbe-447a-be58-07e488fc03d7" />

**Now we will create one new pluggable database inside this container database, always  we have to check inside ‘cdb$root’ then we have to crate pluggable databse. Also I checked how many pluggable database are there in my container.**

<img width="940" height="326" alt="image" src="https://github.com/user-attachments/assets/6b48cacd-67b3-4841-b93e-67a44d970152" />

**Prior I have 3 pluggable database, now creating another one pluggable database ’pdb2’, also its reflecting below, after created ‘pdb2’ also reflecting by ‘show pdbs’**

<img width="940" height="268" alt="image" src="https://github.com/user-attachments/assets/10c6da48-565a-4b37-bb58-393c56965183" />

**In oradata location ‘pdb2’ also reflecting, generally its created all the mandate datafiles instead of users datafile.**

<img width="940" height="465" alt="image" src="https://github.com/user-attachments/assets/0c090ed2-20a6-412e-8fd0-c814f73be30e" />

## Now we have to logged in the ‘pdb2’ pluggable database and there we have to create users table space.

**Logged in the ‘pdb2’ and check by ‘show pdbs’ also changed the database status.**

**Now my database is in open state means ‘read and write’ condition.**

<img width="940" height="426" alt="image" src="https://github.com/user-attachments/assets/6fe77993-2b15-4019-a3e9-8402754a61ef" />

### Now I am in inside pluggable ‘pdb2’, will create one users table space.

<img width="940" height="78" alt="image" src="https://github.com/user-attachments/assets/5ba47e7a-4da9-4d05-af09-b130b967138d" />

**Now that reflecting in oradata location.**

<img width="940" height="283" alt="image" src="https://github.com/user-attachments/assets/bd2de5dc-a2cb-4de8-ac89-dba8bdf2cdd0" />

**Now we will create one user within ‘pdb2’ database, user name us ‘mam’.**

<img width="940" height="191" alt="image" src="https://github.com/user-attachments/assets/03cf42c0-2e46-4a06-b40b-b2ab8d316777" />
