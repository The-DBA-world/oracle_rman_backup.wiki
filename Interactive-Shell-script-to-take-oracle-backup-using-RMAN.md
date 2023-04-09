Welcome to the oracle_rman_backup Wiki!!!
````
-- Customized the script to run on various environments.
-- Run RMAN command in the background to avoid job fail when session terminate.
-- Added Backup Encryption Option.
-- Added Channels Number feature.
-- Added Controlfile compressed backup option.
-- Restricting the user from skipping the backup location.
-- Changing Backup date format to DD-Mon-YY.
-- Check the DB Open mode and the ARCHIVELOG mode.
-- Check if the RECOVERY is running for a STANDBY DB to avoid inconsistency bug.
-- Include Parallelism option when starting the RECOVER on a STANDBY DB.
````


````sql
[oracle@localhost ~]$ sh rman_bkp.sh

===================================================
This script Takes a RMAN FULL Backup of a database.
===================================================


Select the ORACLE_SID:[Enter the number]
---------------------
1) ORCL21C
2) TEST
#? 3

Error: Not a valid number!

Enter a valid NUMBER from the displayed list !: i.e. Enter a number from [1 to 2]
----------------------------------------------
#? 1

Selected Instance: [ ORCL21C ]


LAST 14 DAYS RMAN BACKUP DETAILS:
--------------------------------

Enter the BACKUP Location: [e.g. /backup/RMAN]
=========================
/u02/Backup

RMAN Backup will be saved under: /u02/Backup/RMANBKP_ORCL21C/10-Apr-23

How many CHANNELS do you want to allocate for this backup? [0 CPUs Available On This Machine]
=========================================================
4

Number Of Channels is: 4

---------------------------------------------
COMPRESSED BACKUP will allocate SMALLER space
but it's a bit SLOWER than REGULAR BACKUP.
---------------------------------------------

Do you want a COMPRESSED BACKUP? [Y|N]: [Y]
================================
N

Do you want to ENCRYPT the BACKUP by Password? [Available in Enterprise Edition only] [Y|N]: [N]
==============================================
N
RMAN BACKUP SCRIPT CREATED.

Backup Location is: /u02/Backup/RMANBKP_ORCL21C/10-Apr-23

Starting Up RMAN Backup Job ...


 The RMAN backup job is currently running in the background. Disconnecting the current session will NOT interrupt the backup job :-)
 Now, viewing the backup job log:

Backup Location is: /u02/Backup/RMANBKP_ORCL21C/10-Apr-23
Check the LOGFILE: /u02/Backup/RMANBKP_ORCL21C/10-Apr-23/rmanlog.10-Apr-23.log

[oracle@localhost ~]$ nohup: ignoring input and redirecting stderr to stdout

Recovery Manager: Release 21.0.0.0.0 - Production on Mon Apr 10 09:34:15 2023
Version 21.3.0.0.0

Copyright (c) 1982, 2021, Oracle and/or its affiliates.  All rights reserved.

connected to target database: ORCL21C (DBID=2337379779)

RMAN>
RMAN> run {
2> allocate channel C1 type disk;
3> allocate channel C2 type disk;
4> allocate channel C3 type disk;
5> allocate channel C4 type disk;
6> CHANGE ARCHIVELOG ALL CROSSCHECK;
7>
8> BACKUP  FORMAT '/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/%d_%I_%t_%s_%p' TAG='FULLBKP'
9> FILESPERSET 100 DATABASE include current controlfile PLUS ARCHIVELOG;
10> BACKUP  FORMAT '/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/CONTROLFILE_%d_%I_%t_%s_%p.bkp' REUSE TAG='CONTROL_BKP' CURRENT CONTROLFILE;
11>
12> SQL "ALTER DATABASE BACKUP CONTROLFILE TO TRACE AS ''/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/controlfile.trc'' REUSE";
13> SQL "CREATE PFILE=''/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/initORCL21C.ora'' FROM SPFILE";
14> }
15>
using target database control file instead of recovery catalog
allocated channel: C1
channel C1: SID=9 device type=DISK

allocated channel: C2
channel C2: SID=468 device type=DISK

allocated channel: C3
channel C3: SID=27 device type=DISK

allocated channel: C4
channel C4: SID=29 device type=DISK

validation succeeded for archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2023_04_10/o1_mf_1_52_l36yzz05_.arc RECID=129 STAMP=1133771479
validation succeeded for archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_52_1124229891.arch RECID=128 STAMP=1133771479
validation succeeded for archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2023_04_10/o1_mf_1_53_l36zs9oy_.arc RECID=131 STAMP=1133772290
Crosschecked 1 objects

validation succeeded for archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2023_04_10/o1_mf_1_54_l36zvvw5_.arc RECID=133 STAMP=1133772372
Crosschecked 2 objects

validation succeeded for archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_54_1124229891.arch RECID=132 STAMP=1133772372
Crosschecked 2 objects

validation succeeded for archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_53_1124229891.arch RECID=130 STAMP=1133772290
Crosschecked 1 objects



Starting backup at 10-APR-23 09:34:26
current log archived
channel C1: starting archived log backup set
channel C1: specifying archived log(s) in backup set
input archived log thread=1 sequence=55 RECID=135 STAMP=1133775268
channel C1: starting piece 1 at 10-APR-23 09:34:30
channel C2: starting archived log backup set
channel C2: specifying archived log(s) in backup set
input archived log thread=1 sequence=52 RECID=129 STAMP=1133771479
channel C2: starting piece 1 at 10-APR-23 09:34:30
channel C3: starting archived log backup set
channel C3: specifying archived log(s) in backup set
input archived log thread=1 sequence=53 RECID=131 STAMP=1133772290
channel C3: starting piece 1 at 10-APR-23 09:34:30
channel C4: starting archived log backup set
channel C4: specifying archived log(s) in backup set
input archived log thread=1 sequence=54 RECID=133 STAMP=1133772372
channel C4: starting piece 1 at 10-APR-23 09:34:30
channel C4: finished piece 1 at 10-APR-23 09:34:31
piece handle=/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/ORCL21C_2337379779_1133775270_60_1 tag=FULLBKP comment=NONE
channel C4: backup set complete, elapsed time: 00:00:01
channel C2: finished piece 1 at 10-APR-23 09:34:32
piece handle=/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/ORCL21C_2337379779_1133775270_58_1 tag=FULLBKP comment=NONE
channel C2: backup set complete, elapsed time: 00:00:02
channel C3: finished piece 1 at 10-APR-23 09:34:32
piece handle=/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/ORCL21C_2337379779_1133775270_59_1 tag=FULLBKP comment=NONE
channel C3: backup set complete, elapsed time: 00:00:02
channel C1: finished piece 1 at 10-APR-23 09:34:34
piece handle=/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/ORCL21C_2337379779_1133775270_57_1 tag=FULLBKP comment=NONE
channel C1: backup set complete, elapsed time: 00:00:04
Finished backup at 10-APR-23 09:34:34

Starting backup at 10-APR-23 09:34:34
channel C1: starting full datafile backup set
channel C1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_system_ktcp3m4d_.dbf
channel C1: starting piece 1 at 10-APR-23 09:34:39
channel C2: starting full datafile backup set
channel C2: specifying datafile(s) in backup set
input datafile file number=00003 name=/u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_sysaux_ktcp4pxs_.dbf
channel C2: starting piece 1 at 10-APR-23 09:34:40
channel C3: starting full datafile backup set
channel C3: specifying datafile(s) in backup set
input datafile file number=00010 name=/u01/Oracle_datafiles/ORCL21C/F0827DB007A538E0E055000000000001/datafile/o1_mf_sysaux_ktcppb8c_.dbf
channel C3: starting piece 1 at 10-APR-23 09:34:40
channel C4: starting full datafile backup set
channel C4: specifying datafile(s) in backup set
input datafile file number=00014 name=/u01/Oracle_datafiles/ORCL21C/F0827E8FB15B38F7E055000000000001/datafile/o1_mf_sysaux_ktcpprz3_.dbf
channel C4: starting piece 1 at 10-APR-23 09:34:40
channel C2: finished piece 1 at 10-APR-23 09:35:42
piece handle=/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/ORCL21C_2337379779_1133775280_62_1 tag=FULLBKP comment=NONE
channel C2: backup set complete, elapsed time: 00:01:03
channel C2: starting full datafile backup set
channel C2: specifying datafile(s) in backup set
input datafile file number=00006 name=/u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_sysaux_ktcp6msv_.dbf
channel C2: starting piece 1 at 10-APR-23 09:35:47
channel C3: finished piece 1 at 10-APR-23 09:35:47
piece handle=/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/ORCL21C_2337379779_1133775280_63_1 tag=FULLBKP comment=NONE
channel C3: backup set complete, elapsed time: 00:01:07
channel C3: starting full datafile backup set
channel C3: specifying datafile(s) in backup set
input datafile file number=00005 name=/u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_system_ktcp6msl_.dbf
channel C3: starting piece 1 at 10-APR-23 09:35:49
channel C4: finished piece 1 at 10-APR-23 09:35:49
piece handle=/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/ORCL21C_2337379779_1133775280_64_1 tag=FULLBKP comment=NONE
channel C4: backup set complete, elapsed time: 00:01:09
channel C4: starting full datafile backup set
channel C4: specifying datafile(s) in backup set
input datafile file number=00009 name=/u01/Oracle_datafiles/ORCL21C/F0827DB007A538E0E055000000000001/datafile/o1_mf_system_ktcppb7v_.dbf
channel C4: starting piece 1 at 10-APR-23 09:35:49
channel C1: finished piece 1 at 10-APR-23 09:35:49
piece handle=/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/ORCL21C_2337379779_1133775278_61_1 tag=FULLBKP comment=NONE
channel C1: backup set complete, elapsed time: 00:01:10
channel C1: starting full datafile backup set
channel C1: specifying datafile(s) in backup set
input datafile file number=00013 name=/u01/Oracle_datafiles/ORCL21C/F0827E8FB15B38F7E055000000000001/datafile/o1_mf_system_ktcppryg_.dbf
channel C1: starting piece 1 at 10-APR-23 09:35:50
channel C1: finished piece 1 at 10-APR-23 09:36:30
piece handle=/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/ORCL21C_2337379779_1133775350_68_1 tag=FULLBKP comment=NONE
channel C1: backup set complete, elapsed time: 00:00:41
channel C1: starting full datafile backup set
channel C1: specifying datafile(s) in backup set
input datafile file number=00004 name=/u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_undotbs1_ktcp56by_.dbf
channel C1: starting piece 1 at 10-APR-23 09:36:32
channel C2: finished piece 1 at 10-APR-23 09:36:32
piece handle=/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/ORCL21C_2337379779_1133775346_65_1 tag=FULLBKP comment=NONE
channel C2: backup set complete, elapsed time: 00:00:45
channel C2: starting full datafile backup set
channel C2: specifying datafile(s) in backup set
input datafile file number=00008 name=/u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_undotbs1_ktcp6msz_.dbf
channel C2: starting piece 1 at 10-APR-23 09:36:32
channel C3: finished piece 1 at 10-APR-23 09:36:32
piece handle=/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/ORCL21C_2337379779_1133775349_66_1 tag=FULLBKP comment=NONE
channel C3: backup set complete, elapsed time: 00:00:43
channel C3: starting full datafile backup set
channel C3: specifying datafile(s) in backup set
input datafile file number=00011 name=/u01/Oracle_datafiles/ORCL21C/F0827DB007A538E0E055000000000001/datafile/o1_mf_undotbs1_ktcppb8g_.dbf
channel C3: starting piece 1 at 10-APR-23 09:36:33
channel C4: finished piece 1 at 10-APR-23 09:36:33
piece handle=/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/ORCL21C_2337379779_1133775349_67_1 tag=FULLBKP comment=NONE
channel C4: backup set complete, elapsed time: 00:00:44
channel C4: starting full datafile backup set
channel C4: specifying datafile(s) in backup set
input datafile file number=00015 name=/u01/Oracle_datafiles/ORCL21C/F0827E8FB15B38F7E055000000000001/datafile/o1_mf_undotbs1_ktcpprz4_.dbf
channel C4: starting piece 1 at 10-APR-23 09:36:34
channel C1: finished piece 1 at 10-APR-23 09:36:34
piece handle=/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/ORCL21C_2337379779_1133775391_69_1 tag=FULLBKP comment=NONE
channel C1: backup set complete, elapsed time: 00:00:02
channel C1: starting full datafile backup set
channel C1: specifying datafile(s) in backup set
channel C2: finished piece 1 at 10-APR-23 09:36:34
piece handle=/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/ORCL21C_2337379779_1133775392_70_1 tag=FULLBKP comment=NONE
channel C2: backup set complete, elapsed time: 00:00:02
channel C2: starting full datafile backup set
channel C2: specifying datafile(s) in backup set
input datafile file number=00007 name=/u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_users_ktcp57gk_.dbf
channel C2: starting piece 1 at 10-APR-23 09:36:35
including current control file in backup set
channel C1: starting piece 1 at 10-APR-23 09:36:35
channel C3: finished piece 1 at 10-APR-23 09:36:35
piece handle=/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/ORCL21C_2337379779_1133775393_71_1 tag=FULLBKP comment=NONE
channel C3: backup set complete, elapsed time: 00:00:02
channel C3: starting full datafile backup set
channel C3: specifying datafile(s) in backup set
input datafile file number=00012 name=/u01/Oracle_datafiles/ORCL21C/F0827DB007A538E0E055000000000001/datafile/o1_mf_users_ktcppqo7_.dbf
channel C3: starting piece 1 at 10-APR-23 09:36:36
channel C4: finished piece 1 at 10-APR-23 09:36:36
piece handle=/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/ORCL21C_2337379779_1133775394_72_1 tag=FULLBKP comment=NONE
channel C4: backup set complete, elapsed time: 00:00:02
channel C4: starting full datafile backup set
channel C4: specifying datafile(s) in backup set
input datafile file number=00016 name=/u01/Oracle_datafiles/ORCL21C/F0827E8FB15B38F7E055000000000001/datafile/o1_mf_users_ktcpqq93_.dbf
channel C4: starting piece 1 at 10-APR-23 09:36:36
channel C1: finished piece 1 at 10-APR-23 09:36:36
piece handle=/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/ORCL21C_2337379779_1133775394_73_1 tag=FULLBKP comment=NONE
channel C1: backup set complete, elapsed time: 00:00:01
channel C2: finished piece 1 at 10-APR-23 09:36:36
piece handle=/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/ORCL21C_2337379779_1133775395_74_1 tag=FULLBKP comment=NONE
channel C2: backup set complete, elapsed time: 00:00:01
channel C3: finished piece 1 at 10-APR-23 09:36:36
piece handle=/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/ORCL21C_2337379779_1133775396_75_1 tag=FULLBKP comment=NONE
channel C3: backup set complete, elapsed time: 00:00:00
channel C4: finished piece 1 at 10-APR-23 09:36:36
piece handle=/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/ORCL21C_2337379779_1133775396_76_1 tag=FULLBKP comment=NONE
channel C4: backup set complete, elapsed time: 00:00:00
Finished backup at 10-APR-23 09:36:36

Starting backup at 10-APR-23 09:36:36
current log archived
channel C1: starting archived log backup set
channel C1: specifying archived log(s) in backup set
input archived log thread=1 sequence=56 RECID=137 STAMP=1133775398
channel C1: starting piece 1 at 10-APR-23 09:36:41
channel C1: finished piece 1 at 10-APR-23 09:36:42
piece handle=/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/ORCL21C_2337379779_1133775401_77_1 tag=FULLBKP comment=NONE
channel C1: backup set complete, elapsed time: 00:00:01
Finished backup at 10-APR-23 09:36:42

Starting backup at 10-APR-23 09:36:43
channel C1: starting full datafile backup set
channel C1: specifying datafile(s) in backup set
including current control file in backup set
channel C1: starting piece 1 at 10-APR-23 09:36:44
channel C1: finished piece 1 at 10-APR-23 09:36:45
piece handle=/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/CONTROLFILE_ORCL21C_2337379779_1133775403_78_1.bkp tag=CONTROL_BKP comment=NONE
channel C1: backup set complete, elapsed time: 00:00:01
Finished backup at 10-APR-23 09:36:45

Starting Control File and SPFILE Autobackup at 10-APR-23 09:36:45
piece handle=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/autobackup/2023_04_10/o1_mf_s_1133775405_l372tp62_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 10-APR-23 09:36:46

sql statement: ALTER DATABASE BACKUP CONTROLFILE TO TRACE AS ''/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/controlfile.trc'' REUSE

sql statement: CREATE PFILE=''/u02/Backup/RMANBKP_ORCL21C/10-Apr-23/initORCL21C.ora'' FROM SPFILE
released channel: C1
released channel: C2
released channel: C3
released channel: C4

Recovery Manager complete.
````
