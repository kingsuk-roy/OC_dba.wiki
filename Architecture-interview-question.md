# Architecture interview question:

## 1.	Update emp set salary=500 where name is ram, please tell me all the background processes steps how its will execute.
**If any user run the update query at first it will reach the server listener there some kind permission check through ip address and port no, sid name  after successfully pass through listener user process reach to database instance. Now in instance shared pool area there parsing will happen means make into that query in small part and create one hase code its stored inside the sql area, if any user prior run the same query then that parsing will not happen as its already there and specific execution plan also there.**

**If its extremely new update query then parsing will happen, after that library cache are syntax check will check, like user run that query syntax wise its correct or not if any discrepancy than oracle run that query to user for correction also through the error.**

**If syntax is correct than in data dictionary area sematic check will happen like user have that privilege or not, table exist or not if everything is fine than optimizer come that scenario and make the optimum plan for execute the query.**

**Accordingly the plan, oracle come to datafile check exact block take one copy bring it to the database buffer cache, whatever changes is required it will happen inside buffer cache area, like here salary was prior 250, now its become 500. That block become changed to dirty block at that point redo entities generate.**

**That redo entities get stored inside redolog buffer cache area like what is the scn no, old value, current value, table etc all the metadata related information related change. Through LGWR that redo entities written inside the redolog files from redo log buffer cache, it will write in every three second, if 1/3 rbc full like that way.**

**Now dbwr database log writer write the dirty block inside disk as per ckpt instruction as we know dbwr is a lazy writer without information of ckpt its not work, like that way the query got executed.**

## 2.	How frequently LGWR write redo entities into the redolog files.
	**In every three second, if 1/3 RBC full, user commit, 1MB full in RBC.**

## 3.	What information CKPT write control file and header of the datafile.
**	Checkpoint scn no like at checkpoint time scn no was 1956850,** 

**	checkpoint time, timestamp of the checkpoint.**

**	Redolog sequence no we get to know current redolog sequence no at that point of checkpoint.**
 
## 4.	What is PGA and usages of PGA.
**	PGA its program global area we can say it as private memory area. In a dedicated server environment when user got connect to database, oracle create dedicated server process and allocate separate PGA to the server process. There it will store session memory, sort area, private sql work area. It is not shared with any other users or process**.

**	If its shared server process, means mor then one user using this server process. Here also for one server process one PGA allocated used it by all the users. It also contain all the information apart session memory information.**

## 5.	How oracle allocate memory dynamically.
**	Oracle allocates memory dynamically using Automatic Memory Management (AMM) or Automatic Shared Memory Management (ASMM), depending on how the database is configured.**

**Like initially SGA size is 10GB, its allocated like shared pool 3G, buffer cache 5G and etc.**

**After some time so many new sql query came and parsing happening so shared pool in under pressure at that point of time MMAN came into the picture and increase the share pool size 3G to 4G also increase dynamically all the parameters, like that way it will work.**

## 6.	What is AMM,ASMM,MMAN and there difference.
**	AMM:** its stands for automatic memory management, its automatically manage both SGA and PGA size.
Like initially set that sga:7G and pga:3G, after some time get to know that so many users running large shorting operation at that point of time its automatically change the parameter sga:5G and pga:5G like that way AMM  work.

**ASMM:** Its stand for automatic shared memory management, its manage only the SGA , like DBA decide how much will be SGA size maybe 10G, ASMM decide how to allocate the space each component of sga, depends upon pressure it will change automatically.

**MMAN:** It’s the memory manager, it also one background process, its work when AMM and ASMM work, means its helps this two process during their work.
 
## 7.	Please explain dedicated and shared server process.
**	In dedicated server architecture for each single user allocate single server process and PGA used separately by the user.**

**If its shared server architecture more than one user use this same server process, for this server process also single PGA allocated and this PGA area will use by all the users.**

## 8.	Dirty and clean buffer.
**	Buffer means a copy of data block from disk to memory area means database buffer cache area, whatever block copy from disk to memory its till remain same no changes made we called it as a clean block.**

**If block has been modified inside the memory area we called it as a dirty buffer.**

## 9.	Explain DBWR algorithm means how it will work.
**	DBWR (Database Writer) is called a lazy writer because it does not write modified (dirty) blocks to the datafiles immediately after every DML operation or COMMIT. Instead, it writes dirty blocks only when required, such as during a checkpoint, when the buffer cache needs free buffers, when there are too many dirty buffers, or during periodic timeout events. During a checkpoint, the CKPT process signals DBWR to write the dirty buffers to the datafiles and updates the control file and datafile headers with checkpoint information. If the database experiences heavy write activity, Oracle can use multiple DBWR processes to improve write performance.**

## 10.	Keep, recycle and default buffer pull please explain.
**	Keep buffer pull:** Its mainly used small and frequently used objects, oracle tries to retain this block in memory for future, like emp table, salary table checking frequently instead reding them from disk its kept inside the memory for that DB performance will be better. Like that way it will work. 

**Comm: alter table emp storage(buffer_pull keep);**

**Oracle store this inside keep buffer pull.**

**Recycle buffer pull:** Its mainly used large and very less used object, like in a month only one time that got execute by user like salary table, using recycle buffer pull it will clean from memory immediately after use not occupied the space. Also preventing the keep buffer pull.

**Comm: alter table salary storage (buffer_pull recycle);**

**Default buffer pull:** This is the normal buffer cache, every time table and index used this pull by default. Oracle automatically manage the cache blocks which block frequently used stay in memory longer period and which one very less frequent used its automatically replaced.

**We can check by parameter if set.**

SHOW PARAMETER db_keep_cache_size;

SHOW PARAMETER db_recycle_cache_size;

## 11.	How result cache work.
**	If any query run frequently then result of the query get stored inside the SGA area when any user run the same query the output become faster no impact in cpu it will also good for the DB performance. Where DB cache stored the block but result cache stored only the query output.**
## 12.	Library cache lock and library cache pin and wait event explain.
	
## 13.	What is touch count and least recently used.
**	Touch count:** Touch count is a value which is maintained by oracle internally. Inside the buffer cache area which block has been accessed repeatedly means touched how many times its count by oracle that called touch count. Oracle decide based upon the touch count which block need to keep which block need to replace if any new block came inside the cache area.

If A block touch count 22 and another B block touch count 19 another C block touch count 27 so based on that oracle will decide that Block B can be replace as touch count less.

**Lease recently used(LRU):** Its indicate that which block used long ago and its there inside the buffer cache area, when any new block came oracle need to replace any block then accordingly it will search, if any two long ago block found like (LRU) within them oracle which one touch count is high keep that replace another one.

## 14.	What is MMON and which report its generate.
**	Its the Manageability monitor process, it’s a background process. Main work to collect database performance statistics also monitor the database. Its generate the AWR report.** 

## 15.	What is redolog buffer cache and redolog file.
**Redolog buffer is the memory part of SGA where initially store all the redo entries mainly its generate by DDL and DML operations. where redolog file is physical entity where store all the redo entities information written by LGWR its used during instance recovery.**

## 16.	If instance got crashed how you will recover.
**	If instance got crashed by any reason maybe hardware issues, maybe any technical or network issues, when everything again up then we will start up the DB. At that point of time oracle will automatically recover the instance with the help og background process SMON.**
**Like transection got commit written there inside the redolog files but not get chance to written inside datafile disk at that point oracle role forward, means written inside the disk  through dbwr.**

**And whatever transection not commit roll forward them with the help of undo datafile. Then all the files in sync and DB in open status and user will connect normally.**

## 17.	Transection consistency after crash.
**	After crash the instance oracle automatically recover the database in consistent state by doing roll forward and roll back the transection with help of SMON background process.**

## 18.	What is ORA-01555 error how you will fix that.
**	Its snapshot too old error, when a query needs an older version of data for read consistency, but the required undo data already over written then user will get that error.**

**If we received frequently that error then.**

1.	We have increase the retention time depends upon situation.
2.	Maybe increase undo tablespace size depends upon situation 

## 19.	What is high watermark.
**	Its identified inside the table upto which block used and which never used, also separate previously used block and never used block.**

## 20.	What is big file tablespace.
**	Big file table space contains only one datafile, that datafile can be very large size can be in several terabyte or pentabytes as well.**

## 21.	What is lock and lach.
**	Lock:** Lock happen when two user can change the same row level data, if first user not complete the transection means (commit,rollback) then another user have to wait until its complete user will be in lock time. This mainly happen for data con sistency.

**Lach:** This mainly happen for fraction of second or nano second when two server process going to uses same memory area like shared pool oracle give lach one server process at that moment.

## 22.	How to check listener status, start and stop as well.
**	By command lsnrctl status or ps -ef|grep tns command.**
## 23.	Can u please explain deadlock scenario ORA-00060
**	Two user are there A and B , at first user A changed some table data B also change same table another data both not completed transection. Now user A going to change whatever changed the B and same user B is going to change whatever A changed in same row so both user waiting for each other called dead lock scenario.**

## 24.	Can u please 3-5 ora errors whatever u fixed.
**	ORA-01555 snapshot too old.**

**	ORA-00060 Deadlock scenario.**

## 25.	 Can u please explain SCN architecture, how scn helps during recovery.
**	Scn no is stans for system change no, in every nano second whatever changes is made inside the DB for that SCN no got generate automatically, at the point of recovery oracle will check by SCN no upto which no information is there in control file and which was there in redolog file as we know all these three file always in sysnc, if miss match then accordingly recovery happen through the process.**

## 26.	What is flashback.
**	Flashback is a feature of oracle, without backup help we can get back old data old DB information.**

## 27.	What is resetlogs and no resetlogs.
**	Resetlogs is generally used to open the database after incomplete recovery, means reset the redolog sequence no to 1. When we perform point-in-time recovery, until time,until scn like that way have required resetlogs.**

**Noresetlogs is used after complete recovery, in this scenario oracle not reset the log sequence no.**

## 28.	What do you mean by DB incarnation.
**	Database incarnation is the new version or new set of database recovery history that is created when database open with resetlogs.it contains its own recovery history, redolog sequence no**

Like I have DB fill backup 10AM
Archive logs upto 11:30 AM
Database got crashed 12:00PM

So here I can restore DB upto 10AM, can recover through archive log until time 11:30AM, after that I don’t have nothing so for open we have to reset logs here. Then DB will open incarnation condition. As there will be no log sequence history it will start from 1.

## 29.	Please tell me the steps manual db creation.
	
## 30.	Please tell me the command check long running transection.
**	We can check it from v$session view.**

## 31.	If redolog switch happen in every two minutes what things we have to check.
**	We have to check redolog file size, if size is small we have to increase that.**

**We have to check how many redolog groups are there if transection is high we have to increase group.**

## 32.	What is bind variables and its type.
**	A bind variable is a placeholder used in an sql statement instead of hard coded value, at execution time the actual value is supplied to the sql statement.**

## 33.	Buffer hit ratio 99% still performance is low which things we have to check.
	
## 34.	What is ORA-04031 please explain.
**	ORA-04031 means Oracle is unable to allocate enough contiguous memory from the Shared Pool (or another memory component such as the Large Pool, Java Pool, or Streams Pool).**

**Reason:**

1.Shared pool is too small.

2.Memory fragmentation.

3.Excessive hard parsing. 
## 35.	What is wait events and explain some of them.
	
