Here we provide the full installation guide for CubeViz for the local development (for **Ubuntu 12.04**). It is **not suitable** for public access! 

# Getting started

You need a fully runable LAMP environment to run OntoWiki, Virtuoso and CubeViz together! If it is not the case for you, please read this first, before you continue: https://help.ubuntu.com/community/ApacheMySQLPHP       

Lets assume, that your web root is located under **/var/www/** (if not, please adapt following commands!)

# Installing OntoWiki

Right switch to web root and install OntoWiki via:

```
cd /var/www
sudo mkdir ontowiki && sudo chmod 0777 ontowiki
cd ontowiki && git clone https://github.com/AKSW/OntoWiki.git .
```
**Important:** Chmod ontowiki root folder to 0777 can be dangerous in some cases. So please use this commands only on your **local** machine, with no public access.

If you have problems or questions, please read the following links:
* https://github.com/AKSW/OntoWiki/wiki/GetOntowikiUsers
* https://github.com/AKSW/OntoWiki/wiki/SetupDevelopers
   
Make sure, that you are on the master branch:       
```
git checkout master
```

Then run the make install command:     
```
make install
```

Now the libraries (Erfurt and RDFauthor):      
```
cd libraries
rm -R Erfurt/ && rm -R RDFauthor/
git clone https://github.com/AKSW/Erfurt.git && git clone https://github.com/AKSW/RDFauthor.git
```

Now the configuration. Go back to OntoWiki root folder and create config.ini file via:
```
cd .. && cp config.ini-dist config.ini
nano config.ini
```

**Notice:** If nano does not work, replace it with another editor.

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
Go to extensions folder (ontowiki/extensions) and clone CubeViz there:
```
cd extensions
git clone https://github.com/AKSW/cubeviz.ontowiki cubeviz
git checkout master
```

Check that the extension is enabled, in **doap.n3** search the line:
```
owconfig:enabled "true"^^xsd:boolean ;
```

If owconfig:enabled is **not** true, you have to set it.

Now, you **have to** use the install routine for CubeViz to set it up:
```
cd cubeviz && make install
```

# Loading sample data to the Virtuoso
To load data in the virtuoso triple store we will use virtload.sh script.       
* [virtload.sh @ aksw-commons] (http://code.google.com/p/aksw-commons/source/browse/scripts/virtuoso/virtload.sh?r=6e797f18f2487a3f9d95a1d1d02d4b060a1d0de1)
* [Sample dataset] (http://dl.dropbox.com/u/4882345/Projects/CubeViz/scoreboard.tar.gz) (**unzip** it after download!)

To load dataset into your virtuoso triple store use previously loaded **virtuload.sh** and **scoreboard.tar.gz**:
```
sh virtload.sh scoreboard1DSD.nt http://data.lod2.eu/scoreboard/ 1111 dba dba
```

# Test
Open your OntoWiki via http://localhost/ontowiki/ in the browser and choose the http://data.lod2.eu/scoreboard/ dataset in the left menu. A "Data Selection" module should appear on the left side. Select data and click on the button. You should see some charts on your screen. 

# Enjoy! :)