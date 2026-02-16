# Tablespace:

All the data files should be under any specific table space, there can be multiple data files in one tablespace, where table space is logical part but data files physical part of database.

<img width="556" height="509" alt="image" src="https://github.com/user-attachments/assets/e268ff5f-cb02-4594-8095-951c0d7cad55" />

## Creating table space: : We can create tablespace to store any specific user or application data separately on that file, also we can store it in different path for security and recovery purpose.
Creating one table space name “roy” with the datafile name “roy01.dbf” size is 100M, Now its get reflecting below.

<img width="940" height="441" alt="image" src="https://github.com/user-attachments/assets/87c70699-1c31-45ca-a0fd-245defc2e9ed" />

If file size is full 100M then user not able to logged in and database also not work, for avoiding that kind of situation, we have to give max size and how it will get extended let see. For that another datafile need to create or whatever we creating first time that time we can mention all those, under same tablespace name, just giving max 300M, after 150M full getting 50M extend, again 50M like this way it will store up to 300M.

<img width="940" height="456" alt="image" src="https://github.com/user-attachments/assets/76304ae7-8e10-46e7-9a2f-f989944e2ccc" />

## If we want to drop any datafile from tablespace, we can’t delete first datafile of any tablespace, from second onwards we can delete, here ‘roy’ table space have two data file roy01 and roy02, roy01 can’t delete

<img width="940" height="280" alt="image" src="https://github.com/user-attachments/assets/048cb7ab-cbe1-479c-8848-4100035799fb" />

### Which table space we can’t drop:

<img width="679" height="631" alt="image" src="https://github.com/user-attachments/assets/dbec5af2-de17-4a5e-b9e8-53f87658fed1" />

Whatever tablespace we create manually for specific user or application that we can drop also we can offline that rest we can’t do anything.

## There are three type of table spaces are there.
1)	Normal tablespace.
2)	Undo tablespace.
3)	Temp tablespace.

## Handling undo files:

Here my default undo tablespace name is ‘UNDOTBS1’ and data file ‘undotbs01.dbf’ want to change that default, now create one undo tablespace along with data file.
<img width="940" height="193" alt="image" src="https://github.com/user-attachments/assets/428c1eb2-db99-4972-94e3-cd8c68d52b5f" />

After creating the undo tablespace manually we have to set that, than it become automatic undo file, from where get rollback or any update, delete, insert run prior data get stored in undo file.
<img width="700" height="491" alt="image" src="https://github.com/user-attachments/assets/ace011b5-e13d-4012-8ec4-103fdef8709e" />

## Here we drop undo tablespace, prior there was undotbs1 after creating undotbs2, I set the undo table space “undotbs2” become active, try to drop that  through the error but “undotbs1” easily get drop, when there was only one not able to drop “undotbs1”.
<img width="795" height="306" alt="image" src="https://github.com/user-attachments/assets/8c39f6a2-05f4-4888-9a42-46e8cd178774" />

