1. Install xmapp, setup testLink.
http://roadtoautomation.blogspot.com/2013/09/how-to-install-and-setup-testlink-on.html

2. Export database from source testlink Server:
#!/bin/bash
set datestr=%date:~0,2%%date:~3,2%%date:~6,4% 
echo %datestr% 
mkdir \\${SomeDir}\dbbackup\%datestr%
cd \\${SomeDir}\dbbackup\%datestr%
C:\xampp\mysql\bin\mysqldump.exe --opt --lock-tables=false -u admin -p testlink > testlink_backup.sql
3. Compress testLink installation directory.
4. Import database to target machine.
mysql.exe -u admin -p testlink < C:\Users\Fazzt\Documents\temp\testlink_backup.sql
5. Unzip testLink installation directory to target machine.

Referrence:
http://blog.sina.com.cn/s/blog_512f46220100oz8d.html


