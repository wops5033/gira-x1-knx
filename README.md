# Gira X1 programmieren: Wie geht das eigentlich – Anleitung, GPA-Software, Visualisierung und Videokurs im Check (inkl. Schritt-für-Schritt-Einrichtung)

Stell dir vor, du sitzt vor deinem Gira X1 Server. Das Gerät läuft. Du hast die GPA-Software geöffnet. Und dann... weißt du nicht mehr weiter.

So geht es gefühlt jedem zweiten Bauherrn und Elektriker, der zum ersten Mal versucht, einen **Gira X1 zu programmieren**. Das Gerät selbst ist kompakt, die Idee dahinter klar – aber zwischen „anschließen" und „Haus läuft per Smartphone" liegen ein paar hundert Einstellungen, die sich niemand spontan erschließen.

Dieser Artikel zeigt dir, wie die **Gira X1 Programmierung** tatsächlich funktioniert: von der GPA-Software über den Import der ETS-Daten bis hin zur fertigen Visualisierung auf der Gira X1 App. Und weil du wahrscheinlich nicht Monate damit verbringen willst, erkläre ich auch, wie du das Ganze erheblich schneller hinbekommen kannst.

---

## Was ist der Gira X1 – und warum braucht er eine Programmierung?

Der **Gira X1 Server** ist ein kompakter KNX-Server für Einfamilienhäuser und Wohnungen. Er sitzt auf der Hutschiene im Verteilerkasten, hat eine KNX-Busschnittstelle und eine IP-Schnittstelle – und verbindet beides miteinander.

Das klingt schlicht. Ist es aber nicht, sobald man versucht, daraus ein steuerbares Haus zu machen.

Der Gira X1 kann ohne Programmierung gar nichts. Er ist ein leerer Container, in den du erst reinladen musst: welche Räume gibt es, welche Geräte hängen am Bus, wie soll die Visualisierung aussehen, was passiert bei Sonnenuntergang mit den Jalousien? Das alles wird über die **Gira Projekt Assistent Software (GPA)** eingerichtet – einer kostenlosen Software von Gira, aktuell in Version 6.0 (seit Oktober 2025).

Die häufigste Frage aus Bauherren-Foren: „Wie lange dauert die Gira X1 Programmierung?" Ehrliche Antwort: Ohne Anleitung schnell einmal mehrere Stunden bis Tage. Mit einer guten Schritt-für-Schritt-Anleitung: rund 2 Stunden für ein komplettes Haus.

---

## Was brauchst du, bevor du anfängst?

Bevor der Gira X1 überhaupt programmiert werden kann, müssen ein paar Voraussetzungen stimmen. Die meisten Probleme entstehen nicht beim Programmieren selbst – sondern weil vorher etwas fehlt.

**Du brauchst:**

1. Einen installierten und ans Netzwerk angeschlossenen Gira X1 Server (LAN-Kabel, KNX-Bus verbunden)
2. Ein bestehendes ETS-Projekt mit angelegten Gruppenadressen (ETS5 oder ETS6)
3. Die kostenlose **Gira Projekt Assistent Software (GPA)** – Download über Gira direkt, aktuell Version 6.0
4. Einen Windows-PC oder Laptop zur Programmierung
5. Die **Gira X1 App** auf Smartphone oder Tablet (kostenlos im App Store / Google Play)

Optional, aber hilfreich: Ein Gira S1 als VPN-Fernzugriff-Server – ist aber laut Smartest-Home-Experte Frank Völkel ausdrücklich kein Pflichtbestandteil, kann auch weggelassen werden.

---

## Gira X1 programmieren: Die 15 Schritte im Überblick

Die offizielle Gira-Dokumentation listet den Prozess auf, aber ohne Praxiskontext wirkt er schnell trocken. Hier der reale Ablauf, wie er in der Praxis aussieht:

**Schritt 1** – Gira X1 in der ETS anlegen: Den Server als neues Gerät im ETS5/ETS6-Projekt einfügen, physische Adresse vergeben, Applikationssoftware spielen.

**Schritt 2** – GPA-Software installieren: Installation des Gira Projekt Assistenten, erste Konfigurationsschritte, Benutzerkonto anlegen.

**Schritt 3** – Gebäudestruktur anlegen: Alle Räume, Etagen und Bereiche des Hauses im GPA abbilden.

**Schritt 4** – ETS-Daten importieren: Das bestehende ETS-Projekt in den Gira Projekt Assistenten importieren und die Gruppenadressen nach Gebäudestruktur filtern.

**Schritt 5** – Bedienelemente einfügen: Symbole auswählen und den einzelnen Schaltfunktionen (Licht, Jalousie, Heizung etc.) zuordnen.

**Schritt 6** – Visualisierung einrichten: Grafische Benutzeroberfläche gestalten, Berechtigungen für verschiedene Nutzer (Admin, Gast, Kinder) vergeben.

**Schritt 7** – Logiken einrichten: Beispielsweise die automatische Jalousienachführung anhand des Sonnenstands per Logik-Modul aufbauen.

**Schritt 8** – Inbetriebnahme: Alle Daten auf den Gira X1 Server übertragen – dieser Schritt dauert dank IP-Übertragung nur wenige Sekunden.

**Schritt 9** – Gira X1 App konfigurieren: Darstellung auf Smartphone, Tablet und Windows-Touchscreen einrichten.

**Schritt 10** – Szenen einrichten: Mehrere Funktionen zu einer Szene zusammenfassen (z.B. „Abendessen": Licht dimmen, Jalousie halb runter, Temperatur anpassen).

**Schritt 11** – Überwachungskameras einbinden: IP-Kameras in die Visualisierung integrieren.

**Schritt 12** – Anwesenheitssimulation einrichten: Aufzeichnung und automatischer Ablauf – Licht geht an und aus, als wärst du zu Hause.

**Schritt 13** – VPN-Fernzugriff einrichten: Verschlüsselter Fernzugang per Smartphone auf das komplette Haus – Heizung, Jalousien, Beleuchtung, Kameras.

**Schritt 14** – Datensicherung: Export und Import von Projekten, besonders relevant für Elektriker mit mehreren Baustellen.

**Schritt 15** – Logik-Bausteine: Eigene Logikfunktionen entwickeln oder Bausteine fremder Hersteller importieren.

Das sind insgesamt rund 800 Einzeleinstellungen, die in diesen 15 Abschnitten zusammenkommen.

---

## Gira X1 App: Die Visualisierung auf Smartphone, Tablet und Windows

Das Ziel der ganzen Programmierung ist dieses: Ein Gebäude, das du per Fingertipp auf dem Smartphone steuerst.

Die **Gira X1 App** ist die kostenlose Client-Software, die die Verbindung zwischen Nutzer und Server herstellt. Sie läuft auf iOS, Android und Windows. Das bedeutet: Du kannst dein Haus vom iPad aus steuern, vom Android-Tablet in der Küche – und auch vom großen Touchscreen-PC an der Wand.

Was die App kann: Licht ein- und ausschalten, dimmen, Jalousien fahren, Raumtemperaturen einstellen, Szenen aktivieren, Überwachungskameras anzeigen, Anwesenheitssimulation starten. Alles in einer grafischen Oberfläche, die du während der Programmierung selbst gestaltest.

Der Unterschied zum Gira Homeserver: Die X1-Einrichtung ist einfacher und schneller. Der Homeserver ist mächtiger, braucht aber deutlich mehr IT-Know-how und ist für größere Objekte wie Hotels oder Villen ausgelegt. Wer ein Einfamilienhaus oder eine Wohnung steuern will, ist mit dem Gira X1 in der Regel besser bedient.

---

## Gira X1 Videokurs von Smartest Home: Was steckt drin?

Wer sich das Programmieren nicht mühsam aus Foren zusammensuchen will, findet bei **Smartest Home** von Frank Völkel eine praxiserprobte Alternative.

Frank Völkel ist seit 2008 im KNX-Smart-Home-Bereich aktiv und hat seitdem über 190 anspruchsvolle KNX-Projekte geplant und begleitet. Der Gira X1 Videokurs ist sein didaktisch aufbereitetes Praxiswissen – komprimiert auf 2 Stunden Klick-Anleitung zum Nachmachen.

Der Kurs richtet sich ausdrücklich an Menschen ohne Vorkenntnisse. Das heißt: Kein Vorwissen vorausgesetzt, kein technischer Hintergrund nötig.

### Was ist im Kurs enthalten?

| Bestandteil | Details |
|---|---|
| Videokurs | 2 Stunden, 15 Abschnitte, ~800 Einstellungen |
| GPA-Praxisprojekt | Download inklusive – fertige Projektdatei zum Nachmachen |
| Alle Versionen | Gira X1 Server von 2016 bis 2026 abgedeckt |
| GPA-Software-Version | Aktuell GPA 6.0 (Stand Oktober 2025) |
| Visualisierung | Vollständige Einrichtung der Gira X1 App auf Smartphone, Tablet und Windows |
| Zugang | Dauerhafter Zugang zum Mitgliederbereich, unbegrenzt wiederholbar |
| Garantie | 14 Tage 100% Geld-zurück-Garantie |

### Kurspreis

| Paket | Inhalt | Preis |
|---|---|---|
| GIRA X1 Komplettpaket | 2h Videokurs + GPA-Projekt-Download + Gira X1 App Einrichtung | [129 € – Jetzt sichern](https://www.digistore24.com/redir/303866/daninonicolesd9d7/) |

Einmaliger Kauf, kein Abo. Bezahlung per PayPal, Kreditkarte, Sofortüberweisung, Überweisung oder Ratenzahlung möglich.

👉 [Gira X1 Videokurs für 129 € kaufen – inkl. GPA-Praxisprojekt zum Download](https://www.digistore24.com/redir/303866/daninonicolesd9d7/)

---

## Was spart dir der Videokurs wirklich?

Wer den Weg ohne Anleitung geht, kennt das Muster: Ein Forum-Thread hier, eine Gira-Dokumentation dort, ein YouTube-Video zu einer alten GPA-Version. Stunden vergehen. Manchmal Tage.

Das konkrete Angebot des Kurses: Du siehst in Echtzeit, wie Frank Völkel Schritt für Schritt ein komplettes Haus im GPA einrichtet. Du machst es parallel nach. Zwei Stunden später läuft deine Visualisierung.

Das spart nach eigenen Angaben von Smartest Home viele hundert Stunden Einarbeitungszeit. Ob das für jeden so aufgeht, hängt natürlich vom Einzelprojekt ab – aber der strukturierte Ablauf durch alle 15 Kursabschnitte verhindert zumindest das klassische „ich hab wieder was vergessen"-Problem.

Die 14-tägige Geld-zurück-Garantie nimmt das Risiko aus der Kaufentscheidung. Wer nach dem Kurs nicht zufrieden ist, bekommt den Kaufpreis ohne Wenn und Aber zurück.

---

## Gira X1 vs. Gira Homeserver: Kurz erklärt

Eine Frage, die immer wieder auftaucht: Brauche ich den Gira X1 oder doch den Homeserver?

Kurze Antwort:

- **Gira X1** → für Einfamilienhäuser und Wohnungen, schnell einzurichten, GPA-Software, bis ca. 350 qm
- **Gira Homeserver 4** → für größere Objekte (Villen, Hotels, Gewerbegebäude), deutlich mehr Aufwand, höhere IT-Anforderungen, mehr Möglichkeiten

Wer ein normales Haus oder eine Wohnung automatisieren will, braucht den Homeserver nicht. Der X1 reicht – und lässt sich nach diesem Videokurs auch selbst programmieren.

---

## FAQ: Gira X1 programmieren

**Welche Software brauche ich für die Gira X1 Programmierung?**
Ausschließlich die kostenlos erhältliche **Gira Projekt Assistent Software (GPA)** – aktuell in Version 6.0, verfügbar als Download von Gira. Eine Lizenz ist für die GPA nicht nötig.

**Brauche ich Vorkenntnisse, um den Gira X1 zu programmieren?**
Nein – aber du brauchst ein bestehendes ETS-Projekt mit Gruppenadressen. Die eigentliche X1-Programmierung über den GPA kann auch ohne IT-Hintergrund erlernt werden, wenn man eine Schritt-für-Schritt-Anleitung hat.

**Wie lange dauert die Gira X1 Programmierung für ein ganzes Haus?**
Die Datenübertragung auf den Server selbst dauert Sekunden. Die eigentliche Konfiguration – Gebäudestruktur anlegen, Visualisierung einrichten, Logiken aufbauen – dauert ohne Anleitung mehrere Stunden bis Tage. Mit einer Klick-Anleitung ist ein vollständiges Projekt in rund 2 Stunden machbar.

**Funktioniert der Videokurs mit der aktuellen GPA-Version?**
Ja. Der Smartest-Home-Kurs deckt alle Gira X1 Server-Versionen von 2016 bis 2026 ab und wurde laut Kursseite auf die aktuelle GPA 6.0 (Oktober 2025) angepasst.

**Was kostet der Gira X1 Videokurs von Smartest Home?**
129 € einmalig, inkl. dauerhaftem Zugang, GPA-Praxisprojekt zum Download und 14-tägiger Geld-zurück-Garantie. Erhältlich über [Digistore24](https://www.digistore24.com/redir/303866/daninonicolesd9d7/).

**Brauche ich einen Gira S1 für den Fernzugriff?**
Nein. Der Gira S1 ist optional und ermöglicht einfachen Fernzugriff über das Gira-Portal ohne VPN-Konfiguration. Für verschlüsselten VPN-Zugang gibt es auch andere Wege, die der Videokurs ebenfalls abdeckt.

---

Wenn du den Gira X1 programmieren willst und dabei nicht wochenlang in Foren suchen möchtest, ist der [Smartest-Home-Videokurs](https://www.digistore24.com/redir/303866/daninonicolesd9d7/) der direkteste Weg zum Ziel – mit einer klaren Schritt-für-Schritt-Anleitung, einem Praxisprojekt zum Mitmachen und genug Hintergrundwissen, um später auch Änderungen selbst vorzunehmen.
