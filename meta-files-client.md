two local folders are relevant for changes to the general setup of idai.field

***

* ### C:\Users\FW\AppData\Local\Programs\idai-field-client\
Seems to contain most of the general resource files e.g. lists and forms?
Here the main .exe install is located.

* C:\Users\FW\AppData\Local\Programs\idai-field-client\resources\config\
General configurations of the software. The for each project a "Config" and a "Language" file seem to be defined.\
For both types a "Default.json" file exists, which appearently contains the basic setup information.  The other Config and Language files contain project-specific definitions.\
 Eventually, the "resources\config\Library\Categories.json" and "resources\config\Library\Language.en.json" files need to be replaced by the project specific definitions?

* C:\Users\FW\AppData\Local\Programs\idai-field-client\resources\config\Core\
Contains the translations of labels and other software features in different languages.

* C:\Users\FW\AppData\Local\Programs\idai-field-client\resources\config\Order.json\



***

* ### C:\Users\FW\AppData\Roaming\idai-field-client\
This folder seems to contain the more general setup of the client (user etc?)

***

The two local folders were shared as gits on felixwolter github account