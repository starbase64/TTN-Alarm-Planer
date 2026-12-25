# TTN Alarm Planer · Änderungsprotokoll

Die dokumentierten Bluetooth-Tests sind experimentell. Ein erfolgreich abgeschlossener Test bestätigt noch keine dauerhafte Änderung auf der Uhr.

## 0.6.64 · Build 116

- DL · Funktionsscanner unter Garmin. Der Scanner fragt Startdaten, Menüstruktur und Werte ab. Er folgt internen Menüverweisen ab dem Hauptmenü. Schreibbefehle und Aktionen sind für DL gesperrt.
- USB trennen, Garmin Connect schließen, Uhr am Zifferblatt lassen. TTN sichtbar lassen und die Uhr in Reichweite halten. Der voreingestellte Abstand beträgt 700 ms. Die Gesamtzahl wächst beim Entdecken neuer Menüs.
- Pausieren und mit derselben Uhr fortsetzen. Nach einem Verbindungsabbruch erneut „DL · Fortsetzen“ wählen. Abgeschlossene Seiten bleiben lokal gespeichert. Grenze pro Durchlauf 2 Stunden und maximal 4.096 verschiedene Menükennungen. Ein neuer Scan beginnt nach dem Zurücksetzen.
- Mit „DL · ZIP exportieren“ einen vollständigen oder bisherigen Stand in TTN_Apps speichern. Die ZIP enthält Funktionen.csv, Katalog.json und Hinweise.txt. Persönliche Informationen können enthalten sein. Nur vertraulich weitergeben.
- Bedienelemente sind Hinweise auf mögliche Änderungen. DL prüft keine Schreibbarkeit. Versteckte, externe, kontextabhängige oder nur direkt an der Uhr erreichbare Menüs können fehlen. Die vorherigen Tests bleiben separat verfügbar.

## 0.6.63 · Build 115

- DK vergleicht Schlafzeiten aus FIT 2 mit ausgehenden FIT-41-Übertragungen. DK ändert selbst keine Uhrzeiten. Die bisherigen Versuche einschließlich der Schreibtests bleiben getrennt verfügbar.
- Unter Garmin den Test „DK · Wochentage untersuchen“ öffnen. USB trennen, Originalzeiten für alle Aufstehtage sichern. Für die Beobachtung von Index 7 Bluetooth-HCI-Snoop vorab aktivieren, Bluetooth neu starten und Wiederverbindung abwarten. Nur die eigene Uhr verwenden.
- A unverändert synchronisieren. B nur die Aufstehzeit am Montag um 5 Minuten nach hinten verschieben. C Montag wiederherstellen. D nur die Aufstehzeit am Sonntag um 10 Minuten nach hinten verschieben. E Sonntag wiederherstellen. Keine anderen Tage, Schlafstarts oder Alarme ändern. Bei gruppierten Tagen sicherstellen, dass nur der gewünschte Tag geändert wird. Keinen Tageswechsel durch die Verschiebung zulassen.
- Nach jedem Schritt in Connect die Synchronisierung abschließen, dann in TTN FIT 2 lesen und dieselbe Uhr auswählen. Bei unerwartetem Ergebnis nach 60 Sekunden erneut lesen. Kontrollieren, dass die ursprünglichen Einstellungen wiederhergestellt sind, auch bei Abbruch.
- Nach E einen vollständigen Android-Fehlerbericht erstellen, HCI-Snoop deaktivieren und die ZIP unter „HCI · Fehlerbericht öffnen“ lokal auswerten. Nur die DK-CSV exportieren. Sie enthält Schlafzeiten und Zeitstempel, eventuell auch aus älteren Transfers. Den vollständigen Fehlerbericht privat halten.
- Die CSV enthält lokale Sekunden seit Mitternacht. −1 bedeutet fehlend, −2 widersprüchlich. TX markiert ausgehende Übertragungen in der Reihenfolge des HCI-Protokolls. Dessen Uhrzeit kann versetzt sein. Der Decoder erkennt das beobachtete komprimierte Format. Fehlende Treffer beweisen keine fehlende Übertragung. Die Rolle von Index 7 bleibt experimentell.

## 0.6.60

- DG steht im Garmin-Reiter ganz oben. Die bisherigen Tests lassen sich ausklappen.
- DG versucht nach Bestätigung, den 18-Uhr-Wecker auszuschalten. Nur mit einem entbehrlichen Testwecker verwenden und den Zustand anschließend direkt auf der Uhr prüfen.
- Der FIT-41-Transfer nutzt das von der Uhr gemeldete zlib-Fenster. Vor dem Senden prüft die App den komprimierten Inhalt durch erneutes Entpacken.
- Die Diagnose unterscheidet bei 43.5 zwischen einem fehlenden Fehlergrund und dem ausdrücklich gemeldeten Fehlerwert 0. Das Verhalten auf der Uhr ist noch experimentell.

## 0.6.59

- Neuer Test DF für den 18-Uhr-Wecker. Er sendet nach Bestätigung einmal AUS über FIT 41 und beantwortet die zugehörige Transfermeldung 43.5 mit 43.21.
- Der Bericht unterscheidet fehlende Statusfelder von expliziten Nullwerten und protokolliert die Bestätigung der Antwort separat.
- Auch bei unklarer Statusmeldung folgen 90 Sekunden Beobachtung, Rücklesen und manuelle Kontrolle. Erst am Wecker prüfen, ob er tatsächlich ausgeschaltet wurde und intelligentes Wecken erhalten blieb.
- Nur einen entbehrlichen Testwecker verwenden. Die App wiederholt den Versand nicht automatisch. DD bleibt zum Vergleich verfügbar, DE liest ausschließlich.

## 0.6.58

- DE liest die Menüstruktur und die Werte der Seiten 2214, 68 und 36357. Der Test ändert keine Wecker und wartet pro Antwort bis zu 30 Sekunden.
- Der Diagnosebericht erfasst Antwortzeiten, Feldnummern und Hinweise auf 18 Uhr. Ein Fragezeichen kennzeichnet eine unsichere Zuordnung.
- Enthält den experimentellen Test DD aus der privaten Zwischenversion 0.6.57. DD sendet nach Bestätigung einmal AUS für den 18-Uhr-Wecker über FIT 41. Nur mit einem entbehrlichen Testwecker verwenden und danach alle Wecker prüfen.
- Der GitHub-Updatekanal bietet Build 110 für Build 108 und 109 an.

## 0.6.56

- CY bis DC vergleichen die gespeicherten Weckereinstellungen mit der Anzeige auf der Uhr. CY lässt die Uhr fünf Minuten ruhen. CZ und DA lesen das Zeitmenü oder dessen Werte. DB und DC prüfen den Einfluss des Steuerungsmenüs und einer manuellen Synchronisierung.
- Nur mit einem entbehrlichen 18-Uhr-Wecker testen. Nach Bestätigung am Telefon sendet die App einmal AUS, auch wenn die Datei bereits AUS meldet. Anschließend alle Wecker prüfen und bei Bedarf selbst zurückstellen.
- Die App sichert die Ausgangsdatei lokal und speichert den Diagnosebericht in TTN_Apps.
- Über ADB lassen sich die Testauswahl öffnen und der Fortschritt abfragen. Die Bestätigung zum Ausschalten bleibt am Telefon.

## 0.6.55

- CV prüft den neuen Menüpfad Schritt für Schritt und fragt am Ziel die Werte ab.
- CW durchsucht interne Menüs mit bis zu 160 Abfragen und listet offene Ziele in der Diagnose-ZIP auf.
- CX vergleicht den Abruf von Menü und Werten für Zeit und Wecker. Ein Fragezeichen kennzeichnet eine unsichere Zuordnung.
- Alle drei Versuche lesen ausschließlich Daten und ändern keine Weckereinstellungen.

## 0.6.54

- CT fragt die Weckerwerte auch dann ab, wenn die Uhr keine eindeutige Menüstruktur liefert. Die App kennzeichnet unbestätigte Statusmeldungen mit einem Fragezeichen.
- CT liest zum Vergleich das Hauptmenü und prüft bis zu acht Menüseiten auf interne Verweise zum Weckermenü. Die Diagnose enthält jetzt responses.csv und links.csv.
- CT ändert keine Wecker. Eine Statusmeldung allein schaltet CU nicht frei.

## 0.6.53

- CS prüft die Verbindung und liest Startdaten. CT liest das Weckermenü und die verfügbaren Schalter. Beide Tests lassen die Weckereinstellungen unverändert.
- CU bietet eine einmalige Änderung des 18-Uhr-Weckers an, wenn CT einen eindeutigen Schalter erkannt hat. Vor der Änderung werden Uhr, Schalter und Ausgangszustand erneut geprüft.
- Nach erfolgreicher Antwort wartet CU 90 Sekunden und versucht, den Zustand erneut zu lesen. Nur mit einem entbehrlichen Wecker testen und anschließend auf der Uhr prüfen. Keine automatische Rückstellung.
- Die neuen Tests speichern eigene Diagnose-ZIPs in TTN_Apps.

## 0.6.52

- CP prüft die Änderung der Akkuwarnung von zwei Tagen auf einen Tag. CQ trennt DND ein und aus. CR prüft die Uhrzeitsynchronisierung über das Smartphone.
- 90 Sekunden Ruhe vor der ersten Aktion und fünf Minuten nach jeder Rückkehr zum Zifferblatt. Die Auswertung trennt Aktionen, Ruhephasen und zusätzliche Wartezeit.
- Verschachtelte Dateimeldungen wie FIT_TYPE_35 werden erkannt und über die Dateikennung innerhalb derselben Sitzung zugeordnet.
- Beim erneuten Speichern einer unveränderten Diagnose verwendet die App die letzte noch vorhandene ZIP in TTN_Apps.

## 0.6.51

- CL beobachtet die Uhr in Ruhe. CM prüft das Steuerungsmenü, CN den Status des 18-Uhr-Weckers ohne Umschalten. Die fünf Minuten beginnen bei CL sofort, bei CM und CN bei der bestätigten Rückkehr zum Zifferblatt.
- Die Auswertung trennt Menüzeit, fünf Minuten Ruhe und spätere Ereignisse. Sie zählt 11.18, 11.19, zugehörige Antwortpaare und 42.7.
- CO ermöglicht einen freien Versuch mit manuellem Start und Ende sowie optionalen nummerierten Zeitmarken. Die Bluetooth-Auswertung benötigt den Android-Fehlerbericht. Bei langen Versuchen kann der Anfang des HCI-Protokolls fehlen.
- Leerzeichen und Leerzeilen in gespeicherten Zeitmarken blockieren den Abschluss und die Update-Prüfung nicht mehr.

## 0.6.50

- Bei blockiertem CK-Versuch lassen sich die vorhandenen Zeitmarken und Telefonereignisse direkt aus der Fehlermeldung in TTN_Apps sichern. Die Sicherung ist als ungeprüft gekennzeichnet.
- Getrennte Hinweise für fehlerhafte Markierungen und Abweichungen zwischen Uhrzeit und Laufzeit. Versuch und Zeitmarken werden zusammen gespeichert.
- Falls die laufende Messung den Download in der alten Version blockiert, die APK direkt als Update installieren. Die App vorher nicht deinstallieren.

## 0.6.49

- Die Diagnose-ZIP wird nach der Auswertung direkt in TTN_Apps gespeichert. Bei Bedarf den Ordner einmal freigeben. Bereits erfasste Zeitmarken lassen sich erneut exportieren.
- Die Dateinamen beginnen mit TTN-Diagnose-649. Beim CK-Export werden fremde HCI-Protokolle früherer Versuche ausgeschlossen.
- Ab dem nächsten Update erscheinen Angebot und Fortschritt im gewählten Pearl- oder Obsidian-Design. Nach dem Herunterladen prüft die App die APK, startet die Installation und versucht, die App wieder zu öffnen. Android kann eine Bestätigung verlangen.

## 0.6.48

CK führt ohne Umschalten durch Steuerungsmenü, Alarmübersicht und den Status des 18-Uhr-Weckers. Nach jeder bestätigten Rückkehr zum Zifferblatt folgen mindestens 90 Sekunden Ruhe. Die HCI-Auswertung zählt 42.7 für Menüwege und Ruhephasen getrennt und exportiert ck.csv. Die Meldung allein belegt keine Alarmänderung.

Enthält auch die Diagnosefunktionen der privaten Testversion 0.6.47 für FIT 2 und 41, den Import des TTN-Uhrenprotokolls und die gemeinsame Zeitleiste.

## 0.6.46

CD und CE setzen den 18-Uhr-Wecker auf AUS und EIN. CF setzt ihn auf AUS und sendet nach bestätigter Übertragung einmal 47.3. Das kann Wellness-Dateien abschließen. Nur einen entbehrlichen Wecker verwenden. Alle vier Schalter und Smart Wake prüfen.

- Nach Abschluss der Übertragung die Uhr fünf Minuten ruhen lassen. Danach läuft die Stoppuhr weiter. Für die Beobachtungen gibt es keine Eingabefrist.
- Sichtbaren Zustand vor dem Öffnen erfassen. Bei fehlender Anzeige „Nicht sichtbar“ wählen. Unmittelbar vor dem Öffnen des Alarmmenüs am Telefon die Zeit markieren und danach den Zustand im Menü eintragen.
- Korrekturen lösen keinen Versand aus. Nach einer Korrektur des abgeschlossenen Versuchs denselben Bericht erneut auswerten.
- Die Diagnose enthält die Beobachtungen und die Bluetooth-Meldungen 15 Sekunden vor und nach der Markierung. Eine Bildschirmänderung selbst ist im Bluetooth-Mitschnitt nicht direkt sichtbar.
- Bei belegter Anmeldung vor dem Upload kann TTN nach 15 Sekunden eine neue Lesesitzung starten. Für den Schreibvorgang muss erneut bestätigt werden. Keine automatische Wiederholung eines Uploads.

## 0.6.45

Die Versuche CA, CB und CC setzen den 18-Uhr-Wecker ausdrücklich auf AUS, EIN und wieder AUS. Vor dem Senden alle vier Schalter an der Uhr ablesen, in TTN eintragen und die Zielübersicht prüfen. Die gespeicherten Schalterstände dürfen davon abweichen. Andere Änderungen an der Einstellungsdatei führen beim erneuten Lesen zum Abbruch.

Nach bestätigtem Upload 90 Sekunden lang die Uhr nicht bedienen. TTN sichtbar und Garmin Connect geschlossen lassen. Zeigt die Uhr bei der ersten Kontrolle noch den gegenteiligen Zustand, sendet TTN nach der entsprechenden Eingabe einmal 47.3. Bei erreichtem Ziel, unklarer oder versäumter Eingabe entfällt der Befehl. Weitere Kontrollen nach 120 und 180 Sekunden ab Upload-Bestätigung.

Nur einen entbehrlichen Wecker testen. Die App überträgt vier Weckerdatensätze. 47.3 kann Wellness-Dateien abschließen. Alle Wecker und Smart Wake anschließend direkt an der Uhr prüfen und bei Bedarf selbst wiederherstellen.

## 0.6.44

Drei Vergleichsversuche für den 18-Uhr-Wecker bei geschlossener Garmin-Connect-App.

- BX schaltet von EIN auf AUS und fordert danach 47.3 mit Parameter 01 an.
- BY schaltet von AUS auf EIN und fordert danach 47.3 mit Parameter 01 an.
- BZ verwendet dieselbe Schaltrichtung wie BX und lässt den zusätzlichen Befehl weg.

Die App fragt den tatsächlichen Schalterstand nach 30, 60, 90, 120 und 180 Sekunden ab. Bitte dafür direkt an der Uhr nachsehen. Die Zeiten laufen ab der Upload-Bestätigung. Verpasste Messungen lassen sich markieren.

Bei belegter Bluetooth-Anmeldung kann die App vor dem Upload nach acht Sekunden noch einmal die Kanäle prüfen. Kein automatischer Neuversand. Nur einen entbehrlichen Wecker testen, alle vier Wecker und Smart Wake vergleichen und anschließend selbst wiederherstellen. Die Wirkung von 47.3 auf die Übernahme der Einstellungen wird noch untersucht.

## 0.6.43

Drei experimentelle Versuche für den 18-Uhr-Wecker bei geschlossener Garmin-Connect-App. Jeder Versuch liest den Ausgangszustand erneut und überträgt nach Bestätigung einmal vier Weckerdatensätze. Nur der Schalter für 18 Uhr soll auf AUS wechseln.

- BU sendet nach bestätigter Übertragung 47.3 mit Parameter 01.
- BV sendet nur 47.6 als zusätzlichen Befehl.
- BW sendet 47.3, fragt bei Erfolg zwei begrenzte Dateilisten ab und sendet anschließend 47.6.

47.3 kann Wellness-Dateien abschließen. Die Wirkung von 47.6 ist unbekannt. Eine Empfangsbestätigung belegt keine Änderung des Weckers. Direkt an der Uhr und nach 30 Sekunden kontrollieren. Alle Wecker und Smart Wake selbst prüfen und wiederherstellen. Kein automatischer Neuversand. Nur die kleine Diagnose-ZIP weitergeben.

## 0.6.42

Der Import von BR, BS und BT akzeptiert die in 0.6.41 gespeicherten Zeilenenden. Dadurch entfällt die fehlerhafte Meldung über ungültige Zeitmarken bei einer vollständig abgeschlossenen Messung.

Über die bestehende Installation aktualisieren. Vor dem Zurücksetzen unter Garmin denselben bereits gespeicherten Android-Fehlerbericht erneut auswerten. Dafür ist kein neuer Versuch erforderlich. Neue Diagnose-ZIPs tragen die Kennung 642.

## 0.6.41

Unter Garmin trennen drei Versuche das Öffnen von Connect, die manuelle Synchronisierung und die Beobachtungen an der Uhr.

- BR markiert das Öffnen der App und die anschließende manuelle Synchronisierung getrennt.
- BS beginnt bei bereits geöffnetem Connect nach Ende der automatischen Synchronisierung. Die Auswertung erfasst Befehle und ordnet Dateianfragen den erkennbaren FIT-Typen zu.
- BT ist ein optionaler echter Schreibversuch. Nur bei entbehrlichem, eingeschaltetem 18-Uhr-Wecker und vollständiger Übereinstimmung aller vier Wecker einschließlich Smart Wake bestätigen. TTN überträgt nach Bestätigung einmal vier Weckerdatensätze mit dem Ziel, ausschließlich 18:00 auszuschalten. Kein automatischer Neuversand und keine automatische Rückstellung. Alle Wecker am Ende oder bei Abbruch selbst kontrollieren und wiederherstellen.

BR und BS beobachten nur. Android-HCI-Protokoll aktivieren, Bluetooth neu starten und Wiederverbindung abwarten. Je Versuch unmittelbar nach Abschluss einen eigenen Android-Fehlerbericht erstellen und lokal auswerten. Nur die kleine TTN-Diagnose-ZIP teilen. Nach der letzten Messung HCI-Protokoll ausschalten und Bluetooth neu starten.

## 0.6.40

BP und BQ speichern Beginn und Bestätigung jeder Aktion getrennt. TTN analysiert den lokalen Android-Fehlerbericht und stellt keine eigene Bluetooth-Verbindung zur Uhr her. Vorher das HCI-Protokoll aktivieren, Bluetooth neu starten und auf die Wiederverbindung warten. Nur einen entbehrlichen 18-Uhr-Wecker verwenden. Ausgangswerte merken und nach jedem Paar wiederherstellen. Smart Wake und Schlafplan unverändert lassen.

- BP vergleicht je vier Änderungen am Schalter, am Weckton bei bleibender Vibration, an der Uhrzeit zwischen 18:00 und 18:01 und an der Displayhelligkeit. 18:01 muss frei sein. Nachlauf je 12 Sekunden.
- BQ vergleicht zwei Schalterwechsel bei geschlossenem Connect und zwei mit Connect sichtbar im geteilten Bildschirm. Keine manuelle Synchronisierung starten. Nachlauf je 25 Sekunden. Empfangsbestätigungen und mögliche Datenabrufe werden getrennt ausgewertet. Das Protokoll belegt keine App-Zuordnung.
- Je Versuch direkt nach Abschluss einen eigenen Android-Fehlerbericht erstellen und lokal auswerten. Vor dem Zurücksetzen die kleine Diagnose-ZIP sichern. Nach dem letzten Versuch die HCI-Aufzeichnung deaktivieren und Bluetooth neu starten.

## 0.6.39

BN übernimmt die Zeitmarken aus 0.6.38 und korrigiert die fälschlich als weiterer Wechsel gespeicherte Abschlussmarke beim Einlesen. Den vorhandenen Fehlerbericht vor dem Zurücksetzen erneut auswerten. Bei Problemen unterscheidet die App unter anderem ungültige Zeitmarken, fehlende HCI-Logs, Zugriffsfehler und unpassende Zeiträume.

BO vergleicht den 18-Uhr-Wecker, den 19-Uhr-Wecker, die Tastentöne und zwei Kontrollzeitpunkte ohne Bedienung der Uhr. Nur mit zwei entbehrlichen Weckern und einem separaten Tastentonschalter testen. Bei jedem zweiten Signal des jeweiligen Paars die Änderung manuell zurücknehmen. Auch nach Abbruch alle Einstellungen prüfen.

Die lokale Auswertung trennt exakte Treffer von Varianten des Felds 42.7. Die Datei field42-7.csv enthält Zeitabstände und mögliche Empfangsbestätigungen. Die Bedeutung des Signals ist noch offen. Der vollständige Android-Bericht bleibt auf dem Telefon.

## 0.6.38

BN vergleicht acht manuell bestätigte Weckerwechsel mit dem Bluetooth-Protokoll eines lokal ausgewählten Android-Fehlerberichts. TTN baut während BN keine eigene Verbindung zur Uhr auf.

Vorher das Bluetooth-HCI-Protokoll in den Entwickleroptionen aktivieren, Bluetooth neu starten und auf die Wiederverbindung warten. Nur einen entbehrlichen 18-Uhr-Wecker verwenden. Bei JETZT an der Uhr umschalten und sofort auf dem Telefon bestätigen. Nach acht Wechseln den Ausgangszustand überprüfen, den Nachlauf abwarten und die Messung abschließen. Sofort einen Fehlerbericht erstellen und lokal auswerten. HCI-Protokoll anschließend ausschalten und Bluetooth neu starten.

Der Android-Bericht bleibt privat. Die BN-ZIP enthält relative Zeitmarken, Paketmetadaten und erkannte Ereignistypen. Auch andere Bluetooth-Verbindungen können sichtbar sein. Zeitkorrekturen sind Schätzungen. Ein ausbleibendes Signal beweist keine rein lokale Verarbeitung.

## 0.6.37

Die App zeigt ein gefundenes Update auch dann an, wenn das Fenster erst nach der Prüfung aktiv wird. Eine beim Start wegen einer Bluetooth-Sitzung ausgelassene Prüfung wird nachgeholt. Im Info-Bereich bleiben die Ergebnisse beider GitHub-Abrufe sichtbar.

Diese Version enthält auch die Lesediagnose BJ bis BM aus der privaten Testversion 0.6.36. Zwei Referenzmessungen, eine manuelle Schalteränderung und eine vorübergehende Zeitänderung helfen dabei, die Anzeige an der Uhr mit der gelesenen Datei zu vergleichen. Nur mit einem entbehrlichen 18:00-Wecker und freier Zeit 18:01 testen. Den Wecker zum Schluss oder bei Abbruch selbst wiederherstellen und prüfen.

## 0.6.35

BE liest den eingeschalteten 18:00-Wecker. Bei BF den Wecker direkt an der Uhr ausschalten und sofort bestätigen. BG startet die Lesevorgänge nach 30 Sekunden, 2 und 5 Minuten ab BF. TTN währenddessen im Reiter Garmin sichtbar lassen. BH vergleicht alle vier Messungen automatisch. Falls die FIT-Dateien identisch bleiben, ermöglicht BI einen weiteren Vergleich nach einem freiwilligen manuellen Neustart der Uhr. Den gewünschten Weckerzustand anschließend selbst wiederherstellen.

Die Verzeichnisabfrage erkennt wiederholte Einträge anhand der Kennungen und kann bei aktiver Sitzung auch mit gleichbleibendem Transaktionswert fortfahren. ZIP-Export nach TTN_Apps/AlarmPlaner. Die neue Messreihe liest ausschließlich, lässt die Kopplung bestehen und öffnet Garmin Connect nicht. Kein Shizuku erforderlich.

## 0.6.34

BA bis BD untersuchen den normalen 18:00-Wecker mit drei reinen Lesevorgängen. BA erfasst den eingeschalteten Zustand. Bei BB den Wecker direkt an der Uhr ausschalten und in TTN bestätigen. BC liest bei ausgeschaltetem Wecker. Vor BD den Wecker an der Uhr wieder einschalten. Auch bei Abbruch den gewünschten Zustand selbst wiederherstellen.

Die abschließende ZIP unter TTN_Apps/AlarmPlaner enthält alle drei paarweisen Vergleiche der FIT-Dateien und der verfügbaren Verzeichniseinträge. Die Bestätigungen an der Uhr und der gelesene Zustand werden separat ausgewiesen. Keine Änderung des Schlafplans, kein Aufruf von Garmin Connect, keine Entkopplung und kein Shizuku für die neue Reihe.

## 0.6.33

AW und AZ lesen die bereits eindeutig gefundene Settings.fit auch nach einem Fehlerstatus beim Weiterblättern. Bei weniger als 100 Einträgen endet die Auflistung. Meldet die Uhr noch einen positiven Folgewert, kennzeichnet TTN das Ende als unbestätigt. Ohne Treffer folgt eine gefilterte Suche. Die Verzeichnisabfrage nach AX bleibt auf derselben Verbindung.

Die Diagnose-ZIP enthält je Aufnahme pages.csv und types.csv mit Seitenparametern, Fehlerfeldern und zusätzlichen Merkmalen unbekannter Dateitypen. Das Testkürzel im Bericht wurde korrigiert. Zuerst nur AW wiederholen. Keine Änderung der Kopplung, kein Start von Garmin Connect, kein Shizuku.

## 0.6.32

AW liest das verfügbare Verzeichnis und Settings.fit. AX sendet nach Bestätigung einmalig die vier Weckerdatensätze mit 18:00 auf Aus und fragt nach Abschlussquittung sofort auf derselben Verbindung das Verzeichnis ab. Nur durchführen, wenn der Wecker entbehrlich ist. Auch verzögerte Änderungen sind möglich. Keine automatische Rückstellung.

AY vergleicht die Dateikennungen und Metadaten automatisch. AZ liest nach Neuverbindung Verzeichnis und FIT erneut. Automatischer ZIP-Export nach TTN_Apps/AlarmPlaner mit Kennzeichnung unvollständiger Listen. Schlafplan unverändert lassen. Garmin Connect bleibt gekoppelt und wird von den Tests nicht geöffnet. Ohne Shizuku.

## 0.6.31

AV prüft den normalen 18:00-Wecker. AV1 liest den Ausgangszustand. AV2 überträgt nach Bestätigung einmalig die vier Weckerdatensätze mit 18:00 auf Aus. Nur durchführen, wenn der Wecker entbehrlich ist. TTN fragt den sichtbaren Zustand ab und führt bei Bedarf durch eine manuelle Änderung des Schlafplans direkt an der Uhr. AV3 liest die Daten erneut und vergleicht sie. Schlafplan und Wecker danach selbst prüfen und ggf. zurückstellen. Kein automatischer Neuversand und keine automatische Rückstellung.

Private Diagnose-ZIPs unter TTN_Apps/AlarmPlaner nach Ordnerfreigabe. Garmin Connect bleibt gekoppelt und wird von TTN nicht geöffnet. Kein Shizuku erforderlich.

## 0.6.30

Unter Garmin fragt AR die Details für So–Mo ab. AS untersucht alle sieben Nächte und ihre erreichbaren Untermenüs. AT sucht zusätzlich nach Weckern, intelligentem Wecken und Zeitfeldern in den Tages-, Uhren- und Zeitmenüs sowie im möglichen Weckermenü. Treffer sind Hinweise. AU1 und AU2 vergleichen die Menüantworten für So–Mo und die Settings.fit derselben Uhr. Die früheren Tests AN bis AQ bleiben erreichbar.

TTN liest die Einstellungen ohne Shizuku, öffnet Garmin Connect nicht und ändert die Kopplung nicht. Für den automatischen ZIP-Export TTN_Apps freigeben. Private Diagnoseberichte unter TTN_Apps/AlarmPlaner enthalten die abgefragten Seiten, Verknüpfungen, mögliche Treffer, Rohdaten und Weckerzeiten. Bei fehlendem Ordnerzugriff die letzte ZIP manuell speichern.

## 0.6.29

Unter Garmin lesen AN die Fokusmodi, AO die Schlaf-Einstellungen und AP den Wochenplan aus, soweit die Uhr Werte liefert. AQ vergleicht zwei Messungen derselben Uhr. Zeitangaben sind Hinweise auf Einstellungen und belegen keinen Wecker. TTN ändert keine Wecker oder Fokusoptionen und öffnet Garmin Connect nicht. Kein Shizuku erforderlich.

Für den automatischen ZIP-Export einmal TTN_Apps freigeben. Die Berichte unter TTN_Apps/AlarmPlaner enthalten private Menü-Rohdaten und Weckerzeiten. Bei fehlendem Ordnerzugriff die letzte ZIP manuell speichern.

## 0.6.28

Reine Lesediagnose für Settings.fit. Unter Garmin zuerst A mit dem Displaydesign „Schlaf“ sichern. Nach bestätigter Sicherung nur das Displaydesign an der Uhr auf Normal zurückstellen und B lesen. Garmin Connect gekoppelt und geschlossen lassen. TTN während des Abrufs sichtbar lassen.

Vergleich mit der lokalen Sicherung, falls vorhanden, oder einer manuell gewählten Settings.fit. Die private ZIP enthält abweichende Bytes, FIT-Feldnummern und Weckerzeiten. Keine vollständigen FIT-Dateien in der ZIP. Die Differenzen allein belegen keine Ursache. Schreibtests und Connect-Start sind deaktiviert.

## 0.6.27

AJ bis AM testen vollständige Zeitantworten. Die Uhr kann die Handyzeit übernehmen. Nur bei korrekter automatischer Uhrzeit und mitteleuropäischer Winterzeit starten. TTN sichtbar und das Handy entsperrt lassen.

- AJ liest die Uhr und sendet zweimal FOREGROUND ohne Wecker-Upload.
- AK überträgt die Änderung für 18 Uhr und beantwortet Zeitanfragen ohne zusätzliches FOREGROUND.
- AL ergänzt zwei FOREGROUND-Meldungen. Die zweite folgt auf die erste Bestätigung.
- AM fordert nach beiden Bestätigungen und zwei Zeitantworten zusätzlich einmal CutWellnessFiles mit Wert 0 an. Dies kann eine Wellness-Datei abschließen.

Die Kopplung bleibt erhalten. TTN öffnet bei diesen Versuchen Garmin Connect nicht. Kein Shizuku erforderlich. Automatischer ZIP-Export. Alle Versuche sind experimentell. Wecker und Uhrzeit direkt an der Uhr prüfen.

## 0.6.26

AF bis AI prüfen experimentell, ob FOREGROUND-Meldungen nach dem Upload den 18-Uhr-Wecker umschalten. AF sendet einmal, AG zweimal mit 187 ms Zielabstand. AH und AI warten auf die erste Bestätigung. AI protokolliert Zeitanfragen ausführlicher. TTN öffnet bei diesen Tests Garmin Connect nicht. Die Kopplung bleibt erhalten. Automatischer ZIP-Export nach Abschluss. Kein Shizuku erforderlich.

## 0.6.25

Die Bluetooth-Diagnose wertet aktuelle und rotierte HCI-Logs gemeinsam aus. AD und AE korrigieren eindeutige Zeitversätze anhand lokaler Messdaten. AD ergänzt die gemeinsame Zeitleiste um eine Auswertung der FOREGROUND-Meldungen pro Kanal. Die ZIP-Dateien enthalten Angaben zur Zeitkorrektur und den ausgewerteten Logs. Kopplung und Weckereinstellungen bleiben beim Auswerten unverändert. Kein Shizuku erforderlich.

## 0.6.24

AE zeigt pro Bericht den erkannten HCI-Zeitraum oder den Fehlergrund an. Teilweise überlappende Mitschnitte werden als Teilvergleich ausgewertet. Auch ohne passenden Mitschnitt können die lokalen Lesedaten als ZIP gesichert werden. Die gespeicherte AE-Messung aus 0.6.23 bleibt beim Update erhalten.

## 0.6.23

AE ergänzt einen Lesetest ohne Weckeränderung. TTN vergleicht Zeiten, Richtung und Größe beobachteter BLE-Blöcke mit einem neuen Android-HCI-Bericht und exportiert das Ergebnis für vier Kanäle als ZIP. Treffer sind Kandidaten. Fehlende Treffer beweisen keine Herstellerfilterung. Kein Shizuku erforderlich.

## 0.6.22

AD ergänzt den lokalen ZIP-Export um sieben Tabellen mit Paketzeiten, Kanalstatistiken, Fehlergründen, Strukturmerkmalen von 5034/5035 und einem Zeitfenster für den Upload. Ältere Messungen ohne Zeitanker erhalten nach Möglichkeit eine gekennzeichnete Schätzung. Die Ergebnisanzeige unterscheidet Fehler im gesamten Bericht von Fehlern während der Messung. Keine zusätzlichen Befehle an die Uhr, kein Shizuku erforderlich.

## 0.6.21

Die automatische Suche zeigt ihren Fortschritt und den aktuell geprüften Bericht. Der Ergebnisdialog und die Statusanzeige im Garmin-Reiter nennen die verwendeten Datenquellen, die Anzahl der Bluetooth-Pakete, die Messphasen und den Speicherort der ZIP. Fehlende Dateien und Unterschiede zwischen TTN-Protokoll und HCI-Auswertung werden getrennt gemeldet.

## 0.6.20

Nach einmaliger Freigabe durchsucht AD den Ordner TTN_Apps samt Unterordnern nach TTN-Messungen und passenden Android-Fehlerberichten. Berichte mit beliebigem ZIP-Namen können in TTN_Apps/Fehlerberichte abgelegt werden. Ergebnisse landen unter TTN_Apps/AlarmPlaner. Ohne erkannte Garmin-Nachrichten entsteht keine neue ZIP. Die manuelle Dateiauswahl bleibt verfügbar.

## 0.6.19

AD kann die Zeitmarken einer früheren TTN-AD-ZIP übernehmen und den ursprünglichen Android-Fehlerbericht erneut lokal auswerten. Der Export ergänzt Statistiken zu Bluetooth-Kanälen, möglichen Nachrichtenpaaren 5034/5035 und fehlenden TTN-Uploadbefehlen im HCI-Mitschnitt. Neue Messungen erfassen einen Zeitanker für den Abgleich. Keine zusätzlichen Schreibbefehle an die Uhr. Garmin Connect bleibt gekoppelt, kein Shizuku erforderlich.

## 0.6.18

Geführte Bluetooth-Diagnose AA bis AD. AA protokolliert das Zeitfenster einer Connect-Synchronisierung. AB schaltet nach Bestätigung nur den Wecker um 18 Uhr per TTN ohne eigene Sync-Anfrage um. AC öffnet Connect für den Vergleich. AD wertet einen manuell ausgewählten Android-HCI-Mitschnitt lokal aus und erstellt automatisch ein Diagnose-ZIP mit Zeitachse, Kanälen und Antwortzuordnung. Ohne HCI-Datei ist nur eine eingeschränkte TTN-Diagnose möglich. Keine Entkopplung, kein Shizuku. Frühere Einzeltests sind einklappbar.

## 0.6.17

W, X und Y versuchen zuerst die reguläre Anmeldung auf Kanälen mit deaktivierten Benachrichtigungen (0000). Meldet die Uhr bei der Anmeldung „busy“, stellt TTN die eigene Änderung zurück und versucht nach Bestätigung den nächsten Kanal. Bereits aktive Kanäle (0100) kommen erst nach 15 Sekunden Ruhe infrage. TTN verändert deren Benachrichtigungseinstellungen nicht.

Nach Beginn des Datei-Uploads gibt es keinen automatischen Kanalwechsel und keinen erneuten Versand. Die Kopplung mit Garmin Connect bleibt bestehen. Ein unbestätigter Kanalzustand wird gemeldet. Bitte das Ergebnis an der Uhr kontrollieren.

## 0.6.16

W, X und Y prüfen die Kanäle 3 bis 0 vor dem Auslesen und erneut nach der Sendebestätigung. TTN beobachtet alle geeigneten Kanäle gleichzeitig. Ein Kanal kommt nach 15 Sekunden durchgehender Ruhe infrage. Bei Gleichstand hat Kanal 3 Vorrang. Nach 60 Sekunden ohne geeigneten Kanal endet die Beobachtung ohne Schreibversuch.

Der Multi-Link-Bericht zeigt Kanal, Zeitpunkt, Länge und grobe Paketart sowie die Auswahl. Die Kopplung bleibt erhalten. TTN öffnet Garmin Connect bei diesen Tests nicht und wiederholt den Versand nicht automatisch.

## 0.6.15

W, X und Y nutzen den Verbindungsweg von Test Z auf Kanal 3. TTN beobachtet den Kanal vor dem Auslesen und nach der Sendebestätigung jeweils 15 Sekunden. Bei Datenverkehr während dieser Zeit bricht TTN ab. Es gibt keinen automatischen Kanalwechsel und keinen automatischen Neuversand. TTN beendet nur die eigene lokale Anmeldung und behält die Kopplung bei.

Die Tests stehen bei bereits eingelesener Uhr oben im Garmin-Menü. W schaltet 18 Uhr ein, X aus. Beide fragen eine Synchronisierung an. Y schaltet ohne diese Anfrage um. Bitte den tatsächlichen Zustand an der Uhr prüfen.

## 0.6.14

Test Z beobachtet Kanal 3 oder optional Kanal 2 für 15 Sekunden. Bei bereits aktivierten Benachrichtigungen und ausbleibendem Verkehr versucht TTN einmal, die Wecker auszulesen. Kein Wecker-Upload und keine Änderung der Benachrichtigungseinstellungen auf der Uhr. Z und der passive Test protokollieren bis zu zwölf Drei-Byte-Meldungen pro Kanal in Hexdarstellung.

Die Updateprüfung vergleicht jetzt die Versionscodes von GitHub Raw und der GitHub-API. Bei unterschiedlichen Ständen wird der höhere gültige Code bevorzugt. Die Info-Seite zeigt den installierten Code und die Ergebnisse der Quellen.

## 0.6.13

Der passive Kanaltest liest die Benachrichtigungseinstellungen ab Kanal 3 und zählt 30 Sekunden lang eingehende Meldungen auf bereits aktivierten Kanälen. Der separate Bericht lässt sich kopieren oder als CSV speichern. Der Test ändert keine Wecker, sendet keine Garmin-Steuerbefehle und öffnet Garmin Connect nicht. Ausbleibende Meldungen belegen keinen freien Kanal.

## 0.6.12

Findet TTN vor dem Datentransfer keinen freien Multi-Link-Kanal, baut die App ihren Bluetooth-Zugriff nach 3, 10 und 30 Sekunden neu auf. Die Anzeige zeigt den nächsten Versuch. Bei erfolgloser Kanalsuche lässt sich der Multi-Link-Bericht bei W, X und Y direkt speichern. Er enthält die gelesenen Kanalwerte und die Ergebnisse der Abmeldung auf Uhr und Handy. Kein automatischer Neuversand. Die Kopplung mit Garmin Connect bleibt erhalten.

## 0.6.11

W und X testen das Ein- und Ausschalten des 18-Uhr-Weckers mit einer zusätzlichen Sync-Anfrage. Y dient zum Vergleich ohne diese Anfrage. Nach Verbindungsende erinnert TTN bis zu 60 Minuten an die Kontrolle auf der Uhr. Die Zeitpunkte der Eingaben und offene Protokollanfragen erscheinen im CSV-Export. Garmin Connect bleibt gekoppelt und wird in diesen Tests von TTN nicht geöffnet. P bis U sind unter „Weitere Tests“ verfügbar.

## 0.6.10

Test V ist oben in der Garmin-Übersicht sichtbar. Er kann den letzten unveränderten S-Versuch aus dem Protokoll übernehmen oder unabhängig mit eigener Zeitmessung gestartet werden. V erhält eine eigene Messzeile. Kein neuer Upload erforderlich.

## 0.6.9

Test V ergänzt einen erfolglosen S-Versuch mit zwei Minuten Wartezeit und bei Bedarf einer reinen Lesekontrolle. Die lokale Bluetooth-Auswertung verarbeitet HCI-Dateien und passende Android-Fehlerberichte. Sie unterstützt experimentell MLR und exportiert Ereignisse und den Vergleich zweier Aufnahmen als CSV.

## 0.6.8

Die Einzeltests S, T und U prüfen drei Bluetooth-Auslöser für 18:00 ohne Öffnen von Garmin Connect durch TTN. Nach der Trennung folgen 30 Sekunden Wartezeit und die Kontrolle an der Uhr. Die CSV erfasst Antwort, Sync-Meldung und zusätzlichen Abschluss. Keine Kopplungsänderung. Die Wirkung auf der Uhr ist noch offen.

## 0.6.7

Vergleichstests P, Q und R mit sichtbarem Connect und 90 Sekunden Beobachtung.

## 0.6.6

Einzeltests K–P und optionale Rückkehr zu Home.

## 0.6.5

Hintergrundtests K–M und Expertenbereich.

## 0.6.4

Testreihe H–J mit Startabständen und Erfolgsstatistik.

## 0.6.3

Test G, 18:00 einschalten und Garmin Connect automatisch öffnen.

## 0.6.2

Trennungstest F mit 10/30/60 s, Lesekontrolle und optionalem Sync.

## 0.6.1

Lesetest ohne Upload, Sync-Vergleich E und Diagnose 5052/5036.

## 0.6.0

Test D mit verzögerter Sync-Anfrage und 5043/5044-Diagnose.

## 0.5.9

Übernahmetest A/B/C, Lesekontrolle und BTSnoop-Auswertung.

## 0.5.8

CSV prüfen und vorhandene Messwerte kopieren.

## 0.5.7

Langzeittest mit Kontrollen nach 90, 180 und 300 Sekunden.

## 0.5.6

Automatische Sync-Anfrage im geführten Test.

## 0.5.5

Bluetooth-Live-Diagnose und lokale ADB-Weiterleitung.

## 0.5.4

Geführte Schalttests und aufgeräumtes Garmin-Menü.

## 0.5.3

Schichtplan-Rückmeldung und Schalttests bei gesperrtem Telefon.

## 0.5.2

Profilzuordnung, Schichtplan, Mehrfachauswahl und Sync-Test.

## 0.5.1

vier Wecker einzeln schalten, FIT-Filter und Phasenzeiten.

## 0.5.0

19 Uhr per Mini-FIT einschalten und Blockgröße testen.

## 0.4.9

Mini-FIT und Bluetooth-Geschwindigkeitstest.

## 0.4.8

Bluetooth-Test zum Ausschalten des 19-Uhr-Weckers vor Connect-Sync.

## 0.4.7

geführter Einschaltversuch, Bluetooth-Prüfung und Dienstübersicht.

## 0.4.6

19-Uhr-Wecker ausschalten und Übernahme separat prüfen.

## 0.4.5

Weckermenü, Sync und FIT getrennt prüfen.

## 0.4.4

getrennte Sync-Diagnose und BUSY-Wartezeiten ohne Upload.

## 0.4.3

Transferstatus vor Upload und verlängerte Bluetooth-Sitzung.

## 0.4.2

Übernahmetest ohne Upload mit Transferstatus und FIT-Vergleich.

## 0.4.1

Bluetooth-Tests und Kontrollabrufe im Vordergrunddienst.

## 0.4.0

Core Sync bei BUSY auf der TTN-Verbindung, Kontrollabrufe und Diagnose.

## 0.3.9

sichtbarer Start ohne USB und Diagnose der Freigabe.

## 0.3.8

19:00 in beide Richtungen und Übernahmetest ohne Neustart.

## 0.3.7

19-Uhr-Einschaltversuch ohne USB mit Sicherungsabgleich.

## 0.3.6

MTU, 19-Uhr-Einschalttest und zeitversetzte Kontrollen.

## 0.3.5

5004-Blockgrößen, adaptive Zeitlimits und Übertragungsdiagnose.

## 0.3.4

Bluetooth-Aktualisierung und experimenteller 19-Uhr-Schreibtest mit USB-Abgleich.

## 0.3.3

FIT-Sicherung, USB-Vergleich und lokaler 19-Uhr-Test.

## 0.3.2

Menüsuche ohne Sportprofile, Wecker-Direkttest und lokale FIT-Schaltprobe.

## 0.3.1

Suchstand reparieren und bei Lesefehlern automatisch neu starten.

## 0.3.0

Automatische Menüsuche ohne Fokusmodi und Fortschrittsanzeige.

## 0.2.9

Menüsuche fortsetzen und Uhren, Schlaf, Zeit und Schichtkalender priorisieren.

## 0.2.8

Menübaum, CSV-Export und vereinfachter Garmin-Reiter.

## 0.2.7

Realtime-Initialisierung, Hauptmenü und ID-Diagnose.

## 0.2.6

Realtime-Antworten 5043 und 5044, Statuscodes und Zuordnung.

## 0.2.5

Weckermenü lesen, Verzeichnissuche und zeitversetzte Abrufe.

## 0.2.4

Manueller Wellness-Test mit Vorher-Nachher-Vergleich.

## 0.2.3

Realtime Settings und korrigierter Diagnoseexport.

## 0.2.2

SYNC_READY und Diagnose für vier Abrufwege.

## 0.2.1

Drei Bluetooth-Abrufmethoden und Weckervergleich.

## 0.2.0

Read Garmin alarms via Multi-Link.

## 0.1.10

Multi-Link session and directory pagination.

## 0.1.9

Multi-Link directory diagnostics.

## 0.1.8

BLE-Gerätedaten und FIT-Weckervergleich.

## 0.1.7

Lesende BLE-Diagnose und CSV-Export.

## 0.1.6

GitHub-Updates unabhängig vom Offline-Import.

## 0.1.5

Passive Gerätediagnose für Garmin Connect.

## 0.1.4

Zweiter Abrufweg und Update-Diagnose.

## 0.1.3

Garmin Connect Test und Statusprüfung.

## 0.1.2

signierte Android-App und Updateinformationen.
