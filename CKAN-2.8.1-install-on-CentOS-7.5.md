## 0. 前提  
CentOS7.5を最小構成でインストール  
SELinuxをdisable（テスト環境のため）  
firewalldをdisable（テスト環境のため）  

## 1. パッケージインストール  
	# yum -y install emacs epel-release
	# yum -y groupinstall base "Development tools"  
	# yum -y install kernel-devel libffi-devel.x86_64
      
標準でインストールするとPostgreSQL9.2がインストールされるのでyumから外す  
/etc/yum.repos.d/CentOS-Base.repoの[base]と[update]の最後の行に以下を追記  
  
	exclude=postgresql*
  
必要なパッケージをインストール  (すでにインストールされているものもあります)
  
	# yum -y install git httpd mod_wsgi mod_ssl xml-commons libxml2-devel libxslt-devel java-1.8.0-openjdk-devel xalan-j2 redis mercurial python-devel python-virtualenv policycoreutils-python python-pip
  
  
## 2. PostgreSQL9.6のインストール
	# yum -y localinstall https://yum.postgresql.org/9.6/redhat/rhel-7.5-x86_64/pgdg-centos96-9.6-3.noarch.rpm  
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
	$ createdb -O ckan_default ckan_default -E utf-8
	$ exit
  
/var/lib/pgsql/9.6/data/pg_hba.confを修正  
以下の行を修正する  
  
	local   all         postgres                          ident
	local   all         all                               md5
	# IPv4 local connections:
	host    all         all         127.0.0.1/32          md5
	# IPv6 local connections:
	host    all         all         ::1/128               md5
  
  
## 3. Apache Solr のダウンロードとインストール  
ダウンロードとインストールスクリプトの実行  
  
	# wget http://ftp.jaist.ac.jp/pub/apache/lucene/solr/7.4.0/solr-7.4.0.tgz
	# tar xzvf solr-7.4.0.tgz
	# cd solr-7.4.0/bin
	# ./install_solr_service.sh /root/solr-7.4.0.tgz
  
コア作成  
  
	# su solr
	$ cd /opt/solr/bin
	$ ./solr create -c ckan
	$ exit
  
自動起動  
  
	# systemctl enable solr
  
再起動して起動しているか確認する  
  
	# init 6
  
> http://　hostname　:8983/solrにアクセスしてSolr Adminの画面が表示されることを確認
  
  
## 4. CKANのダウンロードとPythonモジュールのインストール
	# pip install PasteDeploy
	# pip install PasteScript
  
CKANユーザーの作成  
  
	# useradd -m -s /sbin/nologin -d /usr/lib/ckan -c "CKAN User" ckan
	# chmod 755 /usr/lib/ckan
	# mkdir -p /usr/lib/ckan/default
	# chown ckan:ckan /usr/lib/ckan/default
	# su -s /bin/bash - ckan
  
ポスグレのパスを追記（モジュール導入時にpg_configが見つからないというエラーが出る）
  
	$ export PATH=/usr/pgsql-9.6/bin:$PATH
  
CKANのダウンロード
  
	$ virtualenv --no-site-packages /usr/lib/ckan/default
	$ . /usr/lib/ckan/default/bin/activate
  
setuptoolsのバージョンを指定してCKANをインストール（/usr/lib/ckan/default/src/ckan/requirement-setuptools.txt）  
  
	$ pip install --upgrade pip
	$ pip install setuptools==36.1
	$ pip install --ignore-installed -e git+https://github.com/okfn/ckan.git@ckan-2.8.1#egg=ckan
  
requirementsのpythonモジュールをインストール  
  
	$ pip install --ignore-installed -r /usr/lib/ckan/default/src/ckan/pip-requirements-docs.txt
	$ exit
  
  
## 5. CKANの設定
  
設定ファイルを作成  
  
	# mkdir -p /etc/ckan/default
	# chown -R ckan:ckan /etc/ckan/
	# su -s /bin/bash - ckan
	$ . /usr/lib/ckan/default/bin/activate
	$ cd /usr/lib/ckan/default/bin
	$ ./paster make-config ckan /etc/ckan/default/development.ini
	$ exit
    
/etc/ckan/default/development.iniを修正する
  
	sqlalchemy.url = postgresql://ckan_default:pass@localhost/ckan_default  #passは2で設定したもの
	host = x.x.x.x
	port = 80
	ckan.site_url = http://hostname
	ckan.site_id = default
	solr_url = http://hostname:8983/solr/#/ckan
  
(Option)アクセス数を把握するために、以下の2行を追加  
  
	ckan.tracking_enabled = true
	ckanext.stats.cache_enabled = true
  
(Option)ユーザー登録できないようにfalseに変更  
  
	ckan.auth.create_user_via_web = false
  
(Option)言語の設定  
  
	## Internationalisation Settings
	ckan.locale_default = ja
	ckan.locale_order = ja en
  
(Option)ファイルをアップロードするため、以下の3行をコメントアウト
  
	## Storage Settings
	ckan.storage_path = /var/lib/ckan/default
	ckan.max_resource_size = 100
	ckan.max_image_size = 10
  
(Option)アップロード用のフォルダを作成する  
  
	# mkdir -p /var/lib/ckan/default
	# chown ckan:ckan /var/lib/ckan/default
  
managed-schemaではなくschema.xmlを使うように/var/solr/data/ckan/conf/solrconfig.xmlを修正  
以下の行を<directoryFactory・・・・>の後くらいに追加する。
  
	<schemaFactory class="ClassicIndexSchemaFactory"/>
  
managed-schema用の設定を削除  
solrconfig.xmlから、以下の行をすべて削除する   
  
	  <updateProcessor class="solr.AddSchemaFieldsUpdateProcessorFactory" name="add-schema-fields">
	    <lst name="typeMapping">
	      <str name="valueClass">java.lang.String</str>
	      <str name="fieldType">text_general</str>
	      <lst name="copyField">
	        <str name="dest">*_str</str>
	        <int name="maxChars">256</int>
	      </lst>
	      <!-- Use as default mapping instead of defaultFieldType -->
	      <bool name="default">true</bool>
	    </lst>
	    <lst name="typeMapping">
	      <str name="valueClass">java.lang.Boolean</str>
	      <str name="fieldType">booleans</str>
	    </lst>
	    <lst name="typeMapping">
	      <str name="valueClass">java.util.Date</str>
	      <str name="fieldType">pdates</str>
	    </lst>
	    <lst name="typeMapping">
	      <str name="valueClass">java.lang.Long</str>
	      <str name="valueClass">java.lang.Integer</str>
	      <str name="fieldType">plongs</str>
	    </lst>
	    <lst name="typeMapping">
	      <str name="valueClass">java.lang.Number</str>
	      <str name="fieldType">pdoubles</str>
	    </lst>
	  </updateProcessor>

	  <!-- The update.autoCreateFields property can be turned to false to disable schemaless mode -->
	  <updateRequestProcessorChain name="add-unknown-fields-to-the-schema" default="${update.autoCreateFields:true}"
	           processor="uuid,remove-blank,field-name-mutating,parse-boolean,parse-long,parse-double,parse-date,add-schema-fields">
	    <processor class="solr.LogUpdateProcessorFactory"/>
	    <processor class="solr.DistributedUpdateProcessorFactory"/>
	    <processor class="solr.RunUpdateProcessorFactory"/>
	  </updateRequestProcessorChain>
  
schema.xmlに記載されていた、defaultSearchFieldとsolrQueryParser defaultOperatorがSolr 7からサポートされなくなったので、solrconfig.xmlのrequestHandlerに、dfとq.opの2行を追加する。  
  
	<requestHandler name="/select" class="solr.SearchHandler">
	  <lst name="defaults">
	    <str name="echoParams">explicit</str>
	    <int name="rows">10</int>
	    <str name="df">text</str>
	    <str name="q.op">AND</str>
	  </lst>
  
managed-schemaを削除する  
  
	# rm /var/solr/data/ckan/conf/managed-schema  
  
日本語用のschema.xmlを/var/solr/data/ckan/conf/の下にコピーする  
  
[schema.xml for Solr 7.3](https://github.com/isit-public/odpkg-docker/wiki/CKAN-2.8-schema.xml-(Japanese)-for-Solr-7.3)
  
who.iniのシンボリックリンクを作成する  
  
	$ ln -s /usr/lib/ckan/default/src/ckan/who.ini /etc/ckan/default/who.ini
  
データベースの初期化 (データベース初期時にエラーがでるためredisを起動しておく) 
  
	# systemctl start redis
	# systemctl enable redis
	# su -s /bin/bash - ckan
	$ . default/bin/activate
	$ cd default/src/ckan
	$ paster db init -c /etc/ckan/default/development.ini
	$ exit  
  
 ## 6. Webサーバーの設定  
  
httpdを起動して自動起動にする  
  
	# systemctl start httpd
	# systemctl enable httpd
  
/etc/ckan/default/apache.wsgiを以下の内容で新規に作成  
  
	import os
	activate_this = os.path.join('/usr/lib/ckan/default/bin/activate_this.py')
	execfile(activate_this, dict(__file__=activate_this))
	
	from paste.deploy import loadapp
	config_filepath = os.path.join(os.path.dirname(os.path.abspath(__file__)), 'development.ini')
	from paste.script.util.logging_config import fileConfig
	fileConfig(config_filepath)
	application = loadapp('config:%s' % config_filepath)
  
httpd.confを修正  
  
	ServerAdmin xxxx@xxx.xx.xx
	ServerName www.xxxxx.com:80
  
WSGIの設定を追記する
  
	WSGIScriptAlias / /etc/ckan/default/apache.wsgi
	WSGIPassAuthorization On
	
	WSGIDaemonProcess ckan_default display-name=ckan_default processes=2 threads=15
	WSGIProcessGroup ckan_default
	
	<Directory /etc/ckan/default>
	  Options Indexes FollowSymLinks
	  Order allow,deny
	  Allow from all
	  Require all granted
	</Directory>
  
管理ユーザーを登録する  
  
	# su -s /bin/bash - ckan
	$ . default/bin/activate
	$ paster --plugin=ckan sysadmin add <username> email="<email address>" -c /etc/ckan/default/development.ini
	$ exit 
    
アップロード用のフォルダのオーナーを変更
  
	# chown -R apache:apache /var/lib/ckan/default

## 7. DataStoreの設定
  
このExtentionを入れることで、CSVやExcelファイルがRDB化され、Web APIでデータの中身にアクセスできるようになる  
  
detastore_defaultユーザーとDBを作成する（パスワードを設定）
  
	# su - postgres  
	$ createuser -S -D -R -P -l datastore_default  
	$ createdb -O ckan_default datastore_default -E utf-8  
	$ exit	

/etc/ckan/default/development.iniを修正する。pluginにdatastoreを追加して、ckan_default、datastore_defaultのパスワードを入力  
  
	ckan.plugins = stats text_view image_view recline_view datastore
	ckan.datastore.write_url = postgresql://ckan_default:pass1@localhost/datastore_default
	ckan.datastore.read_url = postgresql://datastore_default:pass2@localhost/datastore_default
  
パーミッションの設定  
  
	# . /usr/lib/ckan/default/bin/activate
	# cd /usr/lib/ckan/default/src/ckan
	# paster --plugin=ckan datastore set-permissions -c /etc/ckan/default/development.ini | sudo -u postgres psql --set ON_ERROR_STOP=1
  
DataPusherをインストール  
  
	# virtualenv /usr/lib/ckan/datapusher
	# mkdir /usr/lib/ckan/datapusher/src
	# cd /usr/lib/ckan/datapusher/src
	# git clone -b stable https://github.com/ckan/datapusher.git
  
必要なPythonモジュールのインストール  
  
	# cd datapusher
	# pip install --upgrade pip
	# /usr/lib/ckan/datapusher/bin/pip install -r requirements.txt
	# /usr/lib/ckan/datapusher/bin/python setup.py develop
  
コンフィグファイルのコピー  
  
	# cp /usr/lib/ckan/datapusher/src/datapusher/deployment/datapusher.wsgi /etc/ckan/
	# cp /usr/lib/ckan/datapusher/src/datapusher/deployment/datapusher_settings.py /etc/ckan/
  
/etc/httpd/conf/httpd.confに以下の行を追加  
  
	Listen 8800
	
	#for DataPusher
	NameVirtualHost *:8800
	
	<VirtualHost *:8800>
	
	    ServerName <hostname> :8800
	
	    # this is our app
	    WSGIScriptAlias / /etc/ckan/datapusher.wsgi
	
	    # pass authorization info on (needed for rest api)
	    WSGIPassAuthorization On
	
	    # Deploy as a daemon (avoids conflicts between CKAN instances)
	    WSGIDaemonProcess datapusher display-name=demo processes=1 threads=15
	
	    WSGIProcessGroup datapusher
	
	    ErrorLog /var/log/httpd/datapusher.error.log
	    CustomLog /var/log/httpd/datapusher.custom.log combined
	
	    <Directory "/" >
	        Require all granted
	    </Directory>
	
	</VirtualHost>
  
 /etc/ckan/default/development.iniを修正する  
  
	ckan.plugins = stats text_view image_view recline_view datastore datapusher (最後にdatapusherを追加)
	ckan.datapusher.formats = ・・・　（コメントアウト）
	ckan.datapusher.url = http:// <hostname> :8800/ （コメントアウトしてホスト名を入力）
  
httpdを再起動する
  
	# systemctl start httpd  
  
## 8. PDF Viewの設定  
標準ではPDFのビューが入っていないため追加する  
  
	# . /usr/lib/ckan/default/bin/activate
	# cd /usr/lib/ckan/default/src/ckan
	# pip install ckanext-pdfview
  
 /etc/ckan/default/development.iniを修正する  
  
	ckan.plugins = stats text_view image_view recline_view pdf_view datastore datapusher 
	ckan.views.default_views = image_view text_view recline_view pdf_view
  
httpdを再起動する
  
	# systemctl start httpd 

## 9. Supervisorのインストール
バックグラウンド処理が必要なため
  
	# yum -y install supervisor
  
設定ファイルをコピーする
  
	#  cp /usr/lib/ckan/default/src/ckan/ckan/config/supervisor-ckan-worker.conf /etc/supervisord.d/supervisor-ckan-worker.ini
  
/etc/supervisord.d/supervisor-ckan-worker.iniを修正する
  
	production.ini → development.ini
	www-data →　apache
  
自動起動にしてサービスを起動する
  
	# systemctl enable supervisord
	# systemctl start supervisord
  
## 10. Redisのインストール
CKAN Harvestを利用するために必要  
  
	# yum -y install redis
  
/etc/redis.confを編集  
  
	daemonize no → daemonize yes
  
サービスを開始して自動起動にする  
  
	# systemctl start redis
	# systemctl enable redis

## 11.ckanext-harvestのインストール
他のCKANのデータセットを定期的に取得して同期を取る時に使うPlugin  
  
harvesterをインストールする  
  
	# . /usr/lib/ckan/default/bin/activate	
	# pip install -e git+https://github.com/ckan/ckanext-harvest.git#egg=ckanext-harvest
	# cd /usr/lib/ckan/default/src/ckanext-harvest/
	# pip install -r pip-requirements.txt
  
/etc/ckan/default/development.iniを修正する  
  
	ckan.plugins = ・・・harvest ckan_harvester
  
以下の4行を追記  (## Logging configurationより上に記述)
  
	ckan.harvest.mq.type = redis
	ckan.harvest.mq.hostname = localhost
	ckan.harvest.mq.port = 6379
	ckan.harvest.mq.redis_db = 0
  
データベースの初期化  
  
	# paster --plugin=ckanext-harvest harvester initdb --config=/etc/ckan/default/development.ini
	# systemctl restart httpd
  
Supervirordの設定  
  
LOGファイルの作成  
  
	# mkdir -p /var/log/ckan/std/
	# touch /var/log/ckan/std/gather_consumer.log
	# touch /var/log/ckan/std/fetch_consumer.log
  
/etc/supervisord.d/ckan_harvesting.ini　を以下の内容で新規に作成  
  
	; ===============================
	; ckan harvester
	; ===============================
	
	[program:ckan_gather_consumer]
	
	command=/usr/lib/ckan/default/bin/paster --plugin=ckanext-harvest harvester gather_consumer --config=/etc/ckan/default/development.ini
	
	; user that owns virtual environment.
	user=ckan
	
	numprocs=1
	stdout_logfile=/var/log/ckan/std/gather_consumer.log
	stderr_logfile=/var/log/ckan/std/gather_consumer.log
	autostart=true
	autorestart=true
	startsecs=10
	
	[program:ckan_fetch_consumer]
	
	command=/usr/lib/ckan/default/bin/paster --plugin=ckanext-harvest harvester fetch_consumer --config=/etc/ckan/default/development.ini
	
	; user that owns virtual environment.
	user=ckan
	
	numprocs=1
	stdout_logfile=/var/log/ckan/std/fetch_consumer.log
	stderr_logfile=/var/log/ckan/std/fetch_consumer.log
	autostart=true
	autorestart=true
	startsecs=10
  
設定を反映する  
  
	# supervisorctl reread
	# supervisorctl add ckan_gather_consumer
	# supervisorctl add ckan_fetch_consumer
	# supervisorctl start ckan_gather_consumer
	# supervisorctl start ckan_fetch_consumer
  
runコマンドを自動化する  
  
	# crontab -e
  
以下の1行を追記する（10分間隔でrunコマンドを実行）  
  
	*/10 *  *   *   *     /usr/lib/ckan/default/bin/paster --plugin=ckanext-harvest harvester run --config=/etc/ckan/default/development.ini
  
## 12.ckanext-googleanalyticsのインストール
  
インストールする。  
  
	# . /usr/lib/ckan/default/bin/activate
	# cd /usr/lib/ckan/default/src/ckan
	# pip install -e  git+https://github.com/ckan/ckanext-googleanalytics.git#egg=ckanext-googleanalytics
	# pip install -r ../ckanext-googleanalytics/requirements.txt
  
/etc/ckan/default/development.iniに以下の項目を追記する。  
  
	googleanalytics.id = UA-XXXXXXXX-X
	googleanalytics.account = XXXXXX
	googleanalytics.username = XXXXX@XXXXX.XXX
	googleanalytics.password = XXXXXXXXXXX
	
	googleanalytics_resource_prefix = /downloads/
	googleanalytics.domain = auto
	googleanalytics.track_events = true
	
	ckan.plugins = ・・・ googleanalytics
  
## 13.ckanext-extractorのインストール
本プラグインを導入する事で、ファイルの中身が全文検索エンジンの対象となる  
URL：[https://github.com/stadt-karlsruhe/ckanext-extractor](https://github.com/stadt-karlsruhe/ckanext-extractor)
  
	# . /usr/lib/ckan/default/bin/activate
	# cd /usr/lib/ckan/default
	# pip install -e git+https://github.com/stadt-karlsruhe/ckanext-extractor#egg=ckanext-extractor
	# pip install -r src/ckanext-extractor/requirements.txt
  
/etc/ckan/default/development.iniを修正
  
	ckan.plugins = ... extractor (最後に追加)
  
以下の3行を追記
  
	## Extractor Settings
	ckanext.extractor.indexed_formats = pdf txt doc docx csv xls xlsx tsv html xml application/csv application/vnd.ms-excel application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
	ckanext.extractor.indexed_fields = *
  
データベースの初期化
  
	# paster --plugin=ckanext-extractor init -c /etc/ckan/default/development.ini
  
Solrの設定変更  
/var/solr/data/ckan/conf/solrconfig.xmlを修正
  
	<lib dir="${solr.install.dir:../../../..}/contrib/extraction/lib" regex=".*\.jar" />
	<lib dir="${solr.install.dir:../../../..}/dist/" regex="solr-cell-\d.*\.jar" />
	　　↓
	<lib dir="/opt/solr-7.4.0/contrib/extraction/lib" regex=".*\.jar" />
	<lib dir="/opt/solr-7.4.0/dist/" regex="solr-cell-\d.*\.jar" />
  
/var/solr/data/ckan/conf/schema.xmlを修正  
以下の2行を追加
    
	<dynamicField name="ckanext-extractor_*" type="text_ja" indexed="true" stored="false"/>
	<copyField source="ckanext-extractor_*" dest="text"/>
  
Apacheの再起動
  
	# systemctl restart httpd
  
