Alle großen Maschinen im Makerspace weisen eine individuelle Zugangselektronik auf. Damit soll sicher gestellt werden, dass eine Nutzung nur nach Einweisung und Freigabe durch die Werkstattleitung möglich ist.

Allerdings besitzen wir auch einige höherwertige Werkzeuge und Handmaschinen mit Zubehör, die durch unsachgemäße Nutzung beschädigt und damit unbrauchbar werden können. Diese Geräte sollen in Zukunft besser geschützt und die Nutzung aufgezeichnet werden. D.h. es werden bestimmte Handmaschinen/Werkzeuge nur noch durch erfahrene/eingewiesene Mitglieder nutzbar sein.    

Dies war die Geburtsstunde des ToolsLockers (oder auch 'TOLO'), einem Schrank mit insgesamt 10 Fächern - 2 davon mit doppelter Höhe. Die Türen der Fächer können nach Freigabe durch einen Administrator mittels des RFID-Chips geöffnet werden.

Zum Einsatz kam ein alter Metallspind mit 12 Fächern, der gereinigt, grundiert und lackiert wurde. 4 Einzelfächer wurden zu 2 Fächern mit doppelter Höhe umgebaut. 
Das Elektronikteam hat die letzten Wochen die Schaltung dazu entwickelt. Über I2C-Port Erweiterungsplatinen werden jetzt 

* 10 LED-Taster abgefragt 
* 10 LEDs in den Tastern gesteuert (an, aus & blinken) 
* 10 Türzustandsschalter abgefragt (geschlossen/offen), sowie
* 10 elektromagnetische Schlösser 

angesteuert. Alle Signale sind dabei mittels Optokopplern galvanisch zum/vom Prozessor getrennt.

Geloggt werden die UID2, Datum/Zeit Entnahme, Datum/Zeit Rückgabe, Fachnummer(1 - 10) und Werkzeugbeschreibung


