# openssh-server

 apt-get install openssh-server

# vim config

 colorscheme torte
 set tabstop=4
 set expandtab
 set hlsearch
 set shiftwidth=4
 set ai
 set novisualbell
 set vb t_vb=

# screen

# 시스템 업데이트
ubuntu@ubuntu-VirtualBox:~$ sudo apt-get update

# 시스템에 한국어 설치
ubuntu@ubuntu-VirtualBox:~$ sudo apt-get install language-pack-ko language-pack-ko-base -y
ubuntu@ubuntu-VirtualBox:~$ sudo vi /etc/default/locale
LANG="ko_KR.UTF-8"
LANGUAGE="ko_KR:ko:en_US:en"
ubuntu@ubuntu-VirtualBox:~$ sudo dpkg-reconfigure locales

# Build-essential 설치
ubuntu@ubuntu-VirtualBox:~$ sudo apt-get -y install git curl build-essential openssl libssl-dev python-software-properties python g++ make

# Nginx 서버 설치
ubuntu@ubuntu-VirtualBox:~$ sudo apt-get install -y nginx

# Nodejs 설치
ubuntu@ubuntu-VirtualBox:~$ sudo apt-get -y install nodejs