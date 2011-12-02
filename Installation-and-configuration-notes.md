**Installation process**

First of all you need to install an OntoWiki v0.9.5 or later with a Virtuoso triple store. Due to the needed aggregation methods for the data it is important to use Virtuoso as the backend. Configure the OntoWiki as usual and setup the system as you prefer it to be.

After you have prepared a running OntoWiki instance, download the "cubeviz" directory from git. It contains all needed files for getting the CubeViz component started, including a default configuration file. Just copy the folder to your local "OntoWiki/extensions/" directory. Once it is moved there, it will be started automatically by OntoWiki shown as a tab in the navigation bar.

Important: Ensure that you are the owner of the "cubeviz" folder in the extensions directory and have granted read and write rights for this location. Then the component will be correctly processed by the OntoWiki. 


**Configuration: options and element uris**

In the default.ini all configurable options of the component can be accessed and adapted. Just search for the option key you are interested in and change the corresponding value. After saving the file the changes will be applied for any action call to CubeViz.



