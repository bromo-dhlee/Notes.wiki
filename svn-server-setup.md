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


3. Subversion 데몬의 실행

다음의 명령어로 Subversion 서버를 데몬 형태로 실행한다.
이 때 "-r" 뒤의 옵션은 저장소의 최상위 폴더로 입력하면 된다.

?
1
root@root:~$ sudo svnserve -d -r /home/svn


4. 우분투 부팅 시 Subversion 데몬의 자동 실행

명령어 "svnserve -d -r /home/site/svn"를 "/etc/rc.local" 파일 하단에 추가한다.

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


# svn ingore

svn propedit svn:ignore .



# 비밀번호를 평문으로 저장하겠습니까 (yes/no)? 에서 yes나 y를 눌러도 넘어가지 않을때... 
 '예' 를 입력.. 



# log 보기 허가

svnserver.conf파일에

anon-access = none 추가