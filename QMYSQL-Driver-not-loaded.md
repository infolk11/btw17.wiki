Dieses Problem kann unter Ubuntu mit folgendem Befehl behoben werden:

`sudo apt install libqt5sql5 libqt5sql5-mysql`
## 5.9
Für Qt5.9 ist unter Ubuntu etwas mehr Handarbeit notwendig. Zunächst installiert man MySQL
`sudo apt install libmysqlclient-dev`
anschließend navigiert man nach 
`/path/to/Qt/5.9/Src/qtbase/src/plugins/sqldrivers/mysql`
und führt dort nacheinander
`qmake mysql.pro make make install` aus.