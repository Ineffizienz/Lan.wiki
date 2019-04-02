# includes

Die includes werden in den separaten Seiten dafür erklärt. Der Vollständigkeit halber seien sie aber hier aufgelistet.

* constant.php (_IP_)
* template_class.php
* message_class.php
* achievement_class.php
* connect.php (_con_)
* function.php
* controller.php


# Funktionen

`$fl = getFirstLoginByIp($con,IP);`
  
Die Funktion _getFirstLoginByIp_ führt im Grunde nur den MySQL-Query aus der get_parameters.php aus. Sie bekommt die Variable _con_ und die Konstante _IP_ übergeben. Die Funktion wird dort näher erläuert.  

`$ticket_status = getTicketStatus($con,IP)`  

Die Funktion _getTicketStatus_ bezieht den Status des Tickets aus der Datenbank. Dabei bekommt sie _con_ und _IP_ übergeben.  

`$message = new message();`  

Erzeugt ein Objekt von der Klasse `message`. Sie dient in erster Linie der Ausgabe von Fehlermeldungen für die Nutzer.  


# Funktionalitäten

Die nachfolgende if-else Anweisung wird nur in ihren Grundzügen erklärt, da sie in erster Linie auf andere Dateien zurückgreift und wenig eigene Funktionialität erzeugt.  

Entscheidend sind dennoch folgende Abschnitte:  

`if($fl == "1")`  

prüft, ob der Nutzer sich das erste Mal einloggt. Ist das der Fall, wird er auf die _reg_name.html_ verwiesen, um den seinen Dummy-Namen durch einen selbstgewählten zu ersetzen. Der Wert 1 gibt dabei an, dass es sich um den ersten Login handelt, während der Wert 0 aussagt, dass der Nutzer sich bereits einmal eingeloggt hat.

Ist das nicht der Fall wird die elseif-Bedingung  

`elseif (empty($ticket_status) && ((IP !== "xxx") && (IP !== "xxx") && (IP !== "xxx")))`  

aufgerufen. Hier wird überprüft, ob der Nutzer bereits seine Ticket-ID eingegeben hat oder nicht. Falls nicht, wird er an die _validate_ticket.html_ verwiesen. Die ausgenommenen IP-Adresse sind in erster Linie für mich, um zu verhindern, dass ich ebenfalls laufend Ticket-IDs eingeben muss.  
Sollten beide Bedingungen negativ ausfallen, wird die normale index.html aufgerufen und alle notwendigen Funktionen ausgeführt.