# Rechen-Rallye

3D-Rennspiel zum Kopfrechnen. Man lenkt das Auto durch das Tor mit dem richtigen Ergebnis.

Spielen: https://sandwehen.github.io/Rechen_Rallye/

- **Mitfahren:** PIN von der Tafel eingeben oder QR-Code scannen, ohne Konto
- **Rennen für die Klasse starten:** Aufgaben und Strecke wählen, PIN zeigen, Rangliste an der Tafel
- **Allein oder reihum:** an einem Gerät spielen

Das Live-Rennen läuft über öffentliche MQTT-Server. Übertragen werden Spitznamen, Punkte und Aufgaben, keine echten Namen. Eigene Aufgaben sollten deshalb keine persönlichen Daten enthalten.

Das ganze Spiel steckt in `index.html`. Verwendete Bibliotheken: three.js, MQTT.js, qrcode-generator (MIT-Lizenz), Schriften Paytone One und Nunito Sans (SIL Open Font License).
