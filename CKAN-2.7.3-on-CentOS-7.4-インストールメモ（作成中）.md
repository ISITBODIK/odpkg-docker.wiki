## 0. 前提  
CentOS7.4を最小構成でインストール  
SELinuxをdisable（テスト環境のため）  
firewalldをdisable（テスト環境のため）  

## 1. パッケージインストール  
	# yum -y install emacs git epel-release
	# yum -y groupinstall base "Development tools"  
  
標準でインストールするとPostgreSQL9.2がインストールされるのでyumから外す  

	# emacs -nw /etc/yum.repos.d/CentOS-Base.repo  
[base]と[update]の最後の行に以下を追記  
> exclude=postgresql*
  
必要なパッケージをインストール  
  
	# yum -y install httpd mod_wsgi mod_ssl xml-commons libxml2-devel libxslt-devel java-1.8.0-openjdk-devel xalan-j2 redis mercurial python-devel python-virtualenv policycoreutils-python python-pip

## 2. PostgreSQL9.6のインストール
	# yum -y localinstall https://yum.postgresql.org/9.6/redhat/rhel-7.4-x86_64/pgdg-centos96-9.6-3.noarch.rpm  
	# yum -y install postgresql96-server postgresql96-devel postgresql96-contrib postgresql96  
  
エンコードをUTF-8にする
  
	# export PGSETUP_INITDB_OPTIONS="--encoding=UTF-8 --no-locale"  
	# /usr/pgsql-9.6/bin/postgresql96-setup initdb    
  
立ち上げて、自動起動にする  
  
	# systemctl start postgresql-9.6.service
	# systemctl enable postgresql-9.6.service  
  
ユーザーとDBの作成  
  
	# su - postgres  
	$ psql -l  
	$ createuser -S -D -R -P ckan_default  
	$ exit
  
pg_hba.confを修正
	# emacs -nw /var/lib/pgsql/9.6/data/pg_hba.conf 
以下の行を修正  
  
	local   all         postgres                          ident
	local   all         all                               md5
	# IPv4 local connections:
	host    all         all         127.0.0.1/32          md5
	# IPv6 local connections:
	host    all         all         ::1/128               md5

## 3. 
