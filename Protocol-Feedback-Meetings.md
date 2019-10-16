Meetings:
- [16.10.19](#161019)
- [23.10.19](#231019)
- [30.10.19](#301019)
- [06.11.19](#061119)
- [13.11.19](#131119)
- [20.11.19](#201119)
- [27.11.19](#271119)


## 16.10.19
### Questions:
Content:</br>
- [x] Multi-Thread to support multiple users in parallel?
Es muss Multi User fähig sein, d.h. spätestens bei der Bezahlung muss ein Problem angezeigt werden, wenn zwei Personen die gleichen Karten auswählen. Man könnte natürlich auch jederzeit updaten, aber ist mühsam und nicht gefordert. Nach Bezahlung muss einfach die DB noch konsistent sein. 
- [x] Verwendung von Kotlin erlaubt? 
ja fürs Frontend und für die Datenbank
- [x] Wer sind externe Dienstleister? 
die die nachher den Webservice nutzen - kann erst mal vernachlässigt werden
- [x] Dokumentationssprache Englisch ok? ja
- [x] Informationsangebot auf Messaging-Clients: Lösung mit verteilter Umgebung für Publisher und Subscriber nicht implementieren?
Soll implementiert werden, genauere Infos folgen aber noch. 
- [x] Genaue Sitzplatzwahl möglich oder nur Sitzplatzkategorie? 
Beides. Kommt auf Veranstaltung drauf an. Checkboxen zur Sitzplatzauswahl wären praktisch. Es soll auch sowas wie ein Warenkorb existieren, in welchem mehrere Karten mit unterschiedlichen Sitzplatzkategorien drin sein können. 

Technology-Stack:</br>

Submission Specific:
- [ ] Scope of Tests for Backend

### Notes:
Für nächste Woche:
- User Stories ausformulieren (Suchen, Buchen, Reservieren u.ä.) -> nicht zu technisch, sondern zeigen was "Angestellte" danach mit dem System machen können. 
Auftraggeber fragen welche User Stories für ihn relevant sind (zB. Buchung löschen).
Möglichst viele User Stories zum ersten Sprint bereit haben, damit wir dann eine größere Auswahl haben. 
- Überlegen, welche Technologien wir verwenden wollen bzw. wie wir alles umsetzen möchten.
- Mockups, Skizzen, Fotos etc. dem Auftraggeber zeigen
- Überlegen ob wir Scrum Master wollen. Wollen wir Pair Programming?
- Ideenaustausch, was im Praktikum gemacht wurde und sinnvoll war

Grundsätzlich Wichtiges:
- Bezahlung:
es ist bezahlt wenn er auf senden drückt
- Suchfunktion:
Pageination ist für unser Projekt nicht nötig. Selber einen Vorschlag machen wie die Suchfunktion funktionieren soll und dann vorstellen. Z.B. "Was gibt es an Silvester für klassische Konzerte?". Teilstrings sind immer sinnvoll. Datepicker wäre auch praktisch. Eventuell Genrekategorien und Orte zur Auswahl. 
- Wichtig: Möglichst einfaches Daten- und Domänenmodell erstellen. 
- Authentisieren müssen sich nur die Mitarbeiter der Firma, die die Kunden betreuen. Die Kunden selber müssen sich nie authentisieren. 
- Testdaten: können wir prinzipiell online suchen aber müssen nicht zu viele sein, 3-4 Veranstaltungsorte und 20 Kunden reicht.  
- Back End Tests mit Clients ausführen: von wo bekommen wir Clients? (Janik?)
- Junittests dokumentieren



## 23.10.19
### Questions:
### Notes:

## 30.10.19
### Questions:
### Notes:

## 06.11.19
### Questions:
### Notes:

## 13.11.19
### Questions:
### Notes:

## 20.11.19
### Questions:
### Notes:

## 27.11.19
### Questions:
### Notes:





