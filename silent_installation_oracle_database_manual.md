**At first we have to create group in root mount point**
**groupadd -g 54321 oinstall //groupadd -g 54322 dba // groupadd -g 54323 oper**

```
groupadd -g 54321 oinstall
```
```
groupadd -g 54322 dba
```
```
groupadd -g 54323 oper
```

<img width="403" height="89" alt="image" src="https://github.com/user-attachments/assets/375d6c68-cb47-4a43-a85c-359f141d3d3b" />

**After that we create one user oracle**

useradd -u 54321 -g oinstall -G dba,oper oracle
```
useradd -u 54321 -g oinstall -G dba,oper oracle
```
We change the password 
“Passwd oracle” and put the new password

<img width="460" height="119" alt="image" src="https://github.com/user-attachments/assets/71a16bd0-ae86-4012-ad89-7d51255b5f67" />

**After that we have to go that file and put some parameter at the end**

vi /etc/sysctl.conf  we open the file set below parameter

```
fs.file-max = 6815744

kernel.sem = 250 32000 100 128

kernel.shmmni = 4096

kernel.shmall = 1073741824

kernel.shmmax = 4398046511104

net.core.rmem_default = 262144

net.core.rmem_max = 4194304

net.core.wmem_default = 262144

net.core.wmem_max = 1048576
```

<img width="551" height="401" alt="image" src="https://github.com/user-attachments/assets/cea2b5a3-c14c-4de5-9a11-e2f8a47cfec8" />

**Now we have to set all the parameter for that**

**Command : sysctl -p**

**We have to check security related parameter**

vi /etc/security/limits.conf open with this 

```
oracle soft nofile 1024

oracle hard nofile 65536

oracle soft nproc 2047

oracle hard nproc 16384

oracle soft stack 10240
```


<img width="585" height="276" alt="image" src="https://github.com/user-attachments/assets/5073f106-04d1-4d69-87ea-4c895bd588b4" />

### Now we have to create two directory path home location and orainventory location, after that have to change the ownership and permission.
```
mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1
```
```
mkdir -p /u01/app/oraInventory
```
```
chown -R oracle:oinstall /u01
```
```
chmod -R 775 /u01
```


**Now we have to go home location and there unzip the zip file there**
``` 
cd /u01/app/oracle/product/19.0.0/dbhome_1
```
**And there have to type command, 'software' is the share folder path where zip file is present.**

**unzip/media/software/linux**

<img width="870" height="93" alt="image" src="https://github.com/user-attachments/assets/48e2ef4d-52e3-40aa-a01c-be959e0f8ea8" />

**After unzip it will looks like below**

<img width="775" height="203" alt="image" src="https://github.com/user-attachments/assets/d03e9c67-7c9f-4441-8858-92abc9690675" />

**Now we have install all the file from yum install by below command, prior we have to check connection is there or not, if its not there we have connect**
 
```
yum install -y binutils gcc gcc-c++ glibc glibc-devel ksh \
libaio libaio-devel libgcc libnsl libnsl2 libstdc++ \
libstdc++-devel make sysstat unixODBC unixODBC-devel \
elfutils-libelf elfutils-libelf-devel
```

**after installation all the file its look like below, and showing complete**

<img width="823" height="321" alt="image" src="https://github.com/user-attachments/assets/fda3d118-5edc-4f7c-8a94-c239ff1a62af" />

**Now we have to change the permission and ownership by command**
chmod -R 755 /u01
chown -R oracle:oinstall  /u01

**whatever rpm we installed it perfectly completed or not we will check by below command, it will reflect as below**
```
rpm -qa |grep gcc
```
<img width="483" height="146" alt="image" src="https://github.com/user-attachments/assets/81a9dcf8-8d3e-4e54-ae18-eacca35c671c" />

## All things installed perfectly, we have restart the system and logged with created user “oracle” 

After logged in “oracle” user we have to go the home location, will search by 
“echo $ORACLE_HOME” if no path found , we have to manually export that home location path.
```
export ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1
```
now we have to copy 'rsp' file to oracle home location by below command.
```
cp $ORACLE_HOME/install/response/db_install.rsp /home/oracle/
```
**Like below**

<img width="876" height="328" alt="image" src="https://github.com/user-attachments/assets/b05938dd-3d77-4f9e-9aad-797a83e4e8f1" />

**Now In our oracle home location one rsp file is created we have to edit that parameter and pasted that below prompt**

**Open by vi editor : vi /home/oracle/db_install.rsp**

```
oracle.install.option=INSTALL_DB_SWONLY
ORACLE_HOSTNAME=your_hostname
UNIX_GROUP_NAME=oinstall
INVENTORY_LOCATION=/u01/app/oraInventory
SELECTED_LANGUAGES=en
ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1
ORACLE_BASE=/u01/app/oracle
oracle.install.db.InstallEdition=EE
oracle.install.db.OSDBA_GROUP=dba
oracle.install.db.OSOPER_GROUP=oper
DECLINE_SECURITY_UPDATES=true
```

**like below**

<img width="784" height="463" alt="image" src="https://github.com/user-attachments/assets/485951ee-8262-4607-9c22-c6abc0fcb8c1" />


## Now we run the installer silently by below command, first time fully and second time upto silent.
```
./runInstaller -silent -responseFile /home/oracle/db_install.rsp
```
```
./runInstaller -silent
```

**Logged in oracle user we have to create two directory path** 
```
mkdir /u01/app/oracle/oradata
```
```
mkdir /u01/app/oracle/oraInventory
```
here inventory path already exist for that we have to remove all the directory and contents inside that by below command.
```
rm -r /u01/app/oracle/oraInventory*
```
like below

<img width="666" height="196" alt="image" src="https://github.com/user-attachments/assets/93e916a2-ae08-4a0d-af16-820b4a4b7c5c" />

****Now we have to export oracle_home, oracle_base and host name****
**In dbhome location we to do all the export**
```
export ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1
```
```
export ORACLE_BASE=/u01/app/oracle
```
**(whatever the host name have to put)**
```
export ORACLE_HOSTNAME=localhosdt.localdomain 
```

### After creating all home location we have to run below silent installer script from dbhome_1 location.
```
./runInstaller -ignorePrereq -waitforcompletion -silent -responseFile ${ORACLE_HOME}/install/response/db_install.rsp   oracle.install.option=INSTALL_DB_SWONLY ORACLE_HOSTNAME=${ORACLE_HOSTNAME} UNIX_GROUP_NAME=oinstall INVENTORY_LOCATION=${ORA_INVENTORY} SELECTED_LANGUAGES=en,en_GB ORACLE_HOME=${ORACLE_HOME} ORACLE_BASE=${ORACLE_BASE} oracle.install.db.InstallEdition=EE oracle.install.db.OSDBA_GROUP=dba oracle.install.db.OSBACKUPDBA_GROUP=dba oracle.install.db.OSDGDBA_GROUP=dba oracle.install.db.OSKMDBA_GROUP=dba oracle.install.db.OSRACDBA_GROUP=dba SECURITY_UPDATES_VIA_MYORACLESUPPORT=false DECLINE_SECURITY_UPDATES=true
```

Successfully installation oracle it look like this below
<img width="940" height="340" alt="image" src="https://github.com/user-attachments/assets/080c8f2e-e511-4419-93e0-39c91f54268a" />

**Now script is showing we have to execute from root user, for that we have to su user as root, two script (.sh) reflecting after finally installed page, there have to copy and pasted and press enter, it will execute automatically**

<img width="940" height="151" alt="image" src="https://github.com/user-attachments/assets/b0fb3bf2-b031-4b43-8c2b-221d7749e4ef" />

### Finally oracle application installed silently
=============================================================================

# Method 1
## Now we will create database silently for that we have go to bin location there run the script
```
cd /u01/app/oracle/product/19.0.0/dbhome_1/bin
```
**Here we have to run the script**
```
./dbca -silent -createDatabase -templateName General_Purpose.dbc -gdbName shadb -sid shadb -sysPassword Oracle123$ -systemPassword Oracle123$ -emConfiguration NONE -datafileDestination /u01/app/oracle/oradata/SHADB -storageType FS -characterSet AL32UTF8 -memoryPercentage 30
<img width="940" height="53" alt="image" src="https://github.com/user-attachments/assets/eabe3c0b-8158-4435-a771-0deafdddd243" />
```

Here global databse name : shadb
Sid name : shadb
Memory percentage : 30 or 40 we can take
Password : we have to take standard as per oracle
Characterset : AL32UTF8

==============================================================================================
# Manual database creation 
## At first we have to open /oratab file by vi editor there we have edit or fill database related information like database name add my new database “roy”
<img width="940" height="680" alt="image" src="https://github.com/user-attachments/assets/8b2ef512-5c7e-4976-a1a8-c633f0b30c28" />

## After that we have to create pfile for the database, for that we copy from any existing database pfile and edit it by new database name all the parameter.

**Here copied from shadb , we have to manually replace all the shadb to roy , for that using command “:%s/shadb/roy” and “:%s/SHADB/ROY”**
<img width="733" height="571" alt="image" src="https://github.com/user-attachments/assets/619719c3-5686-4945-9118-577c27152a98" />

**After that we have to crate all the directory path by “roy” name for control file and audit file by using command “mkdir -p and path”** 
<img width="940" height="138" alt="image" src="https://github.com/user-attachments/assets/760a9288-0116-4325-af6c-fe6e6c54d573" />

## Now I have to create environment using “roy” sid and have to create password file for sys user, also here mention max how many users can get “sys” user access.
<img width="940" height="79" alt="image" src="https://github.com/user-attachments/assets/22e3412d-e0c1-491c-abbc-3cdc2ce92b00" />

**After creating the password file we have to logged in database in nomount state, there we have to execute one sql script there database name, datafile and log file path everything mentioned over there. Script below it should in normal “/home/oracle” location, we can modified as per our requirement.** 
<img width="836" height="400" alt="image" src="https://github.com/user-attachments/assets/99b6ee19-2320-4987-8d07-e3307f92a3e5" />

**We have execute that scripted folder, its reflecting database created, its automatically created all the control file and data file in the mentioned path.**

<img width="691" height="373" alt="image" src="https://github.com/user-attachments/assets/d8920b36-7ffa-43d5-9242-c80c37d36b13" />

**See the difference below, before there was no file in base location showing zero after creation database automatically all the data files and control file and redo log file reflecting over there.**

<img width="940" height="442" alt="image" src="https://github.com/user-attachments/assets/ef2c0eef-ec4c-4faf-87c3-1347d039bd7a" />

### Till now database created but data dictionary not created yet for that we have to run the script which is there in home location /rdbms/admin/catalog.sql path.
### For run that script sql promt , > @$ORACLE_HOME/rdbms/admin/catalog.sql
### It will take some time granting all the permission, privileges etc.
### Another script > @$ORACLE_HOME/rdbms/admin/catproc.sql for that sqlplus all the setup will be done.
<img width="669" height="64" alt="image" src="https://github.com/user-attachments/assets/755b1714-8d87-4b7a-b609-ef34dc880bf2" />

## It will take more time , finally database created and all set.






