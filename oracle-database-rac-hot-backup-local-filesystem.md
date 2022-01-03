Welcome to the dbscript wiki!
# Crontab:
#    RACDB1:
00 01 * * * [[ $(( `date +\%U` \% 2)) == 0 ]] && /backup1/hot_backup_local_alldatabase.sh
#   RACDB2:
00 01 * * * [[ $(( `date +\%U` \% 2)) == 1 ]] && /backup1/hot_backup_local_alldatabase.sh

# SHELL Script
#!/bin/sh
# Hot Backup Database RMAN Script
# Local Excute Script Release 0.2
# 2022-01-02 Modify RMAN Retention Policy to Recovery Windows 14 days
# 2021-12-19 Create by Qbase

# 判断是否为星期日，定义备份类型
if [ $[`date +%w`] == 0 ]
then
    echo "Level 0 backup requested from Schedule" 
    BACKUP_TYPE="INCREMENTAL LEVEL 0"
    bkptype="level0"
else
    echo "Level 1 backup requested from Schedule" 
    BACKUP_TYPE="INCREMENTAL LEVEL 1"
    bkptype="level1"
fi

# 从/etc/oratab中获取ORACLE HOME路径
export ORACLE_HOME=$(tail -n 1 /etc/oratab | awk -F: '{print $2}')
export PATH=$ORACLE_HOME/bin:$PATH

# 获取执行脚本的用户
BACKUP_CUSER=`id |cut -d"(" -f2 | cut -d ")" -f1`

# 获取在运行的实例名，并进行排序
inst=`ps -ef | grep pmon | grep -v grep | grep -v +ASM | awk '{print $8}' | cut -d '_' -f 3`
instsort=`echo ${inst} | tr ' ' '\n' | sort`

for sid in ${instsort[@]}
do
    export ORACLE_SID=$sid
# 剔除字符串中的末尾数字，保留数据库名
    db=${sid%[0-9]*}
# 定义RMAN备份脚本
CMD_INPUT="<< EOF
RUN {
CONFIGURE RETENTION POLICY TO RECOVERY WINDOW OF 14 DAYS;
ALLOCATE CHANNEL ch00 DEVICE TYPE DISK;
ALLOCATE CHANNEL ch01 DEVICE TYPE DISK;
BACKUP AS COMPRESSED BACKUPSET
    $BACKUP_TYPE
    SKIP INACCESSIBLE
    FILESPERSET 3
    FORMAT '/backup1/${db^^}/%T_data_%d_%I_${bkptype}_%s_%t'
    DATABASE;
    sql 'alter system archive log current';
RELEASE CHANNEL ch01;
RELEASE CHANNEL ch00;

ALLOCATE CHANNEL ch00 DEVICE TYPE DISK;
ALLOCATE CHANNEL ch01 DEVICE TYPE DISK;
BACKUP AS COMPRESSED  BACKUPSET
    filesperset 20
    FORMAT '/backup1/${db^^}/%T_arch_%d_%I_S-%e_T-%h_A-%a_%s_%t'
    SKIP INACCESSIBLE
    ARCHIVELOG ALL NOT BACKED UP 1 TIMES;
    DELETE NOPROMPT EXPIRED BACKUP OF ARCHIVELOG ALL COMPLETED BEFORE 'SYSDATE-14';
RELEASE CHANNEL ch01;
RELEASE CHANNEL ch00;

ALLOCATE CHANNEL ch00 DEVICE TYPE DISK;
BACKUP AS COMPRESSED  BACKUPSET FORMAT '/backup1/${db^^}/%T_cf_%d_%I_%s_%t' CURRENT CONTROLFILE;
RELEASE CHANNEL ch00;
crosscheck backup;
report obsolete;
delete noprompt obsolete recovery window of 14 days;
delete noprompt expired backup;
}
list backup;
EOF
"

# 定义备份日志，按照每周中的天数生成文件，0为周日
RMAN_LOG_FILE=/backup1/bkplog/hot_backup_${sid}_`date +%w`.log
if [ -f "$RMAN_LOG_FILE" ]; then
     rm -f "$RMAN_LOG_FILE"
fi  
echo "==== $0 started on `date` ===="  >> $RMAN_LOG_FILE

# 生成的备份脚本写入日志文件
echo >> $RMAN_LOG_FILE
echo "----- SCRIPT VARIABLES -----" >> $RMAN_LOG_FILE
echo >> $RMAN_LOG_FILE
set | sort | egrep '^ORACLE_|^NB_ORA_|^RMAN_|^BACKUP_|^TNS_' >> $RMAN_LOG_FILE
echo >> $RMAN_LOG_FILE
echo "----- RMAN INPUT -----" >> $RMAN_LOG_FILE
echo >> $RMAN_LOG_FILE
echo "$CMD_INPUT" >> $RMAN_LOG_FILE
echo >> $RMAN_LOG_FILE

# 执行备份脚本
if [ "$BACKUP_CUSER" = "root" ]; then
    su - $ORACLE_USER -c "rman target / log $RMAN_LOG_FILE append $CMD_INPUT"
    RSTAT=$?
else
    /bin/bash -c "rman target / log $RMAN_LOG_FILE append $CMD_INPUT"
    RSTAT=$?
fi
done

if [ "$RSTAT" = "0" ]; then
    LOGMSG="ended successfully"
else
    LOGMSG="ended in error"
fi

echo "==== $0 $LOGMSG on `date` ====" >> $RMAN_LOG_FILE 

exit $RSTAT
