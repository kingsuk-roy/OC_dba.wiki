# Import data pump

**Import data pump, whatever backup we taken by ‘expdp’ means whatever we export will do import by ‘impdp’**

**Same steps we have to follow as we did in ‘expdp’**

**At first have to create one separate physical directory, where store one copy of dump file which we will import.**

**Then we have to create one logical directory.**

**Created one directory path ‘impbackup’**

<img width="881" height="196" alt="image" src="https://github.com/user-attachments/assets/dc9a4e28-2f21-4e09-9cb8-06fe79b8572b" />

### We will copy hr user backup from export and pasted inside this ’impbackup’, its reflecting inside ‘impbackup’ directory.

<img width="940" height="159" alt="image" src="https://github.com/user-attachments/assets/53723a86-f650-477f-b9ef-1c3738f2b661" />

**Created one logical directory, give the permission of read and write on this directory to user ‘system’**

<img width="940" height="269" alt="image" src="https://github.com/user-attachments/assets/df405686-271e-4a82-b7e9-cf496923e647" />

**Now we will drop user ‘hr’ and restored from backup**

<img width="713" height="158" alt="image" src="https://github.com/user-attachments/assets/bbdb89d2-dea2-4b5e-8fd4-6684bd10679c" />

### Now import in database the ‘hr’ user from backup

command:
```
impdp system/oracle directory=imp_backup dumpfile=exp_hr.dmp logfile=hr.log schemas=hr
```

<img width="1048" height="445" alt="image" src="https://github.com/user-attachments/assets/a40e9b65-f68d-4195-9df0-a9f298833b36" />

**Log file also got generate inside the directory path.**

<img width="940" height="159" alt="image" src="https://github.com/user-attachments/assets/806a9e90-0328-409f-a3c5-3a7e3ad83f77" />

**‘HR’ user got restored and reflecting below.**

<img width="940" height="546" alt="image" src="https://github.com/user-attachments/assets/d212da15-6e53-4f33-8e71-ce030fd2bc44" />

