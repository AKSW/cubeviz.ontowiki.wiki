## Installation for Linux user
+ Ontowiki (0.9.6-21+)  
You need to install and configure OntoWiki. For howto, please, read the OntoWiki project Wiki: https://github.com/AKSW/OntoWiki/wiki        
CubeViz is tested with the last tagged version of OW (i.e. master branch).       
**Important: disable caching of the OW in config.ini file.**    
`cache.enable       = false`    
`cache.query.enable = false`
+ Switch to extensions folder  
`cd your_ontowiki_installation/extensions`     
+ Load and install CubeViz component   
`git clone https://github.com/AKSW/cubeviz.ontowiki.git cubeviz && cd cubeviz && git checkout version2`