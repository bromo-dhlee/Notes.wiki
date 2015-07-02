# openssh-server

 apt-get install openssh-server

 sudo apt-get -y install lvm2

# vim config


# screen

# 시스템 업데이트
sudo apt-get update

# 시스템에 한국어 설치
sudo apt-get install language-pack-ko language-pack-ko-base -y

sudo vi /etc/default/locale
 - LANG="ko_KR.UTF-8"
 - LANGUAGE="ko_KR:ko:en_US:en"

sudo dpkg-reconfigure locales

# Build-essential 설치
sudo apt-get -y install git curl build-essential openssl libssl-dev python-software-properties python g++ make

# Nginx 서버 설치
sudo apt-get install -y nginx

# bootstrap 설치
sudo apt-get install -y bootstrap

# Nodejs 설치
sudo apt-get -y install nodejs

suod apt-get -y install npm

# upgrading Nodejs
sudo npm cache clean -f

sudo npm install -g n

sudo n stable


# grunt 설치
sudo npm install -g grunt

sudo npm install -g grunt-cli





