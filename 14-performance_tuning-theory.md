# If we have received that database not working smoothly getting delay or some user also not able to logged in what will be the steps.

**1.	At first we will check from top command there we get to see all the details, mainly check cpu percentage and memory.**

<img width="940" height="378" alt="image" src="https://github.com/user-attachments/assets/dc0c106e-a16c-4586-a23e-cb11d3830ef4" />

**Here cpu 4.2% only using ,92.0% idle, not too much pressure in cpu. If we get to see cpu percentage is 80%  or more than that, check from below list which process consuming more cpu kill that process, after taking the permission of senior. Immediately it will come to 50% or below 50% that way we can fix that.**
**Kill -9 process id no (PID)**

**2.	Load average also very low 0.37 last one minute, 0.26 last 5 minutes, 0.10 last 10 minutes, there is no pressure on cpu. Its depends upon cpu core for mine 2 core cpu. So that limit not need to cross 2 like below, if it cross then critical**

**0.26<2 means no process is waiting for cpu resources like memory its all about os level.**

** 3. If both are fine we have to check alert log, that did we receive any alert regarding any. Some time we receive max os level process crossed user will not able to logged in.**

**Ex : process = 300 (its user process + total background process) maybe 280 user already logged in and 20 background process going on if any new user came he will not able to logged in, we get to see that error from alert log regarding that error.**

## Most common scenario we get see that

**1.	At a time rman and expdp both job going on for any reason, as we know its taken high rescores database become slower, so for that we will kill any one rman or expdp depends upon scenario after taking approval.**

**2.	At a time any one is going on rman or expdp for that also it can happen we will kill that high consuming process after taken approval.**

**3.	Max process limit exceed than also can happen, which one sitting ideally will kill that process, new user can logged in.**

## If nothing is found in top command also not found anything in alert log next what we will do:

**We asked them for few times as, we have to check few more things in the mean time asked application team that which sql query is facing that issues maybe they not able to answer, then ask from which time you are facing that issues.**

**They told that last 30 minutes onwards**

**Now we have to check which sql queries are run last one hour and taking high memory consumption have to find out, that all we never find out from top command or alert log, we have to check few reports for find. Mainly we will check in that scenario ASH(Active session history) report.**

## There are three types of reports in our database for performance tuning.

**1.	ASH (Active Session History)**
**2.	AWR (Automatic Workload Repository)**
**3.	ADDM (Automatic Database Diagnostic Monitor)**

**ASH**: Mainly we use current time troubleshooting. In the database last 30 minutes or 1 hour maybe 5 hours, which query is running mostly also taken high resources like cpu and memory, what session are waiting. One view also available v$active_session_history.

**AWR**: Report provides historical database performance statistics based on snapshots and helps identify the problems like top SQL and wait events.

Any kind of parameter value what was one year back, then how its performed, we can compare the performance.

What was the tablespace size of users past 6th month back on specific date.

**ADDM**: Analyze AWR data, identifies performance bottlenecks, and provides recommendations to resolve them. Mainly its use awr report, ash report also get store inside awr.