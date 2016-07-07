# install mysql

sudo apt-get install mysql-server-5.6

mysql -uroot -p

netstat -nlt

sudo vi /etc/mysql/my.cnf

bind-adress = 0.0.0.0

make sure /etc/hosts.allow and hosts.deny is accessable 

# upgrading mysql to 5.6.X in ubuntu 12.04

http://ronaldbradford.com/blog/updating-mysql-on-ubuntu-12-04-lts-to-mysql-5-6-2015-04-02/


# mysqld_multi

 - mysqld_multi --example 참고
 - /etc/mysql/my.cnf 수정
 - datadir, temdir(만들어줘야됨), log-error 항목의 폴더에 mysql계정 권한 부여 sudo chown -R mysql:mysql (dir)
 - 위의 dir에 모드 수정 sudo chmod 777 (dir)
 - sudo vi /etc/apparmor.d/usr.sbin.mysqld 해서 앱아머에 폴더 접근 허용
 - mysql_install_db --datadir=(datadir) --user=mysql 실행
 - mysqld_multi start
 - mysqld_multi report
