1. Subversion 설치

다음 명령어를 이용하여 Subversion을 설치한다.

?
1
root@root:~$ sudo apt-get install subversion


2. 저장소 생성

Subversion의 홈 디렉토리를 "/home/svn"으로 가정한다면, 하위에 여러 개의 저장소(repository)를 둘 수 있다.
저장소는 보통 프로젝트별로 두는 경우가 많다.
예를 들어, "dev"라는 이름의 저장소를 신규로 생성하고 싶다면 다음의 명령어를 이용하면 된다.

?
1
root@root:~$ svnadmin create --fs-type fsfs /home/svn/dev

"--fs-type"은 저장소의 형식을 설정하는 것인데, 파일 시스템을 이용하는 것("fsfs")과 버클리DB를 이용하는 것("bdb")이 있다.
특별한 경우가 아니면 파일 시스템을 이용하는 것을 추천한다.


3. 저장소 설정

신규로 생성한 저장소 내에는 읽기/쓰기 권한을 비롯한 여러 가지 선택 사항을 설정할 수 있는 설정 파일이 존재한다.
설정 파일은 저장소 폴더 내의 "conf" 파일 내에 있다.

?
1
2
3
4
5
6
7
root@root:/home/svn/dev/conf$ ls -al
total 12
drwxr-xr-x 2 root root   51 11월 26 01:40 .
drwxr-xr-x 6 root root   80 12월 14  2011 ..
-rw-r--r-- 1 root root 1080 12월 14  2011 authz
-rw-r--r-- 1 root root  321 11월 26 01:40 passwd
-rw-r--r-- 1 root root 2277 12월 14  2011 svnserve.conf

3개의 파일 중 "svnserve.conf" 파일이 현재 저장소에 대한 설정 파일이다.
기본적으로 설정 파일에서는 저장소에 대한 접근 권한을 부여하는 방식을 설정하면 된다.

접근 권한 관련 설정 항목은 다음의 4가지 항목이 있다.

anon-access: 익명(anonymous) 사용자의 접근, none(금지, 기본값), read(읽기만 가능), write(읽기/쓰기 가능)로 설정 가능
auth-access: 인증한 사용자의 접근, 옵션은 "anon-access"와 동일
password-db: 저장소 사용자 계정 설정 파일 이름, 기본값은 passwd
authz-db: 저장소 사용자 그룹 및 권한 설정 파일 이름, 기본값은 authz

"password-db"와 "authz-db"는 필요할 경우 주석("#")을 해제하고,
"anon-access"와 "auth-access"는 필요에 따라 적절히 설정한다. (아래 참고)

?
1
2
3
4
5
6
7
8
...
anon-access = none
auth-access = write
...
password-db = passwd
...
# authz-db = authz
...

사용자 계정을 설정하기 위해 같은 디렉토리의 "passwd" 파일을 편집한다.
아래의 예제는 아이디 "gildong", 비밀번호 "hong1234"를 가지는 사용자 계정을 생성한 예시이다.

?
1
2
3
4
5
6
7
8
9
10
root@root:/home/svn/dev/conf$ sudo nano passwd
 
### This file is an example password file for svnserve.
### Its format is similar to that of svnserve.conf. As shown in the
### example below it contains one section labelled [users].
### The name and password for each user follow, one account per line.
 
[users]
# sally = sallyssecret
gildong = hong1234


3. Subversion 데몬의 실행

다음의 명령어로 Subversion 서버를 데몬 형태로 실행한다.
이 때 "-r" 뒤의 옵션은 저장소의 최상위 폴더로 입력하면 된다.

?
1
root@root:~$ sudo svnserve -d -r /home/svn


4. 우분투 부팅 시 Subversion 데몬의 자동 실행

명령어 "svnserve -d -r /home/site/svn"를 "/etc/rc.local" 파일 하단에 추가한다.

?
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
root@root:~$ sudo nano /etc/rc.local
 
#!/bin/sh -e
#
# rc.local
#
# This script is executed at the end of each multiuser runlevel.
# Make sure that the script will "exit 0" on success or any other
# value on error.
#
# In order to enable or disable this script just change the execution
# bits.
#
# By default this script does nothing.
 
...
# Subversion
svnserve -d -r /home/svn
 
exit 0





# 비밀번호를 평문으로 저장하겠습니까 (yes/no)? 에서 yes나 y를 눌러도 넘어가지 않을때... 
 '예' 를 입력.. 



