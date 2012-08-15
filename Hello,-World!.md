Here we provide the full installation guide for CubeViz for the local development (Ubuntu 12.04).
# Getting started
I suppose, that you have already installed LAMP stack on your machine. If not, please, refer to https://help.ubuntu.com/community/ApacheMySQLPHP       
My configuration for the OntoWiki site is listed below:       
```
<VirtualHost *:80>
	ServerAdmin ivan.s.ermilov@gmail.com
	ServerName ontowiki-test.vhost.tld
	ServerAlias www.ontowiki-test.vhost.tld

	DocumentRoot /var/local/ontowiki-test.vhost.tld
	<Directory />
		Options FollowSymLinks
		AllowOverride All
	</Directory>

	<Directory /var/local/ontowiki-test.vhost.tld/>
		Options Indexes FollowSymLinks MultiViews
		AllowOverride All
		Order allow,deny
		allow from all
	</Directory>

	ScriptAlias /cgi-bin/ /usr/lib/cgi-bin/
	<Directory "/usr/lib/cgi-bin">
		AllowOverride None
		Options +ExecCGI -MultiViews +SymLinksIfOwnerMatch
		Order allow,deny
		Allow from all
	</Directory>

	ErrorLog ${APACHE_LOG_DIR}/error.log

	# Possible values include: debug, info, notice, warn, error, crit,
	# alert, emerg.
	LogLevel warn

	CustomLog ${APACHE_LOG_DIR}/access.log combined

    	Alias /doc/ "/usr/share/doc/"
    	<Directory "/usr/share/doc/">
        	Options Indexes MultiViews FollowSymLinks
        	AllowOverride None
        	Order deny,allow
        	Deny from all
        	Allow from 127.0.0.0/255.0.0.0 ::1/128
    	</Directory>
</VirtualHost>
```
I suppose, you configured Apache properly and can fetch some files from the /var/local/ontowiki-test.vhost.tld folder via http://ontowiki-test.vhost.tld.      
Important:       
every vhost should be added to the /etc/hosts or {windows}/system32/drivers/etc/hosts      
you should enable alias mod for apache `sudo a2enmod alias`       
set the appropriate permissions for the /var/local/ontowiki-test.vhost.tld folder. Important to set chown to your user. Mine are:      

``` 
drwxr-sr-x  2 ivan staff 4096 Jul 11 15:06 default.vhost.tld
drwxr-sr-x 10 ivan staff 4096 Aug  6 12:45 ontowiki-odp.vhost.tld
drwxr-sr-x  2 ivan staff 4096 Aug  7 11:02 ontowiki-test.vhost.tld
drwxr-sr-x  8 ivan staff 4096 Aug  6 15:28 ontowiki.vhost.tld
drwxr-sr-x 14 ivan staff 4096 Aug  6 11:56 slidewiki.vhost.tld      
```

# Installing OntoWiki
Right now I am in the ontowiki-test site folder:      
`ivan@ivan-Latitude-E6520:/var/local/ontowiki-test.vhost.tld$`         
Clone OntoWiki in this folder:      
`git clone https://github.com/AKSW/OntoWiki.git ./`        
It is important to work on the stable version as we are interested in using (or developing) CubeViz, but not the OntoWiki itself. Make sure, that you are on the master branch:       
`git status`     
`# On branch develop`     
Switch to the master branch (not necessary):    
`git checkout master`     
`Switched to a new branch 'master'`      
Then run the make install command:     
```
make install
rm -rf cache/* logs/*
mkdir -p logs cache
chmod 777 logs cache extensions
rm -rf libraries/Zend
curl -# -O http://framework.zend.com/releases/ZendFramework-1.11.5/ZendFramework-1.11.5-minimal.tar.gz || wget http://framework.zend.com/releases/ZendFramework-1.11.5/ZendFramework-1.11.5-minimal.tar.gz
######################################################################## 100.0%
tar xzf ZendFramework-1.11.5-minimal.tar.gz
mv ZendFramework-1.11.5-minimal/library/Zend libraries
rm -rf ZendFramework-1.11.5-minimal.tar.gz ZendFramework-1.11.5-minimal
git submodule init
Submodule 'libraries/Erfurt' () registered for path 'libraries/Erfurt'
Submodule 'libraries/RDFauthor' () registered for path 'libraries/RDFauthor'
git submodule update
Permission denied (publickey).
fatal: The remote end hung up unexpectedly
Unable to fetch in submodule path 'libraries/Erfurt'
make: *** [submodules] Error 1
```
It will fail, because you do not have permissions to the AKSW git through SSH (I have one, but now I suppose that I do not). But it is not a problem. Go to the libraries folder:      
```
cd libraries
rm -R Erfurt/
rm -R RDFauthor/
git clone https://github.com/AKSW/Erfurt.git
git clone https://github.com/AKSW/RDFauthor.git
```
Then you have to go the Erfurt folder and switch it to the master branch:
```
cd Erfurt/
git checkout master **(not necessary)**
**Use Erfurt 'master' only with OW 'master' OR Erfurt 'develop' with OW 'develop'**
```
If you will try to load OW now - you will have notification about that config.ini is not found. Go to the root OW folder and create config.ini file:
```
ivan@ivan-Latitude-E6520:/var/local/ontowiki-test.vhost.tld$ cp config.ini-dist config.ini
ivan@ivan-Latitude-E6520:/var/local/ontowiki-test.vhost.tld$ geany config.ini
```
I will use virtuoso configuration for OntoWiki. You have to edit next lines:
```
1. store.backend           = virtuoso             ; zenddb, virtuoso, arc, comparer
2. 
3. store.virtuoso.dsn         = VOS
4. store.virtuoso.username    = "dba"
5. store.virtuoso.password    = "dba"
6. 
7. cache.enable       = false
8. cache.query.enable = false
9. debug = true
```
Line 1: we set database to the virtuoso. On lines 3-5 we configure DSN as VOS and set username and password for accessing virtuoso. Lines 7-8 disable caching of the OntoWiki. Cache must be disabled, otherwise CubeViz won't work (as of 07.09.2012). Line 9: add this to the end of the file; it will give you error message if something will go wrong.        
On how to setup and test Virtuoso and ODBC, please, read:     
https://github.com/AKSW/OntoWiki/wiki/VirtuosoBackend       
http://www.iodbc.org/dataspace/iodbc/wiki/iODBC/IODBCPHPHOWTO

After these steps OW should be able to load and work properly.

# Installing CubeViz
go to extensions folder, clone cubeviz there and switch to version2:
```
ivan@ivan-Latitude-E6520:/var/local/ontowiki-test.vhost.tld/extensions$ git clone https://github.com/AKSW/cubeviz.ontowiki cubeviz
ivan@ivan-Latitude-E6520:/var/local/ontowiki-test.vhost.tld/extensions/cubeviz$ git checkout version2
```
Check if the extension enabled in the default.ini file.

# Loading sample data to the Virtuoso
To load data in the virtuoso triple store we will use virtload.sh script.       
* [virtload.sh @ aksw-commons] (http://code.google.com/p/aksw-commons/source/browse/scripts/virtuoso/virtload.sh?r=6e797f18f2487a3f9d95a1d1d02d4b060a1d0de1)
* [virtload.sh @ my dropbox folder] (http://dl.dropbox.com/u/4882345/Projects/CubeViz/virtload.sh)
* [Sample dataset] (http://dl.dropbox.com/u/4882345/Projects/CubeViz/scoreboard.tar.gz)
To load dataset into your virtuoso triple store use the next command:
```
. virtload.sh scoreboard1DSD.nt http://data.lod2.eu/scoreboard/ 1111 dba dba
```

Setting permissions for the links folder:
```
ivan@ivan-Latitude-E6520:/var/local/ontowiki-test.vhost.tld/extensions/cubeviz/data/links/local$ chmod 777 http...data.lod2.eu.scoreboard./
```
Important: the folder for scoreboard dataset is already exists (http...data.lod2.eu.scoreboard.), but if you want to import different dataset you have to create the folder yourself (: and / symbols should be replaced with .)

# Test
Open your OW in the browser and choose the http://data.lod2.eu/scoreboard/ dataset. A "Data Selection" module should appear on the right side. Select data and click on the button. You should see some charts on your screen. 