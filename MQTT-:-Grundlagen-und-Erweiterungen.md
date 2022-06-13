### MQTT Einstellungen

<img src="https://github.com/Sefina-DS/Gira-OTM-Adapter/blob/main/Bilder/04-Einstellungen-MQTT-01.JPG" width="800px">

* Unter "IP Broker" tragen wir die IP des MQTT-Brokers ein
* Unter "Port Broker" tragen wir den Port des Brokers ein mit dem wir uns connecten
* Unter "Grund- Topic" (Standard ist Rauchmelder) benötigen wir ein Übergeordnetes Topic unter dem wir alle Melder und -WICHTIG- alle Melder Gruppen und Alarmierungsgruppen finden (Das Topic muss bei allen Meldern gleich sein!)
* Unter "Melder- Topic" können wir das Topic für diesen Melder eintragen, dass kann frei gewählt werden und ist zur Einteilung der Melder nutzbar

### MQTT Topics und Funktionen Beispiel : Rauchmelder/ESP-12586868/

> Rauchmelder/ESP-12586868/Melder-Diagnose/ (werden direkt aus dem Melder ausgelesen)
>
>> Spannungsversorgung Ext. | true / false (Spannungversorgung über Stützklemme)
