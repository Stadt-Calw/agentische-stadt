# Der Verwaltungsstack

Elf Schichten vom Netzanschluss bis zum KI-Agenten

Ein KI-Agent kann nur bearbeiten, was digital vorliegt, lesbar ist, rechtlich gilt und über eine Schnittstelle erreichbar ist. Ein Agent ist eine Software, die einen Auftrag in mehreren Schritten selbst ausführt und dabei andere Systeme benutzt.

Jede Schicht baut auf den darunterliegenden auf. Teil I beschreibt das papierlose Rathaus. Diese Schichten sind in Calw im Wesentlichen umgesetzt. Die Regeln sind Empfehlungen; was in Calw gilt, steht jeweils unter „Calw“. Teil II beschreibt die agentische Stadt. Sie ist im Aufbau.

| | Schicht | Ergebnis |
|---|---|---|
| | **Teil II: Die agentische Stadt** | |
| 11 | Agenten | Arbeitsschritte werden erledigt |
| 10 | Landkarte, Register und Schnittstellen | Zuständigkeit und Stand abfragbar, Daten schreibbar |
| | **Teil I: Das papierlose Rathaus** | |
| 9 | Posteingang und Vorgang | Arbeit kommt digital an und läuft digital weiter |
| 8 | Signatur | Schriftform ohne Papier |
| 7 | Texterkennung (OCR) | Inhalt durchsuchbar und auswertbar |
| 6 | Ersetzendes Scannen | Papieroriginal entfällt |
| 5 | E-Akte | eine führende Akte |
| 4 | Software | Standard statt Sonderlösung |
| 3 | Identität und Sicherheit | geprüfte Anmeldung, geregelte Rechte |
| 2 | Betrieb | hybride Cloud statt eigener Serverräume |
| 1 | Netz und Geräte | Glasfaser und mobile Arbeitsplätze |

Zu Teil I gehören außerdem das Veränderungsmanagement, das alle Schichten begleitet, und die neue Arbeitswelt, die daraus folgt.

---

# Teil I: Das papierlose Rathaus

## 1 Netz und Geräte

- **Regel:** Glasfaser an jeden Verwaltungsstandort. Je Büroarbeitsplatz ein Laptop, zwei Monitore und ein Headset mit Geräuschunterdrückung.
- **Grund:** Akte und Fachverfahren liegen nebeneinander auf dem Bildschirm. Das ersetzt den Ausdruck. Mit dem Headset sind Telefonate und Videokonferenzen auch in offenen Räumen möglich.
- **Nötig:** ausreichende Bandbreite, zentrale Geräteverwaltung, gesicherter Zugriff von außen.
- **Calw:** Laptops haben die festen Arbeitsplatzrechner abgelöst.
- **Prüffrage:** Kann jede Person im Homeoffice dasselbe tun wie im Büro?

![Oberbürgermeister Florian Kling mit orangefarbener Glasfaser am Fenster](bilder/glasfaser.jpg)

*Foto: Glasfaser für Calw, Mai 2023.*

## 2 Betrieb

- **Regel:** Hybride Cloud, also eine Mischung aus Clouddiensten und betreutem Rechenzentrum, statt eigener Serverräume.
- **Aufteilung:** Bürosoftware und E-Akte als Dienst aus der öffentlichen Cloud; eigene Server und ältere Fachverfahren in einem betreuten Rechenzentrum.
- **Grund:** Eine kleine IT-Abteilung kann eigene Server kaum dauerhaft aktuell und sicher halten.

| Absicherung | Inhalt |
|---|---|
| Auftragsverarbeitungsvertrag (AVV) | Pflicht, wenn ein Dienstleister personenbezogene Daten im Auftrag verarbeitet (Art. 28 DSGVO) |
| Datenschutz-Folgenabschätzung | Pflicht bei voraussichtlich hohem Risiko (Art. 35 DSGVO); für Bürosoftware und E-Akte in der Cloud empfohlen |
| Ort der Verarbeitung | vertraglich auf die EU begrenzt; Ausnahmen, etwa bei Fernwartung, einzeln geregelt (Art. 44 ff. DSGVO) |
| Vertragsklauseln | Unterauftragnehmer, Umgang mit Behördenanfragen aus Drittstaaten, Löschung und Rückgabe der Daten |
| Ausstieg | Datenexport in offenen Formaten, vertraglich zugesichert und praktisch getestet |
| Betrieb | Datensicherung, Notfallplan |

- **Restrisiko:** Bei US-Anbietern schließt ein Speicherort in der EU einen Zugriff nach US-Recht nicht sicher aus. Das gehört in die Risikoabwägung.
- **Alternative:** Quelloffene Arbeitsplatzlösungen für die öffentliche Verwaltung sind für uns eine Option. In Funktionsumfang und Bedienbarkeit liegen sie nach unserer Einschätzung derzeit deutlich hinter den großen Cloud-Anbietern. Wer den Ausstieg vorbereitet, kann wechseln, sobald sich das ändert.
- **Prüffrage:** Ist der Export der eigenen Daten schon einmal vollständig getestet worden?

## 3 Identität und Sicherheit

- **Regel:** Eine Anmeldung je Person, zweiter Faktor für alle, Rechte nach Aufgabe.
- **Für Agenten:** eigene Kennung, nur die nötigen Rechte, jeder Zugriff protokolliert.
- **Prüffrage:** Lässt sich zu jeder Änderung sagen, wer oder was sie ausgelöst hat?

## 4 Software

- **Grundsatz:** Beschafft wird nur Software mit verfügbarer, dokumentierter Schnittstelle zum Lesen und Schreiben.
- **Bevorzugt:**
  - **REST-API:** verbreitete Bauart von Schnittstellen, über die Programme Daten per Webtechnik abrufen und ändern.
  - **MCP (Model Context Protocol):** offenes Protokoll, über das KI-Anwendungen Daten und Funktionen anderer Systeme nutzen. MCP setzt häufig auf einer vorhandenen API auf.
- **Ebenfalls Bedingung:** vollständiger Datenexport; Zugriff nur mit Anmeldung, Rechten und Protokoll.

| Fall | Vorgehen |
|---|---|
| Aufgabe, die alle Kommunen gleich haben | Marktstandard kaufen, eigene Regeln anpassen |
| Gleichwertige freie Software vorhanden, Betrieb gesichert | Open Source einsetzen |
| Einfacher, unkritischer Ablauf im eigenen Amt | Low-Code; zentral erfasst, dokumentiert, mit benannter zuständiger Person |
| Kritischer oder umfangreicher Ablauf | als Anwendung mit Versionsverwaltung, Tests und Dokumentation entwickeln; kein Low-Code im Alleingang eines Amts |
| Verbindung zwischen Systemen oder Lücke am Markt | selbst entwickeln, dokumentieren, offen lizenzieren, durch Dritte betreibbar halten |

- **Prüffrage:** Kann ein anderes System die Daten ohne Zutun des Herstellers lesen und schreiben?

## 5 E-Akte

- **Regel:** Eine führende Akte. Papier und Laufwerke sind keine Parallelablage.
- **Rechtsgrundlage:** § 6 EGovG BW. Gemeinden können ihre Akten elektronisch führen. Tun sie es, sichern sie Lesbarkeit, Integrität, Authentizität, Verfügbarkeit und Vertraulichkeit nach dem Stand der Technik.
- **Nötig:** Aktenplan; Pflichtangaben Aktenzeichen, Vorgang, Dokumententyp; Versionierung; Löschfristen; Übergabe an das Archiv.
- **Calw:** E-Akte mit Aktenplan seit Dezember 2022, Regeln für Aufbewahrung und Löschung seit Mai 2025.
- **Prüffrage:** Findet eine Vertretung den Vorgang ohne Rückfrage?

## 6 Ersetzendes Scannen

- **Regel:** Scannen, prüfen, Original nach Frist vernichten.
- **Rechtsgrundlage:** § 7 EGovG BW. Behörden, die Akten elektronisch führen, sollen Papier nach dem Stand der Technik übertragen und danach vernichten oder zurückgeben, sobald es nicht mehr aufzubewahren ist. Das Nähere regelt die Behördenleitung.
- **Technischer Maßstab:** BSI TR-03138 (TR-RESISCAN), Version 1.5. Die Richtlinie ist ein Handlungsleitfaden ohne Pflicht zur Zertifizierung.

### Ersetzendes Scannen funktioniert wie eine Beglaubigung

Eine Person vergleicht Original und Scan und steht mit ihrem Namen dafür ein, dass beide übereinstimmen.

1. **Original prüfen:** Liegt wirklich das Original vor? Duplikate, zum Beispiel mit gedruckter Unterschrift, erhalten einen Vermerk als Kopie.
2. **Abzeichnen:** Das Original erhält das Namenszeichen der scannenden Person mit dem Verweis auf RESISCAN.
3. **Scannen:** Die Person scannt mit ihrem eigenen Benutzerkonto. Sie gilt damit als Ersteller der Datei.
4. **Bestätigen:** Sie vergleicht den Scan mit dem Original und bestätigt die Übereinstimmung in der E-Akte, zum Beispiel mit einem Kennzeichen in den Metadaten. Die Bestätigung wird protokolliert.

So ist gesichert, dass nur Originale ersetzend gescannt werden. Das Scannen einer Kopie ist nach der TR-RESISCAN kein ersetzendes Scannen.

| Die TR-RESISCAN verlangt | Inhalt |
|---|---|
| Strukturanalyse | beteiligte Systeme, Netze, Anwendungen |
| Schutzbedarfsanalyse | normal, hoch oder sehr hoch, jeweils für Integrität, Vertraulichkeit und Verfügbarkeit |
| Verfahrensdokumentation | Ablauf, Zuständigkeiten, Maßnahmen, Anweisung für die Scannenden |
| Vollständigkeitsprüfung | bildliche und inhaltliche Übereinstimmung; bei normalem Schutzbedarf und weitgehend automatisiertem Ablauf genügen regelmäßige Stichproben |
| Transfervermerk je Scan | wer, wann, womit, Ergebnis der Prüfung; untrennbar mit dem Scan verknüpft |
| Integritätsschutz | nach Schutzbedarf gestaffelt, siehe Kapitel „Signatur“ |
| Bildkompression | Verfahren mit „Symbol Coding“ (aus dem JBIG2-Standard) sind verboten, weil Zeichen vertauscht werden können |

- **Scanweg:** Eine Middleware auf den Scannern, zum Beispiel MyQ oder eine vergleichbare Software, scannt direkt in die E-Akte oder das DMS. Das ist zwingend notwendig, damit Scans unveränderlich bleiben und jeder Schritt protokolliert ist. Einen Zwischenschritt über Netzlaufwerk oder E-Mail gibt es nicht.
- **Tipp für Ausschreibungen:** Mit einer solchen Middleware ist die Verwaltung bei Scannern, Druckern und Multifunktionsgeräten nicht an Hersteller oder Modelle gebunden. Einziges Mindestkriterium: Die bereits eingesetzte Middleware muss auf den angebotenen Geräten laufen.
- **Beweiswert:** Die Vernichtung des Originals verringert laut BSI den Beweiswert. Ein nachweisbar ordnungsgemäßer Scanprozess gleicht das möglichst weit aus.
- **Öffentliche Urkunden:** Nach § 371b ZPO gelten für den Scan die Beweisregeln öffentlicher Urkunden entsprechend, wenn eine Behörde nach dem Stand der Technik gescannt hat und die Übereinstimmung bestätigt ist. Für private Urkunden gilt die Vorschrift nicht.
- **Ausnahmen:** Eine Negativliste nennt Originale, die auf Papier bleiben. Entscheidend ist, wer die Urschrift verwahrt, nicht wie wichtig ein Dokument aussieht.
- **Calw:** im Einsatz seit September 2023; die Eingangspost wird vier Wochen nach dem Scannen vernichtet.
- **Prüffrage:** Gibt es zu jedem Scan einen Transfervermerk?

### Was auf die Negativliste gehört

| Dokument | Wer verwahrt die Urschrift? | Folge |
|---|---|---|
| Postzustellungsurkunde | Die Behörde, die zustellen ließ. Die Urkunde geht an sie zurück und beweist die Zustellung (§ 3 LVwZG, §§ 182, 418 ZPO). | Negativliste: Die Posteingangsstelle scannt kopierend, das Original kommt dort in einen Schuhkarton. |
| Notarieller Vertrag | Der Notar, in seiner Urkundensammlung (§ 45 BeurkG). Die Kommune erhält nur eine Ausfertigung oder Abschrift, auch wenn Siegel und Kordel daran hängen. | Nicht auf der Negativliste: Ersetzendes Scannen ist möglich. |

Aufzuheben sind Ausfertigungen, die im Original vorgelegt werden müssen, zum Beispiel vollstreckbare Ausfertigungen.

## 7 Texterkennung (OCR)

- **Regel:** Jeder Scan erhält eine Textebene. Das Bild bleibt maßgeblich, der erkannte Text ist ein Hilfsmittel.
- **Einordnung:** OCR (optische Zeichenerkennung) ist ein eigener Schritt nach dem ersetzenden Scannen. Die TR-RESISCAN enthält dazu keine Vorgaben.
- **Zwei Wege:** Der Scanner liefert die Textebene gleich mit, oder eine OCR-Software ergänzt sie in der E-Akte.

| Grenze | Folge |
|---|---|
| Erkennungsfehler bei Zahlen, Namen, Handschrift, Stempeln | Beträge, Daten und Kontoverbindungen gegen eine zweite Quelle prüfen |
| Tabellen und Spalten verlieren ihre Ordnung | Layout mit auswerten |
| Nachträgliches „Optimieren“ der PDF-Datei kann das Bild verändern | verbotene Kompression abschalten, Bild unverändert lassen |
| OCR macht aus Papier keine strukturierten Daten | wo möglich strukturiert empfangen, etwa als elektronische Rechnung im XML-Format |

- **Calw:** Eine OCR-Software ist über eine Schnittstelle an die E-Akte angebunden. Sie bearbeitet regelmäßig und automatisch alle neuen PDF-Dateien ohne Textebene, große Mengen nachts. Das gilt auch für digitalisierte Altakten.
- **Prüffrage:** Findet die Volltextsuche ein Wort aus der Mitte eines zehn Jahre alten Scans?

## 8 Signatur

- **Regel:** Erst prüfen, welche Form vorgeschrieben ist. Qualifiziert signiert wird nur, wo Gesetz, Schutzbedarf oder Empfänger es verlangen.
- **Rechtsgrundlage:** eIDAS-Verordnung (EU) Nr. 910/2014. Sie gilt unmittelbar.

| Stufe | Wirkung | Einsatz |
|---|---|---|
| Einfache Signatur | als Beweismittel zulässig; ersetzt die gesetzliche Schriftform nicht | formfreie Vorgänge |
| Fortgeschrittene Signatur | der Person zugeordnet, Änderungen erkennbar (Art. 26); ersetzt die gesetzliche Schriftform nicht | formfreie Vereinbarungen mit höherem Nachweisbedarf |
| Qualifizierte Signatur (QES) | der handschriftlichen Unterschrift gleichgestellt (Art. 25) | gesetzliche Schriftform nach § 126a BGB und § 3a Abs. 2 LVwVfG |

### Empfehlung: Fernsignatur statt Signaturkarte

Bei der Fernsignatur liegt der Signaturschlüssel sicher beim Vertrauensdiensteanbieter und nicht auf einer Karte. Die Beschäftigten brauchen weder PKI-Karte noch Kartenlesegerät am Arbeitsplatz.

1. **Einmalig ausweisen:** Die Person registriert sich bei einem qualifizierten Vertrauensdiensteanbieter, zum Beispiel D-Trust (Bundesdruckerei), und weist sich mit dem Personalausweis aus. Das geht mit Online-Ausweisfunktion, PIN und Smartphone.
2. **Signieren:** Jede qualifizierte Signatur gibt sie mit einem zweiten Faktor frei, per App oder SMS.

- **Signatursoftware:** De-facto-Marktstandard ist aus unserer Sicht Docusign. Die Bedienung ist sehr einfach. Über Plugin oder Schnittstelle lässt sich die Software an E-Akte und DMS anbinden, die Fernsignatur von D-Trust ist integriert.
- **Ablauf:** Das Dokument wird aus der E-Akte zur Signatur gegeben und kommt signiert mit Prüfprotokoll dorthin zurück.

### Gescannte Dokumente in der E-Akte

**Grundsatz:** Ein ersetzend gescanntes Dokument mit normalem Schutzbedarf braucht innerhalb der E-Akte keine QES. Geprüfte Anmeldung, Rechte, Versionierung und Protokollierung bilden dort die Vertrauensebene. Die QES kommt bei Bedarf hinzu, wenn ein Dokument das Haus verlässt.

| Bedingung | Grundlage |
|---|---|
| Die Verfahrensdokumentation weist schriftlich nach, dass dieser Schutz gegen unbemerkte Änderungen ausreicht. Ohne den Nachweis sieht die Richtlinie bei normalem Schutzbedarf fortgeschrittene Signaturen oder Siegel vor. | TR-RESISCAN, A.IS.1 |
| Der Schutz umfasst auch den Transfervermerk und beginnt beim Scannen. | TR-RESISCAN, A.NB.4 und A.IS.1 |
| Bei hohem oder sehr hohem Schutzbedarf der Integrität verlangt die Richtlinie eine QES oder ein qualifiziertes Siegel, bei sehr hohem zusätzlich einen qualifizierten Zeitstempel. | TR-RESISCAN, A.AM.IN.H.1 und A.AM.IN.SH.2 |
| Soll eine gescannte öffentliche Urkunde vor Gericht die Vermutung der Echtheit haben, müssen Scan und Bestätigung qualifiziert signiert oder gesiegelt sein. Das kann auch nachträglich geschehen: Beschäftigte signieren erst, wenn das Dokument die E-Akte als Vertrauensebene verlässt und an Externe wie Gerichte geht. | § 371b Satz 2, § 437 ZPO |

### Verträge und Vereinbarungen

**Grundsatz:** Für privatrechtliche Verträge der laufenden Verwaltung genügt die einfache oder fortgeschrittene Signatur, soweit kein Gesetz Schriftform verlangt. Für andere Verträge, die die Gemeinde verpflichten, gilt § 54 GemO. Ist Schriftform nur vereinbart, reicht im Zweifel die telekommunikative Übermittlung (§ 127 Abs. 2 BGB).

| Grenze | Folge |
|---|---|
| Erklärungen, die die Gemeinde verpflichten, außerhalb der laufenden Verwaltung (§ 54 GemO BW) | Schriftform oder elektronische Form mit „dauerhaft überprüfbarer Signatur“; auf der sicheren Seite ist die QES; zu unterzeichnen durch den Bürgermeister oder die in § 54 Abs. 2 genannten Vertretungen |
| Geschäfte der laufenden Verwaltung und Erklärungen aufgrund einer formgerechten Vollmacht (§ 54 Abs. 4 GemO BW) | keine besondere Form nach der Gemeindeordnung; andere Formvorschriften gelten weiter |
| Gesetzliche Schriftform (§ 126 BGB) | QES jeder Vertragspartei (§ 126a BGB) |
| Öffentlich-rechtlicher Vertrag (§ 57 LVwVfG) | Schriftform, elektronisch mit QES |
| Elektronische Form ausgeschlossen, etwa bei Kündigung und Auflösung von Arbeitsverhältnissen (§ 623 BGB) und Bürgschaft (§ 766 BGB) | Papier mit eigenhändiger Unterschrift |
| Grundstücksgeschäfte (§ 311b BGB) | notarielle Beurkundung |

- **Nötig:** eine Liste, welcher Vorgang welche Stufe braucht, und eine örtliche Festlegung, was laufende Verwaltung ist.
- **Calw:** elektronische Signatur aus der E-Akte seit März 2023.
- **Prüffrage:** Weiß die Sachbearbeitung ohne Rückfrage, welche Stufe ihr Vorgang braucht?

## 9 Posteingang und Vorgang

- **Regel:** Zentral scannen und verteilen; danach bleibt der Ablauf bis zum Ausgang digital.
- **Einstieg:** Damit kann eine Kommune jederzeit beginnen, unabhängig von den Altakten. Ab dem Stichtag fließt kein neues Papier mehr in die Ämter.
- **Warum das Papier gar nicht erst ankommen darf:** Verwaltungen arbeiten sicherheitsorientiert. Was auf Papier im Amt landet, kommt schnell wieder in den Leitzordner, weil man es ja noch einmal brauchen könnte.
- **Altakten:** Der Bestand wächst nicht mehr und wird nach und nach kleiner. Es gibt drei Wege: Aufbewahrungsfristen auslaufen lassen, Akten über die Registratur aus den Verwaltungsgebäuden herausnehmen oder von einem Scandienstleister digitalisieren lassen.
- **Häufiger Fehler:** Nur der Eingang wird digitalisiert, der Ablauf dahinter bleibt auf Papier.
- **Nötig:** Zuständigkeiten, Vertretung, Fristen, digitale Freigabe, digitaler Postausgang.
- **Calw:** Gescannte Rechnungen wurden anfangs wieder ausgedruckt und gestempelt, bis im Dezember 2023 der digitale Rechnungsablauf folgte.
- **Prüffrage:** Wird zwischen Eingang und Ausgang noch etwas ausgedruckt?

## Veränderungsmanagement

- **Regel:** Das Tempo bestimmt die Organisation. Die Technik ist meist früher fertig.
- **Mittel:** Multiplikatoren aus den Ämtern, viermal im Jahr ein halber Schulungstag ohne Publikumsverkehr, Online-Kurse und eine Dienstanweisung, die mit jedem Schritt wächst.
- **Führung:** Die Leitung stellt zuerst um. Über Beschaffungen und größere Änderungen entscheidet die Führungsrunde im IT-Rat, die IT berät.
- **Umstellung:** Vorlauf geben, dann zu einem festen Termin umschalten.
- **Calw:** Die Technik war 2020 weitgehend vorhanden, die Umstellung der Organisation dauerte rund fünf Jahre.
- **Prüffrage:** Wer im Amt hilft, wenn der neue Ablauf hakt?

## Neue Arbeitswelt

- **Regel:** Erst papierlos, dann offene Räume. Sonst stehen Aktenschränke im Großraum.
- **Nötig:** Zonen für ruhiges Arbeiten, Besprechung und Austausch.
- **Calw:** Der Stab des Oberbürgermeisters stellte 2023 um, während die Papierakten noch abgelöst wurden; beides überlappte sich.
- **Prüffrage:** Kann jede Person auch an einem anderen Platz im Haus ohne Einschränkung arbeiten?

![Raum mit Stehtisch und Sofas](bilder/besprechungszone.jpg)

*Foto: Zone für Austausch und kurze Besprechungen, Juni 2024.*

## Reihenfolge der Einführung in Calw

| Datum | Schritt |
|---|---|
| Mai 2022 | gemeinsame Dokumentenablage |
| Dezember 2022 | E-Akte mit Aktenplan |
| März 2023 | elektronische Signatur |
| September 2023 | ersetzendes Scannen, digitaler Posteingang |
| Oktober 2023 | altes Dokumentensystem überführt |
| Dezember 2023 | digitaler Rechnungsablauf |
| Juni 2024 | digitaler Postausgang |
| Mai 2025 | Aufbewahrung und Löschung |

Genannt ist jeweils das Datum der Regelung.

---

# Teil II: Die agentische Stadt

## 10 Landkarte, Register und Schnittstellen

- **Regel:** Die Verwaltung ist als Modell beschrieben, jeder Vorgang hat ein eindeutiges Zeichen, jedes System lässt sich lesen und beschreiben.

| Baustein | Frage | Inhalt |
|---|---|---|
| Organisationslandkarte | Wer ist zuständig? | Einheiten, Rollen, Vertretungen, Befugnisse |
| Prozesslandkarte | Was tut die Verwaltung, und in welchen Schritten? | Leistungen, Vorgangsarten, Abläufe, Rechtsgrundlagen, Freigabepunkte |
| Systemlandkarte | Wo liegen die Daten? | führendes System je Objekt und Art des Zugangs |
| Register | Wo steht der Vorgang? | Ablauf- und Prozessdaten: Zeichen, Art, Zuständigkeit, Stand, Fristen, Schritte |
| Schnittstellen | Wie kommt man an die Daten? | Lesen und Schreiben über REST-API oder MCP, mit Rechten und Protokoll |

- **Modell und Ontologie:** Die drei Landkarten bilden zusammen das Verwaltungsmodell. Seine Grundlage ist eine Ontologie: eine maschinenlesbare Festlegung, welche Objekte es gibt (etwa Person, Grundstück, Vertrag, Bescheid), was sie bedeuten und wie sie zusammenhängen. So verstehen Menschen, Programme und Agenten unter „Vertrag“ dasselbe.
- **Umfang:** Das Modell muss zum Start nicht vollständig sein. Zunächst genügen Leistung, Zuständigkeit, System und Rechtsgrundlage. Die Beschreibung wächst mit den Vorgängen, die tatsächlich bearbeitet werden.
- **Trennung:** Dokumente bleiben in der E-Akte, Fachdaten im Fachverfahren. Das Register enthält nur Ablauf- und Prozessdaten.
- **Register:** Zweimal gemeldet ist einmal registriert. Der Verlauf zeigt, ob Mensch, Programm oder Agent gehandelt hat. Vorhandene Fachzeichen bleiben gültig. Ausgewertet wird nie je Person.
- **Engpass:** Fachverfahren ohne Schnittstelle. Dort überträgt weiterhin ein Mensch die Daten von Hand.
- **Calw:** Das Register ist als digitales Eingangsbuch im Einsatz. Das Modell liegt als Entwurf vor. Die gemeinsame Verbindungsebene ist im Aufbau, einzelne Anbindungen bestehen.
- **Prüffrage:** Lassen sich Zuständigkeit und Stand eines Vorgangs ohne Anruf feststellen?

## 11 Agenten

- **Regel:** Der Agent erledigt, der Mensch entscheidet.
- **Feste Abläufe:** Automatisierung und Ablaufsteuerung sind feste Software. Gleiche Angaben führen zum gleichen Ergebnis. Ein Sprachmodell sichert das nicht zu und steuert deshalb keinen Ablauf.
- **Beitrag der KI:** lesen, einordnen, entwerfen. Weiterleiten, Fristen überwachen und Daten übertragen leisten verbundene Systeme nach festen Regeln. Die Schnittstellen dafür lassen sich mit KI bauen.
- **Rechtliche Grenze:** Ein vollständig automatisch erlassener Verwaltungsakt ist nur zulässig, wenn eine Rechtsvorschrift ihn erlaubt und weder Ermessen noch Beurteilungsspielraum besteht (§ 35a LVwVfG). Seit Februar 2026 können Behörden in Baden-Württemberg das in diesen Grenzen befristet erproben (§ 17a EGovG BW).

| Nötig | Inhalt |
|---|---|
| Auftrag | beschriebene Aufgabe mit Anfang, Ende und Abbruchregel |
| Rechte | eigene Kennung, Zugriff nur auf das Nötige |
| Protokoll | jeder Schritt mit Zeit, Quelle und Ergebnis |
| Freigabepunkt | festgelegte Stelle, an der ein Mensch entscheidet |
| Verantwortung | eine zuständige Person je Agent |
| Austauschbarkeit | Auftrag, Daten und Protokoll liegen außerhalb des Sprachmodells |

- **Stufen:** Für jede Vorgangsart gilt eine von drei Stufen: Assistenz, Vorschlag oder Routine (Haupttext, Kapitel 5). Bei Ermessen, Personal und Politik liefert der Agent nur zu. Eine höhere Stufe setzt nachgewiesene Ergebnisse auf der vorherigen voraus.
- **Prüffrage:** Kann die freigebende Person das Ergebnis tatsächlich prüfen?

---

## Rechtsnormen und technische Richtlinien

**Europäische Union**

- eIDAS-Verordnung (EU) Nr. 910/2014, Art. 25, 26: https://eur-lex.europa.eu/legal-content/DE/TXT/?uri=CELEX:32014R0910
- Datenschutz-Grundverordnung (EU) 2016/679, Art. 28, 35, 44 ff.: https://eur-lex.europa.eu/eli/reg/2016/679/oj?locale=de

**Bund**

- Bürgerliches Gesetzbuch, §§ 126, 126a, 127, 311b, 623, 766: https://www.gesetze-im-internet.de/bgb/
- Zivilprozessordnung, §§ 182, 371b, 418, 437: https://www.gesetze-im-internet.de/zpo/
- Beurkundungsgesetz, §§ 45, 47: https://www.gesetze-im-internet.de/beurkg/

**Baden-Württemberg** (nicht amtliche Fassungen)

- Gemeindeordnung, § 54: https://lxgesetze.de/gemo/54
- E-Government-Gesetz, §§ 6, 7: https://lexaris.de/book/version/documentflat/head/1123169; § 17a: Gesetzblatt 2026 Nr. 19, https://www.landtag-bw.de/resource/blob/621464/281bdf4cd941b1d94841d3daafe0f0f0/GBl2026019.pdf
- Landesverwaltungszustellungsgesetz, § 3: https://dejure.org/gesetze/LVwZG/3.html
- Landesverwaltungsverfahrensgesetz, §§ 3a, 35a, 57: https://dejure.org/gesetze/LVwVfG/3a.html, https://lxgesetze.de/lvwvfg/35a, https://lxgesetze.de/lvwvfg/57

**Technische Richtlinien und Standards**

- BSI TR-03138 Ersetzendes Scannen (RESISCAN), Version 1.5: https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/Publikationen/TechnischeRichtlinien/TR03138/TR-03138_V1_5.pdf
- D-Trust, Fernsignatur sign-me, Produktblatt: https://www.d-trust.net/files/dokumente/pdf/produktblatt_sign-me.pdf; Kurzanleitung vom 15.12.2026: https://www.d-trust.net/files/dokumente/pdf/kurzanleitung_sign-me.pdf
- Docusign, Zusammenarbeit mit D-Trust (Herstellerangabe): https://www.docusign.com/de-de/fallstudien/partnerschaft-d-trust-und-docusign
- Model Context Protocol, Spezifikation: https://modelcontextprotocol.io/specification/latest

Rechtsstand: Dezember 2026
