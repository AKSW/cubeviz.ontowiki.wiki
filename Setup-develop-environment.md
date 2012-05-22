## Setup Test environment

To set it up, open your terminal, go to extensions/cubeviz folder and execute:

`make install-phpunit && make setup-testenvironment`

This will install PHPUnit on your System (only Unix!) and will copy your config.ini from OntoWiki Root to libraries/Erfurt/Erfurt/config.ini. Because of that its neccessary that you have a running and fully configured OntoWiki instance!

After that you are able to run the test suite by execute in extensions/cubeviz folder:

`make test`