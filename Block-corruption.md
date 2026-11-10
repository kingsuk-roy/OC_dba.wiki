# Block corruption:
**Block corruption can happen in oracle database, when any block become damaged or inconsistent, oracle unable to read the block properly. When any user want to fetch any data from a specific table, and that table data belongs in a block that was corrupted, user getting the error like ORA -01578/ORA-01110 like that.**

**Reason behind block corruption is like storage failure, I/O errors, memory issues, OS level issues.**
## Here king user want to fetch the table t1 data getting block corruption related error.
 
<img width="940" height="351" alt="image" src="https://github.com/user-attachments/assets/1473d5c1-7ce4-4fe1-ada2-3dd601dc5ddf" />


## Now for fix this issues, at first I have to do some analysis on that like, from view v$database_block_corruption will check.
 
<img width="940" height="190" alt="image" src="https://github.com/user-attachments/assets/3d584e76-182f-4799-a092-453a0f015950" />

**Its confirmed that datafile no 7 affected, starting block no 344 and total 8 consecutive blocks corrupted.**
## From rman prompt also we can confirm that block corrupted for datafile 7.
 
<img width="940" height="518" alt="image" src="https://github.com/user-attachments/assets/8e7792f2-35f0-463e-b269-24d0b5311fbf" />

### Now we will check from rman prompt how many backup piece is available for datafile 7 we can recover the block, 
**Check : list backup of datafile 7;**

<img width="940" height="391" alt="image" src="https://github.com/user-attachments/assets/eedfeca7-243d-4a67-844f-7f8444c54346" />

 

## After checking that we will run “recover corruption list” it will recover all the corrupted blocks.
 
<img width="940" height="323" alt="image" src="https://github.com/user-attachments/assets/de1904e6-694e-46f9-a757-de4d89f00532" />


## Now again I check from v$database_block_corruption view no corrupted block.
 
<img width="709" height="196" alt="image" src="https://github.com/user-attachments/assets/33cdc1b1-ed3e-4262-b2a8-f7e40591e1b8" />

## King user again search data from table its reflecting, without any error.
 
<img width="671" height="490" alt="image" src="https://github.com/user-attachments/assets/048a90e6-87c9-44c2-9b92-31e27c90fbf7" />
