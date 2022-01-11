two local folders are relevant for changes to the general setup of idai.field

***

* ### C:\Users\FW\AppData\Local\Programs\idai-field-client\
Seems to contain most of the general resource files e.g. lists and forms?
Here the main .exe install is located.

* C:\Users\FW\AppData\Local\Programs\idai-field-client\resources\config\
General configurations of the software. The for each project a "Config" and a "Language" file seem to be defined.\
For both types a "Default.json" file exists, which appearently contains the basic setup information.  The other Config and Language files contain project-specific definitions.\

* The File C:\Users\FW\AppData\Local\Programs\idai-field-client\resources\config\Config-Default.json is one of the critical file and will be replaced by the customized file, when established. New entries and changes to the basic set of forms are marked by a '*' in the form view in the client.

* C:\Users\FW\AppData\Local\Programs\idai-field-client\resources\config\Core\
Contains the translations of labels and other software features in different languages.

* C:\Users\FW\AppData\Local\Programs\idai-field-client\resources\config\Order.json\



***

* ### C:\Users\FW\AppData\Roaming\idai-field-client\
This folder seems to contain the more general setup of the client (user etc?)

***

The two local folders were shared as gits on felixwolter github account