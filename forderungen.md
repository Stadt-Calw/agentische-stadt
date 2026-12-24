# Forderungen

Was andere liefern müssen, damit Kommunen mit Agenten arbeiten können

Agenten brauchen Zugang zu Fachdaten, Registern und Recht. Über diesen Zugang entscheidet eine Kommune nicht allein. Acht Forderungen, nach Adressat geordnet. Stand: 24. Dezember 2026.

## Hersteller von Fachverfahren

### 1. Dokumentierte Schnittstelle zum Lesen und Schreiben

**Vorhanden:** Der IT-Planungsrat hat im März 2026 Standards für den Deutschland-Stack beschlossen, die gemeinsame Technikplattform von Bund und Ländern. Die Standardliste nennt REST, OpenAPI und MCP [1, 2]. REST ist die übliche Bauart für Webschnittstellen, OpenAPI ein Format zu ihrer Beschreibung. Das Model Context Protocol (MCP) verbindet KI-Anwendungen mit Daten und Funktionen anderer Systeme.

**Was fehlt:** Die Liste verpflichtet keinen Hersteller, ein vorhandenes Fachverfahren zu öffnen.

**Folge:** Ohne Schreibzugriff überträgt ein Mensch das Ergebnis von Hand.

**Forderung:** Jedes Fachverfahren hat eine dokumentierte Schnittstelle, am besten eine REST-API oder MCP. Sie deckt die fachlichen Funktionen der Oberfläche ab und beachtet deren Rechte. Ohne Schnittstelle kein Kauf.

**Erfüllt, wenn**
- die Dokumentation vor der Vergabe vollständig vorliegt,
- die Kommune in einer Testumgebung einen Vorgang über die Schnittstelle anlegt, ändert und wieder ausliest,
- jeder Zugriff mit Person und Agent protokolliert wird,
- der Hersteller die Anbindung von Drittsystemen nicht von seiner Zustimmung abhängig macht.

### 2. Vollständiger Datenexport ohne Aufpreis

**Vorhanden:** Für Clouddienste regelt der Data Act den Anbieterwechsel. Exportierbare Daten sind in einem strukturierten, gängigen und maschinenlesbaren Format herauszugeben, sofern keine gemeinsamen Normen veröffentlicht sind (Art. 30 Abs. 5 VO (EU) 2023/2854). Ab dem 12. Januar 2027 sind Wechselentgelte unzulässig (Art. 29 Abs. 1) [3].

**Was fehlt:** Die Regeln gelten für Clouddienste und betreffen vor allem den Wechsel und die parallele Nutzung. Einen jederzeitigen Vollexport im Grundpreis sichern sie nicht ausdrücklich zu. Bei paralleler Nutzung dürfen Anbieter die Kosten der Datenextraktion weiterhin berechnen (Art. 34 Abs. 2). Software auf Servern der Kommune ist nach unserem Verständnis der Definition in Art. 2 Nr. 8 in der Regel nicht erfasst.

**Folge:** Wer seine Daten erst bei der Kündigung erhält, kann einen Wechsel vorher weder prüfen noch glaubhaft ankündigen.

**Forderung:** Der Export steht im laufenden Betrieb jederzeit zur Verfügung, unabhängig vom Betriebsmodell. Er umfasst Datensätze, Dokumente, Verknüpfungen und Bearbeitungsverlauf in einem offenen Format und ist im Grundpreis enthalten.

**Erfüllt, wenn**
- die Kommune den Export selbst auslöst,
- eine Beschreibung aller Felder beiliegt,
- ein Dritter die Daten ohne Hilfe des Herstellers einlesen kann und Anzahl und Verknüpfungen stimmen.

## Komm.ONE und andere IT-Dienstleister

### 3. Fachdaten abfragbar machen, auch für Agenten

**Vorhanden:** FIT-Connect transportiert Anträge zwischen Onlinedienst und Verwaltungssystem und kann Antworten zurücksenden [4]. Ein Vertreter von Komm.ONE sieht in KI-Agenten einen der nächsten großen Schritte. Mit drei weiteren Dienstleistern plant Komm.ONE laut Absichtserklärung eine Registerplattform mit offenen Schnittstellen [5, 6]. Mit KM-Connect hat Komm.ONE bereits ein eigenes Produkt, auf dem sich aufbauen lässt. Es kann heute Anträge aus FIT-Connect entgegennehmen [17], der Ausbau ist in Planung.

**Was fehlt:** Der Transport einer Nachricht beantwortet keine Frage nach dem Stand eines Falls oder einem offenen Betrag. Eine öffentlich dokumentierte Schnittstelle, über die Kommunen ihre Daten in den Fachverfahren von Komm.ONE allgemein abfragen können, haben wir nicht gefunden.

**Folge:** In diesen Verfahren liegen Pflichtaufgaben, die eine Kommune kaum verlagern kann. Ohne Zugang übertragen Beschäftigte dort Daten von Hand.

**Forderung:** Die Dienstleister öffnen ihre Fachverfahren für die Kommunen, deren Daten sie verarbeiten, am besten über eine eigene Datendrehscheibe mit einem Zugang für alle Verfahren. Dazu gehören Lesen, Schreiben und Benachrichtigung bei Änderungen, auch für Agenten, die die Kommune selbst auswählt. Komm.ONE sollte KM-Connect dafür strategisch priorisieren und zum einheitlichen Zugang zu allen eigenen Fachverfahren ausbauen.

**Erfüllt, wenn**
- ein öffentliches Verzeichnis je Fachverfahren Schnittstelle, Umfang und Preis nennt,
- für jedes Verfahren ohne Schnittstelle ein Termin veröffentlicht ist,
- ein Agent der Kommune den Stand eines Falls abfragt und ein freigegebenes Ergebnis zurückschreibt, ohne Bildschirmautomatisierung und ohne Dateiversand.

## Bund und Land

### 4. Gesetze maschinenlesbar veröffentlichen

**Vorhanden:** Die Bundesagentur für Sprunginnovationen (SPRIND) arbeitet an „Law as Code“, also Recht als ausführbare Logik neben dem Gesetzestext [7]. Das Bundesdigitalministerium plant Pilotprojekte [8]. Die Justizministerkonferenz hat die Erprobung im November 2026 begrüßt [9].

**Was fehlt:** Ein amtlicher Regelsatz, den Kommunen im Vollzug verwenden können, und ein verbindlicher Zeitplan über die Erprobung hinaus.

**Folge:** Jede Kommune und jeder Hersteller übersetzt dieselbe Vorschrift heute selbst in Formulare und Programme.

**Forderung:** Wer eine Vorschrift erlässt, veröffentlicht den Regelsatz gleich mit. Er enthält Voraussetzungen, Fristen, Berechnungen und Ausnahmen. Ermessen und Beurteilungsspielräume sind gekennzeichnet und bleiben Menschen vorbehalten. Zu beginnen ist mit Vorschriften, die Kommunen in großer Zahl vollziehen.

**Erfüllt, wenn**
- Regelsatz und Gesetzestext am selben Tag in Kraft treten,
- jede Regel auf Paragraf und Fassung verweist und frühere Fassungen abrufbar bleiben,
- amtliche Testfälle beiliegen,
- geklärt ist, dass bei Abweichungen der Gesetzestext gilt und wer den Fehler behebt.

### 5. Gerichtsentscheidungen in ein öffentliches Register

**Vorhanden:** „Rechtsprechung im Internet“ enthält ausgewählte Entscheidungen des Bundesverfassungsgerichts, der obersten Bundesgerichte und des Bundespatentgerichts ab 2010 [10]. Das neue Rechtsinformationsportal des Bundes bietet in der Testphase eine offene Programmierschnittstelle. Sein Bestand ist noch unvollständig und umfasst nur Bundesrecht und Bundesgerichte [11].

**Was fehlt:** In den Bundesportalen fehlen die Gerichte der Länder. Von den Entscheidungen der Zivil- und Verwaltungsgerichte aus 2023 und 2024 (ohne Amtsgerichte) waren nach einer SWR-Auswertung bundesweit 3,5 Prozent in staatlichen Datenbanken öffentlich zu finden [12].

**Folge:** Eine KI ohne Zugang zur Rechtsprechung kann Fundstellen weder belegen noch prüfen.

**Forderung:** Bund und Länder veröffentlichen anonymisierte Entscheidungen aller Instanzen in einem gemeinsamen Register mit freier Nachnutzung.

**Erfüllt, wenn**
- die Veröffentlichung die Regel ist und Ausnahmen begründet werden,
- Entscheidungen der Länder und des Bundes über dieselbe Schnittstelle abrufbar sind,
- Entscheidungen und zitierte Vorschriften verknüpft sind,
- der Anteil veröffentlichter Entscheidungen jährlich je Land und Instanz berichtet wird.

### 6. Digitale Grundlagen in den Rathäusern fördern

**Vorhanden:** Bund und Länder finanzieren gemeinsame Dienste wie FIT-Connect und das Nationale Once-Only-Technical-System (NOOTS) [13, 14].

**Was fehlt:** Ein dauerhaftes Programm für die Arbeit im Inneren der Kommunen: digitaler Posteingang, ersetzendes Scannen, E-Akte, Signatur und Schnittstellen. Für Baden-Württemberg haben wir keines gefunden.

**Folge:** Ein Onlineantrag, der im Rathaus ausgedruckt wird, spart dort keine Arbeit.

**Erfahrung aus Calw:** Digitalen Posteingang, E-Akte und Signatur haben wir ohne Fördermittel eingeführt.

**Forderung:** Fördermittel gehen zuerst in diese Grundlagen, einschließlich Einführung und Schulung. Was gefördert entwickelt wird, steht allen Kommunen offen.

**Erfüllt, wenn**
- Kommunen jeder Größe ohne Wettbewerb um Modellvorhaben Zugang haben,
- die Wirkung nachgewiesen wird, etwa durch den Anteil der Vorgänge ohne Papier,
- geförderte Software unter offener Lizenz veröffentlicht ist.

### 7. Schnittstellen vorgeben statt Lösungen

**Vorhanden:** Das Virtuelle Bauamt ist die zentrale Plattform des Landes für Bauanträge. Laut Projektbericht vom Januar 2026 sind 201 der 209 unteren Baurechtsbehörden angemeldet. Für die Übernahme in Fachverfahren braucht jede Behörde eine eigene Anbindung, die das Ministerium mit rund 40.000 Euro beziffert [15]. Eine erste Anbindung über den Standard XBau läuft seit 2025 [16].

**Was fehlt:** Eine offen dokumentierte API, über die eine Kommune beliebige eigene Systeme anbinden kann, etwa die E-Akte. Wir haben keine gefunden.

**Folge:** Kommunen suchen Umwege, die unsicher und instabil sind. Eigene Lösungen verlieren ihren Platz, auch wenn sie dasselbe leisten.

**Forderung:** Bund und Land legen Schnittstellen und Datenformate fest. Welche Lösung eine Kommune einsetzt, entscheidet sie im Rahmen ihrer Selbstverwaltung selbst. Zentrale Plattformen sind ein Angebot und haben von Beginn an eine offene API.

**Erfüllt, wenn**
- eine Kommune eine andere Lösung einsetzen kann, die dieselben Schnittstellen erfüllt,
- die API jeder zentralen Plattform öffentlich dokumentiert ist und Lesen und Schreiben erlaubt,
- die Anbindung eigener Systeme keine Einzelentwicklung je Behörde erfordert.

## Registerführende Stellen

### 8. Auskunft mit den Rechten der anfragenden Person

**Vorhanden:** NOOTS ermöglicht öffentlichen Stellen den Abruf von Nachweisen. Der Staatsvertrag gilt seit dem 1. Februar 2026 und verpflichtet zunächst zum Anschluss für Leistungen nach dem Onlinezugangsgesetz [14].

**Was fehlt:** Der Abruf in der übrigen Sachbearbeitung und eine einheitliche Regel für Agenten, die im Auftrag einer bestimmten Person anfragen.

**Folge:** Ein Sammelzugang mit weiten Rechten würde Zugriffsgrenzen aufheben, die für Menschen gelten. Ohne geregelten Zugang bleibt es bei Einzelabfragen von Hand.

**Forderung:** Register geben Auskunft per Schnittstelle, soweit das Fachrecht den Abruf erlaubt. Ein Agent sieht nie mehr als die Person, für die er arbeitet. Er erhält nur die Angaben, die der Vorgang erfordert.

**Erfüllt, wenn**
- jede Anfrage Person, Agent, Vorgang und Zweck ausweist,
- das Register die Rechte selbst prüft und sich nicht auf den Agenten verlässt,
- eine Testanfrage außerhalb der Rechte der Person abgelehnt und protokolliert wird,
- der Entzug eines Rechts sofort auch für den Agenten wirkt.

## Quellen

Abgerufen am 24. Dezember 2026.

1. IT-Planungsrat, Anlage Standards zum Deutschland-Stack (Beschlussvorschlag, 49. Sitzung): https://www.it-planungsrat.de/fileadmin/beschluesse/2026/Beschluss_2026_03_Deutschland-Stack_Standards.pdf
2. Bundestagsdrucksache 21/9020, Antwort zu Frage 3 (Beschluss B-2026/03-IT vom 18. März 2026): https://dserver.bundestag.de/btd/21/090/2109020.pdf
3. Verordnung (EU) 2023/2854 (Data Act): https://eur-lex.europa.eu/legal-content/DE/TXT/HTML/?uri=OJ:L_202302854
4. FITKO, FIT-Connect, Rückkanal: https://docs.fitko.de/fit-connect/docs/reply-channels/overview/
5. Kommune21, Integrator für die KI-Welt: https://www.kommune21.de/k21-meldungen/integrator-fuer-die-ki-welt/
6. Komm.ONE, Gemeinsame Plattform für Register-as-a-Service: https://www.komm.one/aktuelles/aktuelle-meldungen/gemeinsame+plattform+fuer+register-as-a-service
7. SPRIND, Law as Code: https://sprind.org/en/law-as-code
8. Bundesministerium für Digitales und Staatsmodernisierung, Sonderaufgabe Law as Code: https://www.it-planungsrat.de/fileadmin/beschluesse/2026/Information_2026_04_AL_Sonderauftrag_Law_as_Code.pdf
9. Justizministerkonferenz, Beschluss TOP I.22 vom 19. November 2026: https://www.justiz.nrw/sites/default/files/2026-11/I.22.%20-%20Law%20as%20Code_ohne.pdf
10. Europäisches Justizportal, Nationale Rechtsprechung, Deutschland: https://e-justice.europa.eu/topics/legislation-and-case-law/national-case-law/de_de
11. Rechtsinformationsportal des Bundes, Testphase: https://testphase.rechtsinformationen.bund.de/ und Dokumentation: https://docs.rechtsinformationen.bund.de/
12. beck-aktuell vom 5. Februar 2026 zur SWR-Auswertung: https://www.beck-aktuell.de/rechtsbranche/justiz-behoerden/swr-urteile-veroeffentlichung-2026-02-05
13. Bundestagsdrucksache 21/9020, Antwort zu Frage 6 (wie Nr. 2)
14. NOOTS-Staatsvertrag, §§ 1, 2 und 5: https://www.gesetze-im-internet.de/nootsstvtr/NOOTSStVtr.pdf
15. Statistisches Landesamt Baden-Württemberg, Projektbericht „Virtuelles Bauamt“, Januar 2026, S. 8 und 26: https://stm.baden-wuerttemberg.de/fileadmin/redaktion/dateien/PDF/Buerokratieabbau/260120_Projektbericht-Virtuelles-Bauamt.pdf
16. Stadtanzeiger Ortenau vom 21. August 2025, Mitteilung der Stadt Oberkirch: https://www.stadtanzeiger-ortenau.de/oberkirch/c-lokales/oberkirch-schafft-basis-fuer-landesweiten-rollout_a114995
17. FITKO, FIT-Connect, Anbindungskatalog, Eintrag Komm.ONE: https://docs.fitko.de/fit-connect/docs/organisation-tasks/Anbindungskatalog/
