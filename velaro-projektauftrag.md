# Projektauftrag
## Velaro – Operatives Geschäftsverwaltungssystem für KMU

**Projektnummer:** DA-2026-001  
**Version:** 1.0  
**Datum:** April 2026  
**Status:** Zur Genehmigung  

---

## 1. Projektidentifikation

| | |
|---|---|
| **Projektname** | Velaro |
| **Projekttyp** | Diplomarbeit / Softwareentwicklung |
| **Auftraggeber** | Alexander-David Beck (WebeckIT) |
| **Auftragnehmer** | Alexander-David Beck |
| **Betreuende Lehrperson** |  |
| **Schule** | HTL-Leonding  |
| **Projektzeitraum** |  |
| **Kooperationspartner** | Christian Höfer, Atlas Kälte |
| | Christian Eichert, CAE Ingenieurbüro für Maschinen- und Anlagenbau e.U. |

---

## 2. Ausgangssituation

Kleine und mittlere Unternehmen (KMU) im B2B-Bereich verwalten ihre Kunden, Aufträge und Termine häufig über eine Kombination aus Excel-Tabellen, E-Mail-Postfächern und handschriftlichen Notizen. Diese fragmentierte Arbeitsweise führt zu Informationsverlust, mangelnder Transparenz und ineffizienten Prozessen im Tagesgeschäft.

Dazu kommt ein weiteres Problem das oft unterschätzt wird: Interne Aufgaben und Projekte ohne Kundenbezug werden häufig gar nicht strukturiert erfasst. To-do-Listen auf Notizzetteln, mündliche Absprachen und fehlende Zuständigkeiten führen dazu, dass interne Vorhaben ins Stocken geraten oder gänzlich in Vergessenheit geraten. Gerade in kleinen Teams ohne dediziertes Projektmanagement fehlt ein zentraler Ort für interne Aufgaben und Projekte.

Bestehende Softwarelösungen am Markt sind für diese Zielgruppe ungeeignet, da sie entweder zu kostspielig, zu komplex in der Bedienung oder nicht DSGVO-konform betreibbar sind. Eine einfache, schlanke und auf den KMU-Alltag zugeschnittene Lösung fehlt am Markt.

WebeckIT, als Auftraggeber dieses Projekts, benötigt für den eigenen Betrieb ein solches System und sieht gleichzeitig die Möglichkeit, dieses als Softwareprodukt an bestehende Kunden anzubieten.

---

## 3. Projektziel

Entwicklung eines webbasierten operativen Verwaltungssoftware namens **Velaro**, das die zentralen Alltagsprozesse kleiner B2B-Betriebe in einer einzigen schlanken Oberfläche vereint:

- Verwaltung von Firmen und Kontaktpersonen
- Verfolgung und Verwaltung von Aufträgen
- Koordination von Terminen und Kalenderereignissen
- Strukturierte Erfassung interner Aufgaben und Projekte

Das System soll ohne technisches Vorwissen bedienbar, DSGVO-konform und sowohl lokal als auch cloudbasiert betreibbar sein.

---

## 4. Projektumfang

### 4.1 Im Umfang enthalten (MVP Version 1.0)

| Modul | Beschreibung |
|---|---|
| **Firmenverwaltung** | Erfassung und Verwaltung von Firmen inkl. Kundenstatus, Kontaktdaten und Notizen |
| **Kontaktpersonen** | Mehrere Ansprechpartner pro Firma mit Rollen und Kontaktdaten |
| **Auftragsverwaltung** | Aufträge erstellen, zuordnen und mit Status, Priorität und Deadline verwalten |
| **Termine & Kalender** | Termine erstellen, Firmen zuordnen, Kalenderansicht (Monat / Woche) |
| **Interne Todos** | Aufgaben ohne Kundenbezug erstellen, zuweisen und verwalten |
| **Dashboard** | Tagesübersicht mit offenen Aufträgen, Terminen und zuletzt bearbeiteten Firmen |
| **Benutzerverwaltung** | Zwei Rollen (Admin / Mitarbeiter), JWT-Authentifizierung, Passwortverwaltung |

### 4.2 Nicht im Umfang enthalten

| Feature | Begründung |
|---|---|
| **Buchhaltung & Rechnungslegung** | Separates Tool sinnvoller; Velaro ergänzt bestehende Buchhaltungslösungen |
| **KI-Features** | Für eine spätere Version geplant; überdimensioniert für den MVP |
| **Mobile App** | Web-Responsive Oberfläche reicht für den MVP aus |

---

## 5. Erwartete Projektergebnisse

| Ergebnis | Beschreibung |
|---|---|
| **Lauffähige Webanwendung** | Vollständig funktionsfähiger MVP mit allen definierten Modulen |
| **Quellcode** | Sauber strukturierter, dokumentierter Quellcode auf einem Git-Repository |
| **Deployment** | Docker-Setup für lokales und cloudbasiertes Deployment |
| **Diplomarbeit** | Wissenschaftliche Dokumentation des gesamten Entwicklungsprozesses |

---

## 6. Technologie

| Schicht | Technologie |
|---|---|
| Frontend | React + Next.js |
| Styling | Tailwind CSS |
| Backend / CMS | Payload CMS |
| Datenbank | PostgreSQL |
| Authentifizierung | Payload Auth (JWT + bcrypt) |
| Deployment | Docker + Docker Compose |

---

## 7. Meilensteine

| Meilenstein | Beschreibung | Geplant bis |
|---|---|---|
| **M1 – Konzept & Planung** | Projektdefinition, Datenbankschema, Architektur |  |
| **M2 – Grundstruktur** | Projektsetup, Auth, Datenbankanbindung |  |
| **M3 – Backend** | Alle REST-API-Endpunkte fertiggestellt und dokumentiert |  |
| **M4 – Frontend** | Alle UI-Module fertiggestellt und getestet |  |
| **M5 – Testing & Bugfixing** | Manuelle Tests, Bugfixes, Deployment-Test |  |
| **M6 – Diplomarbeit** | Schriftliche Ausarbeitung fertiggestellt |  |
| **M7 – Abgabe** | Abgabe des Gesamtprojekts | |

---

## 8. Risiken

| Risiko | Wahrscheinlichkeit | Auswirkung | Maßnahme |
|---|---|---|---|
| Umfang zu groß für Einzelperson | Mittel | Hoch | Klarer MVP-Fokus, Ausblick für Folgeversionen |
| Technische Probleme mit neuem Stack | Niedrig | Mittel | Frühzeitiges Prototyping in Woche 1-2 |
| Zeitverzug durch Schulalltag | Niedrig | Mittel | Puffer von 20% in der Zeitplanung |
| Zeitverzug durch eigenes Unternehmen | Hoch | Hoch | Feste Entwicklungszeiten pro Woche einplanen und einhalten |
| Datenschutzanforderungen nicht erfüllt | Niedrig | Hoch | DSGVO-Konformität von Beginn an einplanen |

---

## 9. Abgrenzung

Velaro ist kein ERP-System, keine Buchhaltungssoftware und kein reines Projektmanagement-Tool. Es ist ein schlankes operatives Geschäftsverwaltungssystem das den täglichen Bedarf kleiner B2B-Betriebe an Kunden-, Auftrags- und Terminverwaltung abdeckt. Interne Aufgaben und Projekte werden ebenfalls zentral verwaltet, jedoch ohne den Overhead komplexer Projektmanagement-Plattformen. Das System ergänzt bestehende Buchhaltungs- und ERP-Lösungen, ersetzt diese aber nicht.

---

## 10. Kooperationspartner

Das Projekt wird in Zusammenarbeit mit folgenden Unternehmen durchgeführt, die als Praxisreferenz und Evaluierungspartner fungieren:

| Name | Unternehmen |
|---|---|
| Christian Höfer | Atlas Kälte |
| Christian Eichert | CAE Ingenieurbüro für Maschinen- und Anlagenbau e.U. |

Die Kooperationspartner stellen ihren Namen und ihr Unternehmen als Praxisreferenz zur Verfügung und unterstützen das Projekt durch die Bestätigung der Praxisrelevanz des entwickelten Systems.

---

## 11. Genehmigung

| Rolle | Name | Unterschrift | Datum |
|---|---|---|---|
| Auftraggeber | WebeckIT | | |
| Auftragnehmer | Alexander-David Beck | | |
| Betreuende Lehrperson | [Name des Professors] | | |
| Kooperationspartner | Christian Höfer | | |
| Kooperationspartner | Christian Eichert | | |
