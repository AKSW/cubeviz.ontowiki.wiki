Here we provide the full installation guide for CubeViz for the local development (for **Ubuntu 12.04**).

# Getting started

You need a fully runable LAMP environment to run OntoWiki, Virtuoso and CubeViz together! If it is not the case for you, please read this first, before you continue: https://help.ubuntu.com/community/ApacheMySQLPHP       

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
It will fail, because you do not have permissions to the AKSW git through SSH. But it is not a problem. Go to the libraries folder:      
```
cd libraries
rm -R Erfurt/
rm -R RDFauthor/
git clone https://github.com/AKSW/Erfurt.git
git clone https://github.com/AKSW/RDFauthor.git
```
If you will try to browse OntoWiki in your Browser now - you will have notification about that config.ini is not found. Go to the root OntoWiki folder (_/var/local/ontowiki-test.vhost.tld_) and create config.ini file via:
```
/var/local/ontowiki-test.vhost.tld$ cp config.ini-dist config.ini
/var/local/ontowiki-test.vhost.tld$ geany config.ini
```
You **have to** use virtuoso configuration for OntoWiki. So pleae edit next lines in opened config.ini:
```
1. store.backend           = virtuoso
2. 
3. store.virtuoso.dsn         = VOS
4. store.virtuoso.username    = "dba"
5. store.virtuoso.password    = "dba"
6. 
7. cache.enable       = true
8. cache.query.enable = true
9. debug = true
```
Line 1: Set database to the virtuoso. On lines 3-5 configure DSN as VOS and set username and password for accessing virtuoso. Lines 7-8 disable caching of the OntoWiki. Line 9: add this to the end of the file; it will give you error message if something will go wrong.        

On how to setup and test Virtuoso and ODBC, please, read:     
https://github.com/AKSW/OntoWiki/wiki/VirtuosoBackend       
http://www.iodbc.org/dataspace/iodbc/wiki/iODBC/IODBCPHPHOWTO

After these steps OntoWiki should be able to load and work properly.

# Installing CubeViz
Go to extensions ( /var/local/ontowiki-test.vhost.tld/extensions ) folder and clone cubeviz there:
```
git clone https://github.com/AKSW/cubeviz.ontowiki cubeviz
git checkout master
```
Check if the extension enabled, in doap.n3 search the line:

```
owconfig:enabled "true"^^xsd:boolean ;
```

If owconfig:enabled is **not** true, you have to set it.

Now, you **have to** use the install routine for CubeViz to set it up:
```
make install
```

# Loading sample data to the Virtuoso
To load data in the virtuoso triple store we will use virtload.sh script.       
* [virtload.sh @ aksw-commons] (http://code.google.com/p/aksw-commons/source/browse/scripts/virtuoso/virtload.sh?r=6e797f18f2487a3f9d95a1d1d02d4b060a1d0de1)
* [Sample dataset] (http://dl.dropbox.com/u/4882345/Projects/CubeViz/scoreboard.tar.gz)

To load dataset into your virtuoso triple store use previously loaded **virtuload.sh** and **scoreboard.tar.gz**:
```
sh virtload.sh scoreboard1DSD.nt http://data.lod2.eu/scoreboard/ 1111 dba dba
```

# Test
Open your OntoWiki via http://ontowiki-test.vhost.tld/ in the browser and choose the http://data.lod2.eu/scoreboard/ dataset in the left menu. A "Data Selection" module should appear on the right side. Select data and click on the button. You should see some charts on your screen. 