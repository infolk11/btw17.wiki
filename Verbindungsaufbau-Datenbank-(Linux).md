Normalerweise wird eine Verbindung zur (MySQL) Datenbank über den dafür Vorgesehenen Port 3306 abgewickelt. Da Datenbanken allerdings beliebte Ziele für Hacker und deren Bots sind, haben wir uns entschieden diesen Port nicht freizugeben (d.h. er ist nicht von Außen erreichbar). Um trotzdem eine Verbindung herzustellen wird die Verbindung per SSH getunnelt. Der SSH-Tunnel wird mit folgendem Kommando aufgebaut:

`ssh -l application -L <local-port>:127.0.0.1:3306 88.198.161.195 -f -N`

Dann kann mit dem Befehl

`mysql -h 127.0.0.1 -P <local-port> -u <benutzer> -p`

die MySQL Konsole aufgerufen werden.

Bei Fragen diesbezüglich bitte an mich wenden.