Welcome to the T-Call_Gateway wiki!

Kurzdokumentation zum Programm:

#define TINY_GSM_MODEM_SIM800                     <- diese Zeile muss vor dem Include für TinyGsmClient stehen
ansonsten folgen die Bibliotheken (bitte vorher runterladen)
Folgende Versionen wurden verwendet:
Wire.h           -> Wiredata (1.0.0)
TinyGsmClient.h  -> TinyGSM  (0.7.9)
WiFiClient.h     -> ??
WiFi.h           -> WiFi Built-In (1.2.7)
WiFiServer.h     -> ??

Variablen und Konstanten

Setup mit Aufbau des AccessPoints und Modeminitialisierung
Loop für jeden Request
     Http-Request vom Endgerät empfangen (Achtung 192.168.4.1:8083 voranstellen!)
     Request in Server und Page parsen
     Request an Moden senden 
     Antwort gleich an das Endgerät zurücksenden 
