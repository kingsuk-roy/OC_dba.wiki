# EXPORT DATA PUMP
**Export data pump, its faster process to take logical backup, prior oracle 9I there was only ‘exp’ this process was slower. Oracle 10g onwards oracle implemented data pump process for taking backup faster.**

**For taking backup vi expdp manually we have to create the directory path where backup will get stored, where rmn by default create the path.**

**Why we use expdp instead of rman as in rman we can’t take backup specific user, table, sql query etc so for that we have to take help of ‘expdp’**

### So now we have to create directory path for store backup physically.

<img width="696" height="134" alt="image" src="https://github.com/user-attachments/assets/2c59d523-c46a-4583-aa95-68cb7950c929" />

### Now also we have to create logical directory path.

<img width="873" height="133" alt="image" src="https://github.com/user-attachments/assets/1994f417-4d04-4001-b736-7fc27869ed76" />

**Its created or not we can check from views “dba_directories”**

<img width="940" height="315" alt="image" src="https://github.com/user-attachments/assets/5954abf9-edfb-4cdf-b9ea-afb67dde0256" />

**So now we can assign any user to take logical backup, now giving the permission to “system” user, also that user have to give permission read and write on “exp_backup” directory.**

<img width="940" height="101" alt="image" src="https://github.com/user-attachments/assets/a5e4bbcf-9bf6-454d-9cc6-41c05ebed790" />

**Now will take backup by expdp for that we have to go doller prompt.**

**Here we will take full backup**

**Which user take that backup, user id and password “system/oracle”**

**Logical Directory path which we created “exp_backup”**

**Dumpfile name with .dmp extension “dumpfile=exp_full.dmp”**

**Logfile name with .log extension “logfile=exp_full.log”**

**Also we can add “parallal=2 or 4” than no channel will open and backup will be faster.**

<img width="1049" height="60" alt="image" src="https://github.com/user-attachments/assets/f5b422f9-3830-4554-919e-d2e6022483bb" />

**After completed the backup it will look like that below.**

<img width="940" height="182" alt="image" src="https://github.com/user-attachments/assets/00246806-ed29-46b0-b155-8ea186f41be2" />


**That backup dumpfile and logfile will get stored in physical directory path”/u01/expbackup” area.**

<img width="940" height="173" alt="image" src="https://github.com/user-attachments/assets/2ef7a857-3c62-4b6e-8900-bffcc4943eb9" />

**Full backup taken completed successfully.**
