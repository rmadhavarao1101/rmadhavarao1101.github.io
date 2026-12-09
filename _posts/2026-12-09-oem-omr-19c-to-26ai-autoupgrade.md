---
layout: post
title: "Upgrading the OEM 24ai Repository From 19c to Oracle AI Database 26ai"
date: 2026-12-09
---

[Part 1]({% post_url 2026-11-20-oem-24ai-ru14-patching-and-26ai-cert %}) ended with the OMS on RU14 and a certification matrix telling me a 26ai repository was fine. This is part 2: actually moving the repository database from 19c (19.31) to Oracle AI Database 26ai (23.26.1).

I expected AutoUpgrade to do most of the work. It did. But an EM repository is not a normal database, and the interesting parts were all EM-specific: AQ queue tables carrying old object types, a 9.2-wrapped package that EM itself ships, and 6,000 invalid SYSMAN objects after the upgrade. Plus one surprise that had nothing to do with the upgrade at all. The listener had been dead for a week and nobody noticed.

> **TL;DR**
> - 19.31 CDB to **26ai 23.26.1** in place with AutoUpgrade. Database upgrade itself: **44m 43s**. Full deploy: ~61 min. EM outage: ~1h54m (including fixes I'll do earlier next time).
> - EM-specific blockers: **8 SYSMAN AQ queue tables** needed `ALTER TABLE ... UPGRADE INCLUDING DATA`, and **`DM_FMTLIB`** is shipped by EM in 9.2 wrap format. The db plugin also ships it unwrapped. Reload from that.
> - `CREATE OR REPLACE` does not clear the 9.2-wrap flag AutoUpgrade checks. `DROP` + `CREATE` does.
> - AutoUpgrade leaves application schemas invalid. On an EM repository that's **5,996 objects**. `utlrp` fixes them in a couple of minutes.
> - Keep `_allow_insert_with_update_check`. AutoUpgrade suggests removing hidden parameters. EM needs this one.

---

## Table of Contents

- [Starting Point](#starting-point)
- [Prechecks on 19c](#prechecks-on-19c)
- [Bonus: 10.7 GB of RAM Locked in HugePages](#bonus-107-gb-of-ram-locked-in-hugepages)
- [Getting the 26ai Software](#getting-the-26ai-software)
- [Software-Only Install](#software-only-install)
- [AutoUpgrade: First Analyze](#autoupgrade-first-analyze)
- [Reading the Report Like an EM DBA](#reading-the-report-like-an-em-dba)
- [Detour: The Listener Had Been Dead for a Week](#detour-the-listener-had-been-dead-for-a-week)
- [The Window](#the-window)
  - [Stop EM](#stop-em)
  - [Remove EM jobs and reload DM_FMTLIB](#remove-em-jobs-and-reload-dm_fmtlib)
  - [Upgrade the queue tables](#upgrade-the-queue-tables)
  - [The flag that wouldn't clear](#the-flag-that-wouldnt-clear)
  - [Deploy](#deploy)
  - [5,996 invalid objects](#5996-invalid-objects)
  - [Move the listener](#move-the-listener)
  - [Bring EM back](#bring-em-back)
- [The Log Check That Pointed Somewhere Else](#the-log-check-that-pointed-somewhere-else)
- [Timeline](#timeline)
- [What's Left](#whats-left)
- [Lessons](#lessons)
- [References](#references)

---

## Starting Point

| Component | Before |
|---|---|
| OS | RHEL 9.8 |
| OMS | EM 24ai **RU14** (24.1.0.14), single OMS, same host |
| Repository | 19c **19.31** CDB `cdb01em`, EM schema in PDB `PDBEMDB` |
| Target | Oracle AI Database 26ai **23.26.1** |

Certification, from part 1. This was the screenshot that settled it for RHEL:

![MOS: Oracle AI Database 23.26.1 hosting the EM 24.1 repository on RHEL 9, Certified](/images/2026-11-20-oem-24ai-ru14/04-mos-cert-omr-rhel9.png)

I pinned the target to **23.26.1** because that's the exact release in the EM certification row. A later 26ai RU might be fine. I wasn't going to find out on a production OMR.

---

## Prechecks on 19c

First I dropped the RU14 restore point from part 1, which had been holding the FRA for a week:

```sql
SQL> select space_limit/1024/1024/1024 limit_gb, space_used/1024/1024/1024 used_gb,
       space_reclaimable/1024/1024/1024 reclaimable_gb
from   v$recovery_file_dest;

  LIMIT_GB    USED_GB RECLAIMABLE_GB
---------- ---------- --------------
        50 39.9986706     34.0426311

SQL> drop restore point before_em_ru14;

Restore point dropped.
```

AutoUpgrade creates its own. You don't want two pinning the FRA.

Then the basics:

```sql
SQL> select banner_full from v$version;

BANNER_FULL
--------------------------------------------------------------------------------
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.31.0.0.0

SQL> select name, value from v$parameter where name in ('compatible','db_recovery_file_dest_size','sga_target','pga_aggregate_target','processes');

NAME                                                                             VALUE
-------------------------------------------------------------------------------- --------------------
processes                                                                        2000
sga_target                                                                       10032775168
compatible                                                                       19.0.0
db_recovery_file_dest_size                                                       53687091200
pga_aggregate_target                                                             3338665984

SQL> select * from v$timezone_file;

FILENAME                VERSION     CON_ID
-------------------- ---------- ----------
timezlrg_32.dat              32          0

SQL> select sum(bytes)/1024/1024/1024 db_gb from cdb_data_files;

     DB_GB
----------
29.1552734

SQL> select con_id, count(*) from cdb_objects where status='INVALID' group by con_id;

no rows selected
```

29 GB, zero invalids, time zone v32. The registry, same 15 components in `CDB$ROOT` and `PDBEMDB`:

<details>
<summary><b><code>cdb_registry</code> (click to expand)</b></summary>

```text
    CON_ID COMP_NAME                                VERSION                        STATUS
---------- ---------------------------------------- ------------------------------ -----------
         1 JServer JAVA Virtual Machine             19.0.0.0.0                     VALID
         1 OLAP Analytic Workspace                  19.0.0.0.0                     VALID
         1 Oracle Database Catalog Views            19.0.0.0.0                     VALID
         1 Oracle Database Java Packages            19.0.0.0.0                     VALID
         1 Oracle Database Packages and Types       19.0.0.0.0                     VALID
         1 Oracle Database Vault                    19.0.0.0.0                     VALID
         1 Oracle Label Security                    19.0.0.0.0                     VALID
         1 Oracle Multimedia                        19.0.0.0.0                     VALID
         1 Oracle OLAP API                          19.0.0.0.0                     VALID
         1 Oracle Real Application Clusters         19.0.0.0.0                     OPTION OFF
         1 Oracle Text                              19.0.0.0.0                     VALID
         1 Oracle Workspace Manager                 19.0.0.0.0                     VALID
         1 Oracle XDK                               19.0.0.0.0                     VALID
         1 Oracle XML Database                      19.0.0.0.0                     VALID
         1 Spatial                                  19.0.0.0.0                     VALID
         3 JServer JAVA Virtual Machine             19.0.0.0.0                     VALID
         ...  (same 15 for PDBEMDB)

30 rows selected.
```

</details>

Two things in there to think about. **Oracle Multimedia** is gone after 19c, so the upgrade removes it. EM doesn't use it. **Database Vault** is installed in both containers, which changes how an upgrade runs if it's enabled. It wasn't:

```sql
SQL> select con_id, name, status from cdb_dv_status order by 1;

    CON_ID NAME                STATUS
---------- ------------------- --------------
         1 DV_APP_PROTECTION   NOT CONFIGURED
         1 DV_ENABLE_STATUS    FALSE
         1 DV_CONFIGURE_STATUS FALSE
         3 DV_APP_PROTECTION   NOT CONFIGURED
         3 DV_ENABLE_STATUS    FALSE
         3 DV_CONFIGURE_STATUS FALSE
```

---

## Bonus: 10.7 GB of RAM Locked in HugePages

Disk was fine. Memory was not.

```bash
╰──🚀 df -h /u01 /oradata /backup
Filesystem                      Size  Used Avail Use% Mounted on
/dev/mapper/vg_data-lv_u01      150G   64G   87G  43% /u01
/dev/mapper/vg_data-lv_oradata  150G   67G   84G  45% /oradata
/dev/mapper/vg_data-lv_backup   100G   47G   54G  47% /backup

╰──🚀 free -g
               total        used        free      shared  buff/cache   available
Mem:              31          28           0           0           2           2
Swap:              5           4           1
```

2 GB available, 4 of 5 GB swap used. On a box running an OMS, WebLogic, an agent and a 10 GB SGA. I went looking for the hog:

```bash
╰──🚀 ps -eo pid,user,rss,comm --sort=-rss | head -8
    PID USER       RSS COMMAND
1177665 oracle   2139604 java
1157717 oracle   1052280 java
1175543 oracle   827640 java
1177719 oracle   539372 java
1179435 oracle   460660 java
1158270 oracle   354636 java
3814726 oracle   242656 ora_j000_cdb01e
```

The JVMs add up to about 5.4 GB. Nowhere near 28. But `shared 0` with a 9 GB SGA means the SGA is in HugePages, which `free` counts as "used" the moment they're reserved:

```bash
╰──🚀 grep -i huge /proc/meminfo
AnonHugePages:   2686976 kB
ShmemHugePages:        0 kB
FileHugePages:         0 kB
HugePages_Total:   10240
HugePages_Free:     5455
HugePages_Rsvd:        0
HugePages_Surp:        0
Hugepagesize:       2048 kB
Hugetlb:        20971520 kB
```

**20 GB reserved. 5,455 pages free. 10.7 GB of RAM nobody could use.** The SGA needed about 4,785 pages. Someone had sized the pool for a much bigger SGA at some point and never came back.

`use_large_pages` was `TRUE`, so the instance falls back to normal pages if the pool is ever short. Safe to shrink with the database running, because shrinking only releases free pages:

```bash
─🚀 grep -r nr_hugepages /etc/sysctl.conf /etc/sysctl.d/
/etc/sysctl.d/01-oracle-tuning.conf:vm.nr_hugepages=10240

# as root, after backing up the file and changing it to 5000
╰──💣 sysctl -w vm.nr_hugepages=5000
vm.nr_hugepages = 5000
╰──💣 grep -i hugepages_ /proc/meminfo
HugePages_Total:    5000
HugePages_Free:      215
HugePages_Rsvd:        0
HugePages_Surp:        0
╰──💣 free -g
               total        used        free      shared  buff/cache   available
Mem:              31          17          10           0           2          13
Swap:              5           4           1
```

| | Before | After |
|---|---|---|
| HugePages reserved | 10,240 (20 GB) | 5,000 (9.8 GB) |
| HugePages free | 5,455 | 215 |
| Memory available | **2 GB** | **13 GB** |

Eleven gigabytes back, no restart. If you ever raise `sga_target`, raise `nr_hugepages` with it.

> **Note:** `AnonHugePages: 2.6 GB` means Transparent HugePages is on. Oracle recommends turning THP off on database hosts. That needs a boot parameter and a reboot, so it's its own change, not part of this one.

---

## Getting the 26ai Software

The 26ai download page offers two things for Linux. An RPM:

```text
Linux (Intel x86-64) (64-bit) (OL9)
oracle-ai-database-ee-26ai-1.0-1.el9.x86_64.rpm
2,147,521,380 bytes
```

And a gold-image zip:

```text
Database Home
LINUX.X64_2326100_db_home.zip
2,406,058,543 bytes
SHA256 2a5d2583df076209e624dff750829f9a562473c27c8f926d546cf9ad2a1a2efd
```

I skipped the RPM. It installs to a fixed `/opt/oracle` path, it's built around creating a new database, and "1.0-1" tells you nothing about which RU is inside. The zip's name does: `2326100` is 23.26.1.0.0, the certified release. It unzips into whatever home you want, next to the 19c one.

The preinstall RPM was a small surprise. It isn't in Red Hat's repos, only Oracle Linux's:

```bash
╰──💣 dnf list oracle-ai-database-preinstall*
...
Error: No matching Packages to list
```

The 19c preinstall RPM was already installed (installed from a downloaded file, for the same reason). 26ai's OS requirements are close to 19c's, and `runInstaller` checks them anyway. So I skipped it and let the installer tell me what was missing.

---

## Software-Only Install

```bash
╰──🚀 echo "2a5d2583df076209e624dff750829f9a562473c27c8f926d546cf9ad2a1a2efd  LINUX.X64_2326100_db_home.zip" | sha256sum -c -
LINUX.X64_2326100_db_home.zip: OK
╰──🚀 mkdir -p /u01/app/oracle/product/26.0.0/dbhome_1
╰──🚀 cd /u01/app/oracle/product/26.0.0/dbhome_1
╰──🚀 unzip -q /backup/software/LINUX.X64_2326100_db_home.zip
```

The new home should use the same OS groups as the old one:

```bash
╰──🚀 grep -E "define SS_" /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/lib/config.c
#define SS_DBA_GRP "dba"
#define SS_OPER_GRP "oper"
#define SS_ASM_GRP ""
#define SS_BKP_GRP "backupdba"
#define SS_DGD_GRP "dgdba"
#define SS_KMT_GRP "kmdba"
#define SS_RAC_GRP "racdba"
```

Heads-up if you're copying a 19c response file: **the 23ai/26ai response file keys changed.** `oracle.install.option` is now `installOption`, `oracle.install.db.OSDBA_GROUP` is now `OSDBA`, and so on. Strip the comments from the shipped template to see them:

```bash
╰──🚀 grep -vE '^\s*#|^\s*$' $ORACLE_HOME/install/response/db_install.rsp | head -14
oracle.install.responseFileVersion=/oracle/install/rspfmt_dbinstall_response_schema_v23.0.0
installOption=
UNIX_GROUP_NAME=
INVENTORY_LOCATION=
ORACLE_HOME=
ORACLE_BASE=
installEdition=
OSDBA=
OSOPER=
OSBACKUPDBA=
OSDGDBA=
OSKMDBA=
OSRACDBA=
executeRootScript=
```

For software only, that top block is all you fill in:

```properties
oracle.install.responseFileVersion=/oracle/install/rspfmt_dbinstall_response_schema_v23.0.0
installOption=INSTALL_DB_SWONLY
UNIX_GROUP_NAME=oinstall
INVENTORY_LOCATION=/u01/app/oraInventory
ORACLE_HOME=/u01/app/oracle/product/26.0.0/dbhome_1
ORACLE_BASE=/u01/app/oracle
installEdition=EE
OSDBA=dba
OSOPER=oper
OSBACKUPDBA=backupdba
OSDGDBA=dgdba
OSKMDBA=kmdba
OSRACDBA=racdba
executeRootScript=false
```

```bash
unset ORACLE_SID TNS_ADMIN
export ORACLE_HOME=/u01/app/oracle/product/26.0.0/dbhome_1
cd $ORACLE_HOME
./runInstaller -silent -responseFile /backup/software/db26ai_swonly.rsp
```

One failed prereq:

```text
Swap Size: This is a prerequisite condition to test whether sufficient total swap space is available on the system.
Severity: IGNORABLE
Overall status: VERIFICATION_FAILED
Error message: PRVF-7573 : Sufficient swap size is not available on node "omshost" [Required = 16GB (1.6777216E7KB) ; Found = 6GB (6291452.0KB)]
-----------------------------------------------
[WARNING] [INS-13014] Target environment does not meet some optional requirements.
```

A formula check (half of RAM). Ignorable, especially with 13 GB of memory freshly available. The log looks scarier than it is if you grep it carelessly:

```bash
╰──🚀 grep -iE "VERIFICATION_FAILED|Severity" installActions*.log | sort | uniq -c
      2 actionable.validation.advisor.severity = FATAL
      1 INFO:  [Oct 30, 2026 12:11:35 PM] Overall status: VERIFICATION_FAILED
     18 INFO:  [Oct 30, 2026 12:11:35 PM] Severity: CRITICAL
      8 INFO:  [Oct 30, 2026 12:11:35 PM] Severity: IGNORABLE
     ...
```

"Severity: CRITICAL" is the **category** of each check, logged for the ones that pass too. The question that matters is which tasks didn't succeed:

```bash
╰──🚀 grep "TASK_SUMMARY" installActions*.log | grep -v ":SUCCESSFUL:"
TaskSwapSize:Swap Size[CHECK_SWAP_SIZE]:TASK_SUMMARY:FAILED:IGNORABLE:VERIFICATION_FAILED:Total time taken [105 Milliseconds]
```

Just swap. The 19c preinstall RPM had covered everything else. Then `root.sh` as root, and:

```bash
╰──🚀 $ORACLE_HOME/bin/sqlplus -v

SQL*Plus: Release 23.26.1.0.0 - Production
Version 23.26.1.0.0
```

> **Gotcha:** I almost put `cdb01e` in the AutoUpgrade config. That's what `ps` showed in `ora_j000_cdb01e`. Process names are truncated to 15 characters. `/etc/oratab` said `cdb01em`. Read the SID from oratab, never from `ps`.

---

## AutoUpgrade: First Analyze

```properties
global.autoupg_log_dir=/backup/software/autoupgrade/logs
upg1.source_home=/u01/app/oracle/product/19.0.0/dbhome_1
upg1.target_home=/u01/app/oracle/product/26.0.0/dbhome_1
upg1.sid=cdb01em
upg1.restoration=yes
upg1.timezone_upg=yes
```

`restoration=yes` gets you a guaranteed restore point before deploy. `timezone_upg=yes` takes the time zone file from 32 to whatever the new home ships.

Analyze is read-only. Database open, OMS running:

```text
╰──🚀 $ORACLE_HOME/jdk/bin/java -jar /backup/software/autoupgrade.jar \
  -config /backup/software/omr_26ai.cfg -mode analyze -noconsole
AutoUpgrade 26.6.260925 launched with default internal options
Processing config file ...
+--------------------------------+
| Starting AutoUpgrade execution |
+--------------------------------+
1 CDB(s) plus 2 PDB(s) will be analyzed
Job 100 database cdb01em
...
Job 100 completed
------------------- Final Summary --------------------
Number of databases            [ 1 ]

Jobs finished                  [1]
Jobs failed                    [0]

Checks Report
+------------+------+-----------+---------+-------+-------+
| Job Number | INFO | RECOMMEND | WARNING | ERROR | Total |
+------------+------+-----------+---------+-------+-------+
| 100        |   26 |        16 |      17 |     2 |    61 |
+------------+------+-----------+---------+-------+-------+
```

Thirty-five seconds. Two errors, both in `PDBEMDB`:

![AutoUpgrade analyze report, PDBEMDB: INVALID_USR_TABLEDATA and PURGE_RECYCLEBIN errors](/images/2026-12-09-oem-omr-19c-to-26ai/01-analyze-job100-errors.png)
*Job 100. Both errors are in the EM repository PDB. Neither is in the root.*

---

## Reading the Report Like an EM DBA

**`PURGE_RECYCLEBIN`, 146 objects.** EM's own partition maintenance and purge jobs drop a lot of objects. Purge it, and purge it **again** right before deploy, because EM keeps filling it until the OMS is down.

**`INVALID_USR_TABLEDATA`.** Which tables?

```sql
SQL> select distinct owner, table_name from dba_tab_cols where data_upgraded = 'NO' order by 1,2;

OWNER                TABLE_NAME
-------------------- -----------------------------------
SYSMAN               EM_EVENT_ADR_BLACKOUT_STATE_E
SYSMAN               EM_EVENT_BLACKOUT_BACKLOG_E
SYSMAN               EM_EVENT_BUS_TABLE
SYSMAN               EM_EVENT_RECONCILE_STATE_E
SYSMAN               EM_NOTIFY_BLACKOUT_BACKLOG_E
SYSMAN               EM_NOTIFY_QTABLE
SYSMAN               EM_NOTIFY_REQUEUE_E
SYSMAN               EM_RULE_SIM_EVTS_E

8 rows selected.
```

These are EM's **event bus and notification AQ queue tables**. The fix is `ALTER TABLE ... UPGRADE INCLUDING DATA`, which needs an exclusive lock on tables the OMS writes to constantly. Not while the OMS is up. They went into the outage window. (Size check said 1 MB and 0 MB for the two with segments, the other six were empty. Seconds of work.)

Then the warnings. Most were routine. Three weren't.

**`DESUPPORT_92_WRAP_FORMAT`.**

![AutoUpgrade warning: DESUPPORT_92_WRAP_FORMAT, PL/SQL wrapped with 9.2 format found](/images/2026-12-09-oem-omr-19c-to-26ai/02-analyze-92-wrap-warning.png)
*26ai refuses 9.2-wrapped PL/SQL by default (PLS-01918). The report hands you the query to find it.*

Running that query in `PDBEMDB`:

```sql
OWNER                OBJECT_NAME                         OBJECT_TYPE
-------------------- ----------------------------------- -----------------------
SYSMAN               DM_FMTLIB                           PACKAGE BODY
```

Oracle's own EM package. The data masking format library. The same package that was invalid before the RU14 patch in part 1. The guidance says rewrap, or set the deprecated `PERMIT_92_WRAP_FORMAT=TRUE`. You can't rewrap Oracle's code. I was about to settle for the parameter, then went looking for where EM keeps the source:

```bash
╰──🚀 find /u01/app/oracle/middleware/oms_home -iname "*fmtlib*"
.../plugins/oracle.sysman.db.oms.plugin_24.1.1.0.0/sql/db/latest/masking/dm_fmtlib_pkgdef.sql
.../plugins/oracle.sysman.db.oms.plugin_24.1.1.0.0/sql/db/latest/masking/dm_fmtlib_pkgbody.sql
.../plugins/oracle.sysman.db.oms.plugin_24.1.1.0.0/sql/db/latest/masking/dm_fmtlib_pkgbody.plb
```

Two body files. Which one is which?

```bash
╰──🚀 grep -c "^abcd$" dm_fmtlib_pkgbody.plb
15
╰──🚀 wc -l dm_fmtlib_pkgbody.sql dm_fmtlib_pkgbody.plb
  5198 dm_fmtlib_pkgbody.sql
 15557 dm_fmtlib_pkgbody.plb
╰──🚀 grep -n -iE "create or replace|wrapped" dm_fmtlib_pkgbody.sql
73:CREATE OR REPLACE PACKAGE BODY DM_FMTLIB
```

The `.plb` has the `abcd` lines of 9.2 wrapping. That's what's in the repository. The `.sql` is **5,198 lines of plain, unwrapped PL/SQL**. Same package, same plugin version. Reload from the `.sql` and the problem goes away without the deprecated parameter.

**`HIDDEN_PARAMS`: `_allow_insert_with_update_check`.** AutoUpgrade recommends removing underscore parameters. EM requires this one on its repository. Don't set `remove_underscore_parameter=true`.

**`MAINTENANCE_WINDOW`.** The report lists your autotask windows (Friday 22:00, Saturday 06:00 here). Don't run the deploy across them.

---

## Detour: The Listener Had Been Dead for a Week

Two weeks later, scheduling the window, I checked which home the listener ran from. It didn't run from any home.

```bash
╰──🚀 ps -ef | grep tnslsnr | grep -v grep
╰──🚀 lsnrctl status
Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=omshost.example.com)(PORT=1521)))
TNS-12541: TNS:no listener
 TNS-12560: TNS:protocol adapter error
  TNS-00511: No listener
   Linux Error: 111: Connection refused
Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=IPC)(KEY=EXTPROC1521)))
TNS-12541: TNS:no listener
...
```

And the OMS reaches its repository through exactly that port:

```text
╰──🚀 emctl config oms -list_repos_details
Repository Connect Descriptor : (DESCRIPTION=(ADDRESS_LIST=(ADDRESS=(PROTOCOL=TCP)(HOST=omshost.example.com)(PORT=1521)))(CONNECT_DATA=(SERVICE_NAME=pdbemdb.example.com)))
Repository User : SYSMAN
```

The listener log just stopped:

```text
06-NOV-2026 18:30:34 * (CONNECT_DATA=(CID=(PROGRAM=OMS)...)(SERVICE_NAME=pdbemdb.example.com)) * ... * establish * pdbemdb.example.com * 0
...
06-NOV-2026 18:34:19 * ping * 0
WARNING: Subscription for node down event still pending
06-NOV-2026 18:34:19 * (CONNECT_DATA=...(COMMAND=status)...) * status * 0
```

No `stop` command. No shutdown message. A burst of OMS reconnects a few minutes before, then nothing. The process died on Nov 6. I was looking at this on Nov 13. Restarted it, the services registered, and:

```text
WebTier is Down
Oracle Management Server is Down
JVMD Engine is Down
```

**EM had been down for about a week and nothing told anyone. Because the thing that tells people is EM.**

`emctl start oms`, agent caught up within a minute. Then I took the win: the stack was proven healthy on 19c, RU14 and a working listener before I changed anything. If the OMS hadn't come up for some other reason, I'd much rather know before the upgrade than after.

> **Warning:** If your OEM repository lives on the OMS host, put an out-of-band check on that host. A ten-line cron script that runs `lsnrctl status` and `emctl status oms` and emails on failure would have caught this the same evening.

---

## The Window

Everything ran inside `tmux`, recorded with `script`. A deploy that dies because your VPN blinked is not a story you want to tell.

```bash
tmux new -s omr26ai
script -a /backup/software/omr26ai_upgrade_$(date +%Y%m%d_%H%M).log
```

Pre-window, with EM still up: load the unified audit spill files (one of the warnings) and check the FRA has room for the restore point.

```sql
SQL> alter session set container=PDBEMDB;
SQL> exec dbms_audit_mgmt.load_unified_audit_files;
PL/SQL procedure successfully completed.
```

### Stop EM

Blackout first, so nobody gets paged, then the OMS. `-all` takes the Admin Server down too, so nothing in WebLogic holds repository connections:

```text
╰──🚀 date
Fri Nov 13 11:33:12 AM EST 2026
╰──🚀 emctl start blackout OMR_26AI_UPG -nodeLevel
Blackout OMR_26AI_UPG added successfully
EMD reload completed successfully

╰──🚀 emctl stop oms -all
Stopping Oracle Management Server...
WebTier Successfully Stopped
Oracle Management Server Successfully Stopped
AdminServer Successfully Stopped
Oracle Management Server is Down
JVMD Engine is Down
```

### Remove EM jobs and reload DM_FMTLIB

As SYSMAN, in `PDBEMDB`:

```sql
SQL> select count(*) em_jobs_before from user_scheduler_jobs;

EM_JOBS_BEFORE
--------------
            43

SQL> exec emd_maintenance.remove_em_dbms_jobs;

PL/SQL procedure successfully completed.

SQL> select count(*) em_jobs_after from user_scheduler_jobs;

EM_JOBS_AFTER
-------------
            0
```

Then spec and body from the same plugin directory, so they match:

```sql
SQL> @.../plugins/oracle.sysman.db.oms.plugin_24.1.1.0.0/sql/db/latest/masking/dm_fmtlib_pkgdef.sql
SQL> @.../plugins/oracle.sysman.db.oms.plugin_24.1.1.0.0/sql/db/latest/masking/dm_fmtlib_pkgbody.sql
...
Package body created.

SQL> show errors package body dm_fmtlib
No errors.
SQL> select object_type, status from user_objects where object_name='DM_FMTLIB';

OBJECT_TYPE             STATUS
----------------------- -------
PACKAGE                 VALID
PACKAGE BODY            VALID
```

### Upgrade the queue tables

As SYS, in `PDBEMDB`. Purge the recycle bin again, then the eight tables:

```sql
purge dba_recyclebin;

alter table SYSMAN.EM_EVENT_ADR_BLACKOUT_STATE_E upgrade including data;
alter table SYSMAN.EM_EVENT_BLACKOUT_BACKLOG_E   upgrade including data;
alter table SYSMAN.EM_EVENT_BUS_TABLE            upgrade including data;
alter table SYSMAN.EM_EVENT_RECONCILE_STATE_E    upgrade including data;
alter table SYSMAN.EM_NOTIFY_BLACKOUT_BACKLOG_E  upgrade including data;
alter table SYSMAN.EM_NOTIFY_QTABLE              upgrade including data;
alter table SYSMAN.EM_NOTIFY_REQUEUE_E           upgrade including data;
alter table SYSMAN.EM_RULE_SIM_EVTS_E            upgrade including data;
```

Then the check. Which returned **ten** rows instead of zero. Different names, too:

```text
OWNER      TABLE_NAME                          OBJECT_TYPE             STATUS
---------- ----------------------------------- ----------------------- -------
SYSMAN     AQ$EM_EVENT_BUS_TABLE               VIEW                    INVALID
SYSMAN     AQ$EM_NOTIFY_QTABLE                 VIEW                    INVALID
SYSMAN     AQ$_EM_EVENT_BUS_TABLE_F            VIEW                    INVALID
SYSMAN     AQ$_EM_NOTIFY_QTABLE_F              VIEW                    INVALID
SYSMAN     EM_EVENT_ADR_BLACKOUT_STATE         VIEW                    INVALID
SYSMAN     EM_EVENT_BLACKOUT_BACKLOG           VIEW                    INVALID
SYSMAN     EM_EVENT_RECONCILE_STATE            VIEW                    INVALID
SYSMAN     EM_NOTIFY_BLACKOUT_BACKLOG          VIEW                    INVALID
SYSMAN     EM_NOTIFY_REQUEUE                   VIEW                    INVALID
SYSMAN     EM_RULE_SIM_EVTS                    VIEW                    INVALID
```

The tables were gone from the list. What remained were the **AQ views on top of them**, invalidated by the DDL. `dba_tab_cols` covers views too, and an invalid view still carries the old column metadata. Along with them:

```text
OWNER      OBJECT_TYPE               COUNT(*)
---------- ----------------------- ----------
SYSMAN     EVALUATION CONTEXT               2
SYSMAN     PACKAGE BODY                     6
SYSMAN     QUEUE                            2
SYSMAN     RULE SET                         4
SYSMAN     VIEW                            10
SYSMAN_RO  SYNONYM                         12
SYSMAN_ZDT SYNONYM                          5
```

Everything downstream of the queue tables. `utlrp` in `PDBEMDB`:

```text
OBJECTS WITH ERRORS
-------------------
                  0

ERRORS DURING RECOMPILATION
---------------------------
                          0
```

Both checks then returned `no rows selected`.

> **Gotcha:** My first check after the `ALTER TABLE`s said "no rows" and I nearly moved on. New sqlplus session. It had landed in `CDB$ROOT`, where none of these objects exist. Set the container again every single time you reconnect.

### The flag that wouldn't clear

Analyze again. The gate:

```text
+------------+------+-----------+---------+-------+-------+
| Job Number | INFO | RECOMMEND | WARNING | ERROR | Total |
+------------+------+-----------+---------+-------+-------+
| 102        |   26 |        17 |      16 |     0 |    59 |
+------------+------+-----------+---------+-------+-------+
```

Zero errors. But warnings only dropped by one, and I expected two gone. The one still there:

```bash
╰──🚀 grep -oE "CheckName: (DESUPPORT_92_WRAP_FORMAT|UNIAUD_RECORDS_IN_FILE)" .../102/prechecks/cdb01em_preupgrade.html
CheckName: DESUPPORT_92_WRAP_FORMAT
```

AutoUpgrade's own query still flagged `DM_FMTLIB`, recreated that morning:

```text
OWNER   OBJECT_NAME   OBJECT_TYPE    LAST_DDL_
SYSMAN  DM_FMTLIB     PACKAGE BODY   13-NOV-26
```

But the source in the dictionary was readable:

```sql
SQL> select line, substr(text,1,100) text from dba_source
     where owner='SYSMAN' and name='DM_FMTLIB' and type='PACKAGE BODY' and line <= 5 order by line;

      LINE TEXT
---------- ----------------------------------------------------------------------
         1 PACKAGE BODY DM_FMTLIB
         2 IS
         3 -- ************************************************************************** --
         4 --                                                                            --
         5 --           Package PRIVATE constants, procedures, and functions             --

TOTAL_LINES
-----------
       5123
```

So what was the check actually looking at? Go back to the query in the report: `bitand(o.flags, 8388608) = 8388608` against **`SYS.OBJ$.FLAGS`**. That's bit 23 of an internal bitmask on the object's dictionary row. It doesn't read the source at all.

My reading of it (`OBJ$` flag bits aren't documented, so this is inference from the evidence, not something Oracle says): `CREATE OR REPLACE` reuses the existing `OBJ$` row. It stored the new plain source and left the old bit set. `DROP` followed by `CREATE` gives the object a fresh row.

Dropping only the **body** is safe here: the spec stays valid so dependents aren't touched, the OMS is down, EM's jobs are gone, and the `.plb` is right there as a fallback.

```sql
-- as SYSMAN
drop package body dm_fmtlib;
@.../masking/dm_fmtlib_pkgbody.sql
```

```sql
-- as SYS in PDBEMDB
SQL> select da.owner, da.object_name, da.object_type
     from dba_objects da, sys.obj$ o
     where da.object_id = o.obj# and bitand(o.flags, 8388608) = 8388608
     and o.owner# != 0;

no rows selected
```

Gone. Final analyze:

```text
+------------+------+-----------+---------+-------+-------+
| Job Number | INFO | RECOMMEND | WARNING | ERROR | Total |
+------------+------+-----------+---------+-------+-------+
| 103        |   26 |        17 |      15 |     0 |    58 |
+------------+------+-----------+---------+-------+-------+
```

| Job | Errors | Warnings | What changed |
|---|---|---|---|
| 100 (Oct 30) | 2 | 17 | first look |
| 101 (Nov 13) | 1 | 17 | recycle bin purge held; new AWR recommendation (358 MB of AWR, ignored) |
| 102 | 0 | 16 | queue tables upgraded, audit files loaded |
| 103 | 0 | 15 | `DM_FMTLIB` flag cleared |

Strictly speaking the stale flag wouldn't have broken anything. The compiler reads the source, and the source was clean. I cleared it anyway. A report with only reviewed and accepted warnings means anything new during deploy stands out.

![AutoUpgrade status page for job 101: PRECHECKS SUCCESS in 29 seconds, 19.31.0.0.0 to 23.26.1.0.0](/images/2026-12-09-oem-omr-19c-to-26ai/03-autoupgrade-status-job101.png)
*The status page is the summary. The Checks Report link behind it is where the detail lives.*

### Deploy

No `-noconsole` this time, so I get the `upg>` prompt to watch from:

```text
╰──🚀 date
Fri Nov 13 12:07:33 PM EST 2026
╰──🚀 $ORACLE_HOME/jdk/bin/java -jar /backup/software/autoupgrade.jar \
  -config /backup/software/omr_26ai.cfg -mode deploy
AutoUpgrade 26.6.260925 launched with default internal options
Processing config file ...
+--------------------------------+
| Starting AutoUpgrade execution |
+--------------------------------+
1 CDB(s) plus 2 PDB(s) will be processed
Type 'help' to list console commands
upg>
```

```text
upg> lsj
+----+-------+---------+---------+-------+----------+-------+----------------+
|Job#|DB_NAME|    STAGE|OPERATION| STATUS|START_TIME|UPDATED|         MESSAGE|
+----+-------+---------+---------+-------+----------+-------+----------------+
| 104|cdb01em|PREFIXUPS|EXECUTING|RUNNING|  12:07:35| 5s ago|Executing fixups|
+----+-------+---------+---------+-------+----------+-------+----------------+
```

Past `GRP` already, so the restore point exists. `status -job 104` is the better view:

```text
Stages
        SETUP            <1 min
        GRP              <1 min
        PREUPGRADE       <1 min
        PRECHECKS        <1 min
        PREFIXUPS        ~1 min (RUNNING)
        DRAIN
        DBUPGRADE
        ...

Stage-Progress Per Container

        +--------+---------+
        |Database|PREFIXUPS|
        +--------+---------+
        |CDB$ROOT|    29 % |
        |PDB$SEED|    0  % |
        | PDBEMDB|    0  % |
        +--------+---------+
```

Then all three dropped to 0% at once, which looks alarming. It's just the per-container counters resetting between fixup batches. A minute later:

```text
upg> lsj
| 104|cdb01em|DBUPGRADE|EXECUTING|RUNNING|  12:07:35|20s ago|0%Upgraded CDB$ROOT|
```

19c drained and shut down, the database now running from the 26ai home in upgrade mode. Root first, then the two PDBs in parallel:

```text
        DBUPGRADE        ~22 min (RUNNING)

        +--------+---------+
        |Database|DBUPGRADE|
        +--------+---------+
        |CDB$ROOT|    100% |
        |PDB$SEED|    0  % |
        | PDBEMDB|    0  % |
        +--------+---------+
```

The PDBs sit at 0% while the root recompiles. The stage log directory tells you more than the console does:

```text
-rw-r-----. 1 oracle oinstall        0 Nov 13 12:32 catupgrd20261113120735cdbroot_datapatch_upgrade.err
-rw-r-----. 1 oracle oinstall     2217 Nov 13 12:32 upg_summary.log
-rw-r-----. 1 oracle oinstall 41870931 Nov 13 12:34 catupgrd20261113120735cdbroot0.log
...
-rw-r-----. 1 oracle oinstall        0 Nov 13 12:34 cdb01em_cdbroot.success
-rw-r-----. 1 oracle oinstall        0 Nov 13 12:34 cdb01em_autocompile20261113123443cdbroot.log
```

`cdb01em_cdbroot.success` is the marker you want. Empty datapatch `.err` is the other.

Some useful things I learned about the console, the hard way:

- It doesn't understand shell commands. I pasted a restore-point check into it. "Unrecognized cmd", four times. Harmless. Use a second tmux window (`Ctrl-b c`) for shell work.
- No command history. Arrow keys print `^[[A`.
- **When the job finishes, the console exits back to bash.** I typed `status -job 104`, got `-bash: status: command not found`, and had a moment of panic before realising it meant the job was done.

```text
[Stage Name]    POSTFIXUPS
[Start Time]    2026-11-13 12:57:11
[Duration]      0:10:46
------------------------------------------
[Stage Name]    POSTUPGRADE
[Status]        SUCCESS
[Start Time]    2026-11-13 13:07:57
[Duration]      0:00:12
------------------------------------------
[Stage Name]    SYSUPDATES
[Status]        SUCCESS
[Start Time]    2026-11-13 13:08:10
[Duration]      0:00:00
```

`autoupgrade_err.log`: 0 bytes. And `upg_summary.log`:

```text
Oracle XDK                             UPGRADED     23.26.1.0.0  00:01:05
Oracle Database Java Packages          UPGRADED     23.26.1.0.0  00:00:08
OLAP Analytic Workspace                UPGRADED     23.26.1.0.0  00:00:08
Oracle Label Security                  UPGRADED     23.26.1.0.0  00:00:04
Oracle Database Vault                  UPGRADED     23.26.1.0.0  00:00:32
Oracle Text                            UPGRADED     23.26.1.0.0  00:00:20
Oracle Workspace Manager               UPGRADED     23.26.1.0.0  00:00:38
Oracle Real Application Clusters       UPGRADED     23.26.1.0.0  00:00:00
Oracle XML Database                    UPGRADED     23.26.1.0.0  00:00:34
Spatial                                UPGRADED     23.26.1.0.0  00:02:20
Oracle OLAP API                        UPGRADED     23.26.1.0.0  00:00:07
Datapatch                                                        00:00:03
Final Actions                                                    00:00:21
Post Upgrade                                                     00:00:12

Total Upgrade Time: 00:18:31 [CON_ID: 3 => PDBEMDB]

Database time zone version is currently at 32. It is older than the
latest time zone version data file 43 that is shipped in the target home.
Time zone upgrade is recommended using the DBMS_DST package.
Note that this message is printed before post upgrade fixups are run.

Upgrade Times Sorted In Descending Order

Total Upgrade Time: 00:19:50 [CON_ID: 1 => CDB$ROOT * ]
Total Upgrade Time: 00:18:31 [CON_ID: 3 => PDBEMDB]
Total Upgrade Time: 00:18:30 [CON_ID: 2 => PDB$SEED * ]
Grand Total Upgrade Time:    [0d:0h:44m:43s]
```

Multimedia is gone from the list, as promised. Ignore the time zone paragraph. It says itself it was printed before the fixups ran, and POSTFIXUPS is where `timezone_upg=yes` does its work.

### 5,996 invalid objects

From the 26ai home:

```sql
SQL> select banner_full from v$version;

BANNER_FULL
--------------------------------------------------------------------------------
Oracle AI Database 26ai Enterprise Edition Release 23.26.1.0.0 - Production
Version 23.26.1.0.0

SQL> show pdbs
    CON_ID CON_NAME                       OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
         2 PDB$SEED                       READ ONLY  NO
         3 PDBEMDB                        READ WRITE NO

SQL> select * from v$timezone_file;

FILENAME                VERSION     CON_ID
-------------------- ---------- ----------
timezlrg_43.dat              43          0

SQL> select con_id, comp_id, version, status from cdb_registry where status not in ('VALID','OPTION OFF');

no rows selected

SQL> select name, guarantee_flashback_database from v$restore_point;

NAME                                GUA
----------------------------------- ---
AUTOUPGRADE_9212_CDB01EM1931000     YES

SQL> show parameter compatible
compatible                           string      19.0.0

SQL> show parameter _allow_insert_with_update_check
_allow_insert_with_update_check      boolean     TRUE

SQL> select con_id, count(*) from cdb_objects where status='INVALID' group by con_id;

    CON_ID   COUNT(*)
---------- ----------
         3       5996
```

Everything good except the last number. Whose are they?

```text
OWNER            COUNT(*)
--------------- ---------
SYSMAN               4802
SYSMAN_RO             478
SYSMAN_ZDTUSER        316
MGMT_VIEW             247
SYSMAN_TYPES          141
SYSMAN_MDS             12
```

All EM. None of Oracle's own schemas. AutoUpgrade recompiles Oracle-maintained schemas and leaves application schemas to you, and to AutoUpgrade an EM repository is just a big application. `utlrp` in `PDBEMDB`, about two minutes:

```sql
SQL> select owner, object_type, count(*) from dba_objects where status='INVALID' group by owner, object_type;

no rows selected

SQL> select object_type, status from dba_objects where owner='SYSMAN' and object_name='DM_FMTLIB';

OBJECT_TYPE             STATUS
----------------------- -------
PACKAGE                 VALID
PACKAGE BODY            VALID
```

Zero. And `DM_FMTLIB` compiled on 26ai without `permit_92_wrap_format`. That was the point of all the fuss.

> **Note:** `COMPATIBLE` stays at 19.0.0 until EM has run cleanly for a while. Raise it and the restore point can't take you back.

### Move the listener

AutoUpgrade upgrades the database, not the listener. Mine was still running from the 19c home. Its config was as simple as they come, dynamic registration only, no `SID_LIST`, no `ORACLE_HOME`:

```text
LISTENER =
  (DESCRIPTION_LIST =
    (DESCRIPTION =
      (ADDRESS = (PROTOCOL = TCP)(HOST = omshost.example.com)(PORT = 1521))
      (ADDRESS = (PROTOCOL = IPC)(KEY = EXTPROC1521))
    )
  )
```

AutoUpgrade had already copied `listener.ora`, `sqlnet.ora` and `tnsnames.ora` into the new home. Smaller files, which made me nervous enough to diff them. (`diff` on this box was aliased to a `colordiff` that wasn't installed. `\diff` skips the alias.)

```text
1,3c1
< # listener.ora Network Configuration File: /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
< # Generated by Oracle configuration tools.
<
---
> # start-delta cdb01em
11c9
<
---
> # end-delta cdb01em
```

Header comments gone, AutoUpgrade's delta markers added, nothing else. Same for the other two. Switch:

```text
╰──🚀 /u01/app/oracle/product/19.0.0/dbhome_1/bin/lsnrctl stop
The command completed successfully

╰──🚀 /u01/app/oracle/product/26.0.0/dbhome_1/bin/lsnrctl start
TNSLSNR for Linux: Version 23.26.1.0.0 - Production
System parameter file is /u01/app/oracle/product/26.0.0/dbhome_1/network/admin/listener.ora
Listening on: (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=omshost.example.com)(PORT=1521)))
Listening on: (DESCRIPTION=(ADDRESS=(PROTOCOL=ipc)(KEY=EXTPROC1521)))
The listener supports no services
```

`alter system register;`, and:

```text
Service "pdbemdb.example.com" has 1 instance(s).
  Instance "cdb01em", status READY, has 1 handler(s) for this service...
```

Same host, same port, same service name as the OMS connect descriptor. So no OMS reconfiguration.

### Bring EM back

Connecting as SYSMAN **through the listener** doubles as a test of the OMS's own path:

```text
╰──🚀 sqlplus sysman@//omshost.example.com:1521/pdbemdb.example.com

Connected to:
Oracle AI Database 26ai Enterprise Edition Release 23.26.1.0.0 - Production

SQL> exec emd_maintenance.submit_em_dbms_jobs;
PL/SQL procedure successfully completed.

SQL> select count(*) em_jobs from user_scheduler_jobs;

   EM_JOBS
----------
        44

SQL> select count(*) invalid_sysman from user_objects where status='INVALID';

INVALID_SYSMAN
--------------
             0
```

43 removed, 44 back. The RU14 job set, I assume. Then:

```text
╰──🚀 emctl start oms
Starting Oracle Management Server...
WebTier Successfully Started
Oracle Management Server Successfully Started
Oracle Management Server is Up
JVMD Engine is Up

╰──🚀 emctl upload agent
EMD upload completed successfully

╰──🚀 emctl status agent | grep -iE "last successful|heartbeat status"
Last successful upload                       : 2026-11-13 13:30:37
Heartbeat Status                             : Ok
Last successful heartbeat to OMS             : 2026-11-13 13:30:11
```

EM on a 26ai repository.

---

## The Log Check That Pointed Somewhere Else

An hour later I went through the OMS logs. One thing was filling them:

```bash
╰──🚀 grep -iE "ERROR|SEVERE|ORA-[0-9]+|Exception" $LOG/emoms_pbs.trc | sed 's/^[0-9-]* [0-9:,]* //' \
  | cut -c1-150 | sort | uniq -c | sort -rn | head
    454 java.sql.SQLIntegrityConstraintViolationException: ORA-01400: cannot insert NULL into ("SYSMAN"."DB_BACKUP_HISTORY_E"."INCREMENTAL_LEVEL")
    454 [GCLoader[data] - https://omshost.example.com:3872/emd/main/] WARN  load.MetricLoadErrors ... [INSERT INT
```

An `ORA-` in the SYSMAN schema, an hour after upgrading SYSMAN's database. Very easy to blame the upgrade. So, when did it start?

```bash
╰──🚀 grep -h "ORA-01400.*DB_BACKUP_HISTORY" $LOG/emoms_pbs.trc* | cut -c1-19 | sort | head -1
2026-11-06 17:34:27
```

**A week before the upgrade.** On 19c. An hour before the listener died, as it happens. It's the backup-history metric from the central agent, sending rows with no incremental level (archivelog-only backups, at a guess). It breaks the backup reports for that target and nothing else. Its own ticket.

> **Tip:** When a post-change log check finds an error, first ask when it started. `sort | head -1` on the timestamps takes five seconds and can save you an afternoon blaming the wrong thing.

---

## Timeline

| | Time |
|---|---|
| Blackout, OMS stopped | 11:33 to 11:35 |
| EM jobs removed, `DM_FMTLIB`, queue tables, `utlrp`, re-analyzes | 11:35 to 12:07 |
| Deploy start | 12:07:35 |
| SETUP, GRP, PRECHECKS, PREFIXUPS, DRAIN | ~6 min |
| DBUPGRADE (root 19m50s, PDBs ~18m30s in parallel) | 12:13 to 12:57 |
| POSTFIXUPS (time zone 32 to 43) | 12:57 to 13:08 |
| Deploy done | 13:08:10 |
| `utlrp` (5,996 objects), listener move, EM jobs back | 13:11 to 13:24 |
| **OMS up** | **13:29** |

**EM down: 1 hour 54 minutes.** About 35 minutes of that was the `DM_FMTLIB` and queue table work plus the extra analyze runs. Next time the `DM_FMTLIB` drop and reload happens days ahead with the OMS up (it's only used by data masking), and the window is closer to 80 minutes.

---

## What's Left

| Item | |
|---|---|
| Drop restore point `AUTOUPGRADE_9212_CDB01EM1931000` | after a few stable days; watch the FRA until then |
| Update Oracle Home on the DB and listener targets in the console | Target Setup, Monitoring Configuration, to the 26ai home |
| Confirm time zone v43 in every container | `containers(database_properties)`, `DST_PRIMARY_TT_VERSION` |
| Fixed object stats | `dbms_stats.gather_fixed_objects_stats` under normal load |
| `COMPATIBLE` | only after the restore point is gone |
| Agent RU14 and the October holistic patch | from part 1, still owed |
| Root cause of the Nov 6 listener crash, plus an out-of-band monitor | separate ticket |
| THP off | separate change, needs a reboot |
| Remove the 19c home | once rollback is off the table |

---

## Lessons

1. **An EM repository is an application database with a lot of AQ.** Expect queue tables with old object types, and do them with the OMS down.
2. **Look in the db plugin before you reach for `permit_92_wrap_format`.** EM ships `DM_FMTLIB` wrapped and unwrapped side by side.
3. **`CREATE OR REPLACE` doesn't reset everything.** If a check keeps flagging an object you fixed, read what the check actually queries.
4. **AutoUpgrade leaves application schemas invalid.** On an OMR that's thousands of objects. `utlrp` before you start the OMS.
5. **Read the SID from `oratab`, not `ps`.**
6. **Keep `_allow_insert_with_update_check`.**
7. **Watch the thing that watches.** EM was dark for a week and the only alerting system was EM.
8. **Check `free -g` and `/proc/meminfo` before any big change.** I found 11 GB of RAM doing nothing.

---

## References

- [Part 1: Patching OEM 24ai From Base Release to RU14]({% post_url 2026-11-20-oem-24ai-ru14-patching-and-26ai-cert %})
- [oracle-base: Multitenant upgrade to 26ai with AutoUpgrade](https://oracle-base.com/articles/26/multitenant-upgrade-to-26-autoupgrade)
- [EM 24ai: Certification Information](https://docs.oracle.com/en/enterprise-manager/cloud-control/enterprise-manager-cloud-control/24.1/emcon/enterprise-manager-certification-information.html)
- [EM 24ai: Patching OMS and the Repository](https://docs.oracle.com/en/enterprise-manager/cloud-control/enterprise-manager-cloud-control/24.1/emadm/patching-oracle-management-service-repository.html)
- MOS Doc ID 2783831.1: PLS-01918 and the 9.2 wrap format (referenced by the AutoUpgrade report)
