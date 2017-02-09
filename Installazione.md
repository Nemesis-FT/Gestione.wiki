# Installazione di Gestione
## Procedure preliminari
Per il corretto funzionamento del Software, è necessario avere la versione di python più recente (3.7 consigliata), una macchina Linux ed i moduli flask e flask_mysqlalchemy.
## Predisposizione dell'ambiente
Spostare il contenuto della cartella nel percorso /home/server e creare la cartella files.
Procedere ad avviare lo script in python dbgen.py, che inizializzerà un nuovo DB.
**ATTENZIONE: ESEGUIRE QUESTA OPERAZIONE ELIMINERA' IL DB.**
## Avvio del server
Una volta che si è predisposto l'ambiente, è necessario modificare la configurazione di apache, aggiungendo un nuovo server virtuale.
Per fare ciò, installiamo wsgi:
`apt-get install libapache2-mod-wsgi`


