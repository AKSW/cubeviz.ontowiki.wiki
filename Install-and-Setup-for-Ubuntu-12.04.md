Here we provide the full installation guide for CubeViz on a local machine, running with **Ubuntu 12.04**. The introductions may fits to other distributions.

## 0. - Preparation

You need a fully runable LAMP environment to run OntoWiki, Virtuoso and CubeViz together! 

But before we start, here are some helpful links for you:

* [Tutorial how to use the terminal](https://help.ubuntu.com/community/UsingTheTerminal) - We need the terminal later on, if you are not familiar with that, please read this link.

## 1.1 - Installation (OntoWiki and Virtuoso already installed)

We assume that **OntoWiki** and **Virtuoso** are already installed. If not, please use one of the following Installation-parts (1.x)! 

In this case you can go further to **2. - Setup OntoWiki's connection to Virtuoso**.

## 1.2 - Installation (OntoWiki, but with MySQL-backend)

We assume that **OntoWiki** runs with a **MySQL-backend**. First, you have to install Virtuoso. In Ubuntu 12.04 it should be enough to do

```
sudo apt-get install virtuoso-server
```

After the installation you will see a prompt where you have to put in your login data for database root user. Keep in mind, that we need these data later on!

After that, you can check your installation to browsing to:

```
http://localhost:8890/
```

That should show you the Welcome page of Virtuoso Web Backend. Working? Great!

If not, maybe the **service** was not started. You can do this by yourself:

```
sudo service virtuoso-opensource-6.1 start
```

If this did not work too, please read this [Wiki page from OntoWiki](https://github.com/AKSW/OntoWiki/wiki/VirtuosoBackend). Maybe you have to get the packages by your own and setup Virtuoso.

After Virtuoso is ready to use, you can scroll down and go further with **2. Setup OntoWiki's connection to Virtuoso**

## 1.3 - Installation (no OntoWiki, no Virtuoso installed)

There is no OntoWiki and no Virtuoso on your local machine, right? We assume you are totally new to OntoWiki, so lets the installation the soft way :) 

Grab the OntoWiki package from [Downloads section](https://github.com/AKSW/cubeviz.ontowiki/downloads), for instance [this](https://github.com/downloads/AKSW/cubeviz.ontowiki/ontowiki-cubeviz.tar.gz) and download.

We assume that running [Apache2 webserver](http://wiki.ubuntuusers.de/Apache) and your web root is located under **/var/www**. If not, please adapt the following commands.

First lets give your user write access to the files (create group www, add your user and set access level for www group). **Don't** do this, if you know how to add a new folder by yourself!

```
sudo groupadd www
sudo adduser YOUR_USERNAME www
sudo chgrp www /var/www
sudo chmod g+w /var/www 
```

Now you have write access to /var/www. Switch to this directory:

```
cd /var/www
```

Copy previously downloaded OntoWiki package to /var/www

```
cp PATH_TO_OW_PACKAGE .
```

Unzip it 

```
tar -zxvf PACKAGENAME 
```

_for instance ( tar -zxvf ontowiki-cubeviz.tar.gz )_. After that, switch to the OntoWiki folder.

```
cd ontowiki-cubeviz
```

Congratulations, your OntoWiki is ready to use :) 

Now we need a running Virtuoso. Please go to **1.2 - Installation (OntoWiki, but with MySQL-backend)** and follow the introductions. Ignore the fact about MySQL-backend.

## 2. - Setup OntoWiki's connection to Virtuoso

Switch to your OntoWiki root folder

```
cd OW_ROOT
```

Open the config.ini with your favorite editor

```
nano config.ini
```

and adapt the following lines:

```
store.backend           = virtuoso

store.virtuoso.dsn         = VOS
store.virtuoso.username    = "dba" ; <== Setting you have to set
store.virtuoso.password    = "dba" ; <== Setting you have to set

cache.enable       = false
cache.query.enable = false
```

you only have to set **store.virtuoso.username** and **store.virtuoso.password** with your previously login data for Virtuoso. If you want more performance, replace the last false's for the cache with **true**:

```
cache.enable       = true
cache.query.enable = true
```

That's it! Now you should be able to get access to Virtuoso via OntoWiki. Try it out and browse to your OntoWiki.

## 3. - Install CubeViz

Go to extensions folder (e.g. ontowiki-cubeviz/extensions):

```
cd extensions
```

At this point there are to ways to get CubeViz. The first one (**3.1 - CubeViz via archive**) is for normal user who want to **use** CubeViz and have no intention to hack the code. The other one is for developer who are familiar with Git and want to explore the code.

### 3.1 - CubeViz via archive

Download latest CubeViz package from [Downloads section](https://github.com/AKSW/cubeviz.ontowiki/downloads). For instance **cubeviz-0.5-Beta.tar.gz**. 

Copy the package to your OntoWiki extension folder (_you are already there_):

```
cp PATH_TO_OW_PACKAGE .
```

Unzip it

```
tar -zxvf PACKAGENAME
```

Switch to cubeviz folder:

```
cd cubeviz
```

Now you have to set write permissions (0777) for folder **data/links**. You can do that by your own or with 

```
make install
```

Thats it. Reload your OntoWiki page and you should see the CubeViz sidebar on the left! Now you can go further to section **4. Loading sample data to the Virtuoso** or **5. Test it**

### 3.2 - CubeViz via Git

Clone repository into extensions folder:

```
git clone https://github.com/AKSW/cubeviz.ontowiki cubeviz
cd cubeviz
git checkout master
```

Check that the CubeViz is enabled, in **doap.n3** file search the line:
```
owconfig:enabled "true"^^xsd:boolean ;
```

If owconfig:enabled is **not** true, you have to set it to true.

Now, you **have to** use the install routine for CubeViz to set it up:

```
make install
```

## 4. Loading sample data to the Virtuoso

You can use an existing knowledge base or use our sample dataset. To load data set in the virtuoso triple store we will use virtload.sh script. Please download:

* [virtload.sh @ aksw-commons] (http://code.google.com/p/aksw-commons/source/browse/scripts/virtuoso/virtload.sh?r=6e797f18f2487a3f9d95a1d1d02d4b060a1d0de1)
* [Sample dataset] (http://dl.dropbox.com/u/4882345/Projects/CubeViz/scoreboard.tar.gz) (**unzip** it after download!)

To load dataset into your virtuoso triple store use previously loaded **virtuload.sh** and (unzipped) **scoreboard.tar.gz**. (adapt the last 2 parameters **dba** and **dba**, if your login data for Virtuoso differs):

`sh virtload.sh scoreboard1DSD.nt http://data.lod2.eu/scoreboard/ 1111 dba dba`

## 5. Test it
Open your OntoWiki via http://localhost/ontowiki/ in the browser and choose the http://data.lod2.eu/scoreboard/ dataset in the left menu. A "Data Selection" module should appear on the left side. Select data and click on the button. You should see some charts on your screen. 

# Enjoy! :)