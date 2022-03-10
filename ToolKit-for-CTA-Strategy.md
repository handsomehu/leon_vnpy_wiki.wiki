# MongoDB 备份恢复：
## --备份指定库
### mongodump -d <database_name> -o <directory_backup>
## --备份指定库
### mongorestore -d <database_name> <directory_backup>

## --备份所有库
### mongodump  -u  superuser -p 123456 --authenticationDatabase admin  --port 27017 -o /root/bak 
## --恢复所有库：
### mongorestore   -u  superuser -p 123456 --port 27017  --authenticationDatabase admin  /root/bak
## --导出collection：
### mongoexport  -d VnTrader_1Min_Db -c j2009 -o ./j2009.json
## --导出collection：
### mongoimport -d VnTrader_1Min_Db --drop -c j2009 --file ./j2009.json
# MongoDB 日志与内存磁盘管理：
## MongoDB释放磁盘空间：
### ->mongo------use VnTrader_1Min_DB ------db.repairDatabase()
### 在linux shell中 df -h(查看磁盘空间）  mongostat(查看内存使用）
## MongoDB 日志清理
### 方法一：mongo------use admin-----db.runCommand({logRotate:1})
### 方法二: ps -def | grep mongod -----kill -SIGUSR1 <mongod process id>
## MongoDB文件默认存放位置
### MongoDB默认数据文件路径/var/lib/mongodb/
### MongoDB默认日志文件路径/var/log/mongodb/mongodb.log
### MongoDB可执行文件路径/usr/bin/mongo ____   /usr/bin/mongod
# Linux Zip:
## $ zip -r myfile.zip ./*            unzip -o -d /home/sunny myfile.zip
# Memo Need to change the cover command of DT common, should use abs rather than self.pos

# SSH and Mongo Stuff
mongoexport -d VnTrader_1Min_Db -c sc2110 -o ./sc2110.json
mongoimport -d VnTrader_1Min_Db --drop -c sc2110 --file ./sc2110.json
ssh-keygen -t ed25519 -C "my@hotmail.com"
git remote set-url origin git@github.com:handsomehu/vnpy192.git
