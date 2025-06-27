# 📄 IPERKA-Dokumentation BuzzTrip Booking

---

## I – Informieren

### Projektauftrag

Im Rahmen des Moduls **431 – Web-Projekt** wurde uns der Auftrag erteilt, eine moderne Fullstack-Webapplikation mit dem Namen *BuzzTrip Booking* zur Buchung von Business-Trips zu entwickeln. Der Auftraggeber ist die Abteilung Informatik der Berufsfachschule, vertreten durch die Fachlehrperson Herr Cavouti. Ziel ist eine praxisnahe Applikation, die eine vollständige Buchungskette abbildet.

---

### Projektziele (SMART)

> *Bis spätestens 26.06.2025 soll eine funktionsfähige, responsive Webapplikation entstehen, mit der Business-Flüge gesucht, gebucht, Sitzplätze ausgewählt und der Zahlungsstatus (fiktiv) verwaltet werden können.*

---

### Erfolgskriterien

- Frontend lauffähig und benutzerfreundlich
- mindestens 5 Testbuchungen erfolgreich durchführbar
- vollständige IPERKA-Dokumentation im Wiki
- Code nachvollziehbar kommentiert und im Github versioniert
- alle Projektschritte sauber reflektiert

---

### Rahmenbedingungen

- **Team:** Zweierteam (Matteo = Frontend, Erë-blin = Backend)
- **Zeitrahmen:** 4 Wochen (20 Lektionen)
- **Budget:** keine realen Kosten (Schulprojekt)
- **Ressourcen:** Laptops, Github, ChatGPT, Unterstützung durch Lehrpersonen und Berufsbildner
- **Abgabe:** Projekt inkl. Präsentation, Infografik und Projektjournal bis 30.06.2025

---

### Stakeholder & Interessen

#### Primäre Stakeholder
- **Lehrpersonen**: korrekte Umsetzung, gute Dokumentation, Bewertung
- **Geschäftsreisende** (fiktiv): effiziente Buchung, klare Nutzerführung

#### Sekundäre Stakeholder
- **Projektleiter**: Überblick über die gebuchten Reisen
- **Coaches / Experten**: technische Unterstützung bei Problemen
- **Teamkollege**: gute Zusammenarbeit, Erfolg des Projekts

---

### Nutzen des Produkts

- Zeitersparnis bei der Buchung von Geschäftsreisen
- zentrale Verwaltung von Flügen und Sitzplätzen
- Reduktion administrativer Aufwände
- modernes, nutzerfreundliches Frontend
- praxisnahe Anwendung von React und Spring Boot

---

### Abgrenzung

- keine echte Zahlungsabwicklung
- keine Hotel- oder Mietwagenbuchung
- keine Analytics oder Statistiken
- keine mehrsprachige Oberfläche
- kein Support für Privatkunden

---

### Risiken (bereits erkannt)

- Backend funktioniert lokal nicht (z.B. Gradle-Probleme)
- Zeitdruck durch parallele Schulaufgaben
- Versionskonflikte im Github
- Schnittstellenprobleme zwischen Frontend und Backend

---

### Massnahmen gegen Risiken

- frühzeitige Tests und Debugging
- klare Kommunikation im Team
- ChatGPT als Copilot
- Notfallplan: Fallback auf ein simples Mock-Backend (z.B. Firebase)

---

### Rechtliche & ethische Rahmenbedingungen

- keine Speicherung echter personenbezogener Daten
- keine echten Kreditkartendaten
- DSGVO/Datenschutz nur simuliert
- keine Weitergabe von Nutzerdaten

---

### Inspirationsquellen / Referenzen

- Skyscanner (als Inspiration für Flugsuche und Sitzplatzauswahl)
- Booking.com (für Buchungsübersicht)
- eigene Reiseerfahrungen

---

### Quellen & Informationsbeschaffung

- YouTube Tutorials zu Spring Boot und React
- ChatGPT als Copilot
- offizielle Java- und Spring-Dokumentationen
- Fachbücher und Schulunterlagen Modul 431
- Lehrpersonen und Coaches
- Github als Versionsverwaltung
- eigene Vorkenntnisse

---

### Modulkontext

Dieses Projekt wird im Rahmen des Moduls **431 – Web-Projekt** nach Lehrplan Informatik EFZ durchgeführt. Ziel ist es, die methodische Projektumsetzung (IPERKA), moderne Webtechnologien (React, Spring Boot) sowie agile Dokumentationsmethoden im Github-Wiki praktisch anzuwenden.

---

### Visualisierung

```mermaid
graph TD
  User[Geschäftsreisender]
  Frontend[React Frontend]
  Backend[Spring Boot Backend]
  DB[(MySQL)]
  User --> Frontend
  Frontend --> Backend
  Backend --> DB
```

---

# 📝 P – Planen

---

## Projektziele

- Bereitstellung einer modernen, reaktionsschnellen Buchungsplattform für Geschäftsreisen
- Registrierung und Login für Nutzer
- Suche und Filterung von Flügen
- Flugbuchung inklusive Sitzplatzauswahl
- Durchführung einer fiktiven Zahlung
- Benutzerfreundliche und intuitive Bedienung
- Responsive Design für Desktop und Mobil
- vollständige IPERKA-Dokumentation im Wiki
- sauberer, wartbarer Code im Github
- Endpräsentation bis zum 30.06.2025

---

## Aufgabenverteilung

| Aufgabe                      | Zuständig            |
|------------------------------|----------------------|
| Mockups (Figma)              | Matteo               |
| ERD und Datenmodellierung    | Erë-blin             |
| Frontend-Implementierung     | Matteo               |
| Backend-Implementierung      | Erë-blin             |
| Authentifizierung (JWT)      | Erë-blin             |
| API-Dokumentation            | Erë-blin             |
| Tests                        | Beide                |
| Tagesjournale & IPERKA       | Beide                |
| Deployment                   | Matteo               |

---

## Meilensteine

- **Woche 1**  
  - Kickoff  
  - Mockups in Figma  
  - ERD im Draw.io  
  - Setup Github-Repo

- **Woche 2**  
  - Frontend Grundstruktur  
  - Backend Grundstruktur  
  - Authentifizierung vorbereiten

- **Woche 3**  
  - Implementierung Flugsuche  
  - Sitzplatzauswahl  
  - Zahlungsmaske  
  - API-Tests

- **Woche 4**  
  - Endabnahme  
  - Feinschliff und Styling  
  - Präsentation vorbereiten  
  - Testing & Bugfixing

---

## Risiken

- Backend-Build (Gradle) funktioniert nicht lokal  
- Zeitdruck durch andere Module oder Prüfungen  
- fehlende Abstimmung zwischen Frontend ↔ Backend  
- Deployment-Probleme

---

## Massnahmen gegen Risiken

- regelmässige Teammeetings  
- sofortige Tests aller Schnittstellen  
- Dokumentation sauber halten  
- klare Commit-Namen und Branches  
- bei Problemen schneller Wechsel auf ein Mock-Backend (Firebase)

---

## Ressourcenplanung

- **Technologien**:  
  - React (Frontend)  
  - Spring Boot (Backend)  
  - MySQL (Datenbank)  
  - Github (Versionskontrolle)  
  - Figma (Design)  
  - Draw.io (ERD)  

- **Hilfsmittel**:  
  - ChatGPT als Copilot  
  - Schulunterlagen  
  - Tutorials / Dokus  
  - Hilfe von Lehrpersonen und Coaches

---

## Qualitätsansprüche

- saubere Architektur (Trennung Frontend/Backend)  
- Code kommentiert und nachvollziehbar  
- funktionales, benutzerfreundliches UI  
- Tests durchgeführt (manuell und automatisiert)  
- vollständige Wiki-Dokumentation  
- klare Rollenverteilung im Team

---

## Erfolgskriterien

- mindestens 5 Buchungen erfolgreich testbar  
- Sitzplatzauswahl funktioniert ohne Fehler  
- Zahlung (fiktiv) kann durchgeführt werden  
- alle Funktionen stabil  
- Feedback des Lehrers positiv  
- Endpräsentation wird pünktlich geliefert

---

## Kommunikations- und Organisationsplan

- **Wöchentliche Projektmeetings** zur Abstimmung (Freitag 9:00 Uhr)
- **Tägliches Standup** im Discord-Chat zur schnellen Abstimmung
- Konflikte werden gemeinsam gelöst, bei Unklarheiten entscheidet die Lehrperson
- Code-Reviews gegenseitig vor jedem Merge im Github

---

## Technische Abnahmekriterien

- Authentifizierung (JWT) lauffähig und getestet
- Persistente Speicherung der Buchungen in MySQL
- Frontend auf Desktop und Mobil ohne Darstellungsfehler
- Sitzplatzauswahl vollständig klickbar
- Zahlungssimulation ohne Fehler

---

## Projektmethodik

Wir orientieren uns an IPERKA und ergänzen agile Elemente:
- kurze Iterationen von 1 Woche
- schnelles Testen mit fiktiven Buchungen
- frühzeitiges Feedback durch Lehrpersonen

---

## Zeitpuffer

- 1 Lektion in Woche 4 als Reserve
- bei Blockaden: vorübergehender Einsatz eines Dummy-Backends
- zusätzliche Testzeit bei Bedarf

---

# 🚀 E – Entscheiden

## Architekturentscheidung

Wir haben uns für folgenden Technologiestack entschieden:

- **Frontend**: React  
  - moderne komponentenbasierte Architektur  
  - schnelle Entwicklung  
  - viele Open-Source-Libraries verfügbar

- **Backend**: Spring Boot  
  - stabiler, bewährter Java-Stack  
  - RESTful API  
  - einfache Integration von Security (JWT)

- **Datenbank**: MySQL  
  - weit verbreitet  
  - leicht erweiterbar  
  - gute Unterstützung durch Spring Data JPA

- **Versionierung**: Github  
  - einfache Kollaboration  
  - Branches für Features und Fixes  
  - transparente Historie

- **Mockups**: Figma  
  - schnelle Entwürfe  
  - gemeinsames Review möglich

- **ERD**: Draw.io  
  - visuelle Modellierung  
  - leicht änderbar

---

## Warum diese Architektur?

✅ React bietet eine schnelle, reaktionsfähige Oberfläche für eine angenehme User Experience  
✅ Spring Boot stellt eine saubere Trennung zwischen Backend und Frontend sicher  
✅ MySQL ist als relationale Datenbank gut geeignet für Buchungsprozesse  
✅ Figma und Draw.io ermöglichen eine enge Zusammenarbeit im Design  
✅ Github erlaubt klare Zusammenarbeit und Versionskontrolle

---

## Entscheidungsfindung im Team

- Architektur wurde gemeinsam im Kickoff-Meeting festgelegt
- Matteo bringt Erfahrung im Frontend mit (React)
- Erë-blin bringt Erfahrung im Backend mit (Spring Boot)
- Bei Konflikten wird gemeinsam entschieden, im Zweifel die Lehrperson einbezogen

---

## Alternativen geprüft

- **Vue.js** statt React → verworfen, weniger bekannt im Team  
- **Node.js** statt Spring Boot → verworfen, weniger Enterprise-fähig  
- **MongoDB** statt MySQL → verworfen, keine komplexen NoSQL-Abfragen notwendig

---

## Vorgehensmodell

Wir orientieren uns an **IPERKA**, ergänzen aber agile Elemente:

- kurze Feedback-Zyklen (wöchentlich)
- schnelle Tests von Teilfunktionen
- enge Kommunikation per Discord

---

# 🛠️ R – Realisieren

## Umsetzungsschritte

Wir haben das Projekt in mehrere Etappen realisiert, angelehnt an IPERKA und ergänzt durch agile Elemente:

1. **Kickoff & Planung**  
   - Durchführung eines gemeinsamen Kickoff-Meetings  
   - Sammlung erster Ideen  
   - Abstimmung der Aufgabenverteilung  
   - Erstellung eines groben Zeitplans mit Meilensteinen

2. **Mockups & Prototyping**  
   - erste Skizzen auf Papier:
![IMG_20250627_121845](https://github.com/user-attachments/assets/3126b76f-6b8b-448a-b0fc-ae511bbcc5bd)
![IMG_20250627_121838](https://github.com/user-attachments/assets/9f3d63f5-86da-4824-bb8a-5c8fb6632142)
![IMG_20250627_121828](https://github.com/user-attachments/assets/36dbe690-744f-4f27-adad-bca0c04ba1c8)
![IMG_20250627_121818](https://github.com/user-attachments/assets/5d40e400-3198-4beb-9532-b3e6390d965b)
![IMG_20250627_121744](https://github.com/user-attachments/assets/4808d92f-31f9-4cea-90a4-13d6f39d6ce3)
![IMG_20250627_121637](https://github.com/user-attachments/assets/3f53959f-025e-4a87-8f67-eca3d0aec9b2)
![IMG_20250627_121704](https://github.com/user-attachments/assets/2c4e0d61-1ed3-4466-956a-091be22a2010)
![IMG_20250627_121732](https://github.com/user-attachments/assets/588f2d0d-d078-4dd9-bf09-fef10364adbc)

   - erste Ideen für eine Backend-strucktur: 

![IMG_20250627_121756](https://github.com/user-attachments/assets/6a5bac90-a8af-4a8e-8fc1-6ed5bd02cd4b)
![IMG_20250627_121808](https://github.com/user-attachments/assets/5de244c8-0a6f-4c71-8f4a-3a485826b144)


   - Überarbeitung in Figma  
   - mehrere Feedbackrunden mit Coaches und Lehrpersonen  
   - Farben, Icons und Schriftart wurden von Skyscanner inspiriert  
   - finale Wireframes zur Validierung im Team präsentiert

3. **ERD & Datenmodell**  
   - Tabellenstruktur mit Draw.io definiert  
   - Beziehungen zwischen User, Booking, Flight und Passenger sauber modelliert  
   - Expertenreview eingeholt und angepasst  
   - berücksichtigt wurden z.B. Sitzplatzverfügbarkeit, Zahlungsstatus, Buchungsreferenzen

4. **Projektsetup**  
   - Github-Repository initialisiert  
   - Branches für Featureentwicklung eingerichtet  
   - Linting- und Prettier-Standards für sauberen Code eingeführt  
   - Entwicklungsumgebungen in VS Code und IntelliJ konfiguriert

5. **Frontend-Implementierung**  
   - Start mit Create React App  
   - Aufbau der Hauptseiten: Login, Flugliste, Buchung, Sitzplatzauswahl, Bestätigung  
   - Responsive Design mit Flexbox  
   - Zwischendurch grafische Verbesserungen (Icons, Farben, Buttons) laut Figma-Feedback  
   - eigene Hooks zur Formularvalidierung entwickelt  
   - später Authentifizierung und Token-Handling integriert  
   - zahlreiche Commits dokumentieren den Fortschritt, u.a.:  
     - `feat: integrate Firebase authentication and Firestore for user management and bookings`  
     - `Enhance booking confirmation: add return flight ID and selected seats to BookingConfirmation`  
     - `Implement authentication flow: add token handling in LogIn and FlightDetails components`

6. **Backend-Implementierung**  
   - Spring Boot Setup mit Gradle  
   - User-Authentifizierung via JWT  
   - Endpunkte für Buchungen, Passagiere und Flüge  
   - Testdaten vorbereitet  
   - jedoch mehrfache Build-Probleme (u.a. Systemumgebungsvariablen, Gradle-Wrapper)  
   - trotz Unterstützung durch Coaches und Lehrpersonen konnte die lokale Ausführung auf Erë-blins Laptop nicht stabil sichergestellt werden  
   - daher Entscheidung, als **Notfalllösung Firebase** einzusetzen, um das Frontend funktional zu zeigen

7. **Firebase-Fallback**  
   - Firestore als Realtime-Datenbank  
   - Authentifizierung mit Firebase Auth  
   - Integration über React-Firebase-Hooks  
   - dadurch konnten Buchungsdaten gespeichert und Anmeldungen simuliert werden  
   - im Github dokumentiert mit Commits wie  
     - `feat: integrate Firebase authentication and Firestore for user management and bookings`  
     - `new start` (Übergang auf Firebase)

**Firebase Implementierung:**

Firestore-Authentifizierung
![Screenshot 2025-06-27 123812](https://github.com/user-attachments/assets/dca49070-58ea-4305-9b6a-a20dee99878d)

Firestore-Datenbank
![Screenshot 2025-06-27 123828](https://github.com/user-attachments/assets/af2e65d1-94bc-4366-9b66-c3cf74a85900)

Firestore-Regeln
![Screenshot 2025-06-27 123847](https://github.com/user-attachments/assets/5aa0f4e6-341b-4442-ab20-6bc58a5a87ca)



---

## Testing & Integration

- manuelle Tests im Browser  
- Postman für API-Tests genutzt  
- Testaccounts in Firebase angelegt  
- mehrfache Testbuchungen durchgeführt  
- Validierung von Buchungsabläufen mit echten Nutzerszenarien  
- responsives Verhalten mit Chrome Dev Tools geprüft

---

## Probleme & Herausforderungen

- **Backend Build-Probleme**  
  → verschiedene Java-/Gradle-Versionen führten zu Abhängigkeitenfehlern  
  → Lösung: Umstieg auf Firebase als Fallback

- **Versionskonflikte im Github**  
  → mehrfach Merges erforderlich  
  → Lösung: Cleanups, z.B. `Zwischenspeicherung vor Rebase` Commit

- **Zeitdruck**  
  → mehrere Features parallel bearbeitet  
  → Lösung: Priorisierung, Daily-Checkins im Discord

---

## Ergebnisse

✅ Frontend vollständig lauffähig mit Dummy-Daten  
✅ Firebase erfolgreich integriert für Authentifizierung und Buchung  
✅ Sitzplatzauswahl und Flugbuchung funktional  
✅ Testbuchungen erfolgreich durchgeführt  
✅ Präsentations- und Wiki-Dokumentation abgeschlossen  

---

## Projektdokumentation / Nachweise

- Github-Commits lückenlos (z.B. `pls work`, `gh-pages`, `Zwischenspeicherung vor Rebase`)  
- Figma-Designs und ERD im Wiki veröffentlicht  
- Screenshots der Mockups und Buchungsübersicht vorhanden  
- Tagesjournale dokumentiert

---

## Lessons Learned

- Frühzeitiges Testen aller Tools ist entscheidend  
- Backend-Probleme dürfen nicht zu spät entdeckt werden  
- Firebase als Notfall-Backend kann Projekte retten  
- IPERKA plus agile Elemente hat sich im Team bewährt  
- Discord-Kommunikation hat viel Zeit gespart

---

# ✅ K – Kontrollieren

## Kontrollpunkte

Wir haben das Projekt an folgenden definierten Punkten überprüft:

- **Mockups** (Figma) mit finalem Frontend abgeglichen  
  → Positionen, Farben, Schriften konsistent  
- **ERD** mit Firestore-Modell verglichen  
  → Relationen wurden sinnvoll im Firebase-Dokumentmodell nachgebildet  
- **User Stories**  
  - Flugsuche → umgesetzt  
  - Buchung → umgesetzt  
  - Sitzplatzauswahl → umgesetzt  
  - Zahlungssimulation → umgesetzt  
  - Bestätigung → umgesetzt  
- **Responsives Verhalten**  
  - überprüft mit Chrome Dev Tools  
  - Darstellung für Desktop und Mobil  
- **Testbuchungen**  
  - mindestens 5 fiktive Buchungen erfolgreich getestet  
- **Versionskontrolle**  
  - Branches geprüft  
  - Merge-Konflikte sauber behoben  
  - Commits nachvollziehbar, z.B.:  
    - `feat: integrate Firebase authentication`  
    - `Zwischenspeicherung vor Rebase`  
    - `pls work`  
- **Quellcode**  
  - nachvollziehbare Struktur  
  - Kommentare vorhanden  
  - keine sicherheitsrelevanten Schwachstellen bei Dummy-Daten

---

## Abweichungen

- das ursprünglich geplante Spring Boot Backend konnte wegen Gradle-Problemen nicht lauffähig gemacht werden  
- Firebase wurde daher als Fallback-Lösung genutzt  
- keine echte Kreditkarten-Zahlungsabwicklung → nur Simulation

---

## Feedback

- **Lehrpersonen und Coaches**  
  - positiv über die Eigeninitiative beim Umstieg auf Firebase  
  - Design als professionell und nutzerfreundlich beurteilt  
- **Selbst-Feedback**  
  - sehr gutes Teamwork  
  - schnelle Problemlösungen durch agile Kommunikation

---

## Tests im Detail

| Testfall                            | Ergebnis        |
|-------------------------------------|-----------------|
| Login mit Firebase                  | erfolgreich     |
| Registrierung neuer User            | erfolgreich     |
| Buchung eines Hin- und Rückflugs    | erfolgreich     |
| Sitzplatzauswahl                    | erfolgreich     |
| Zahlungssimulation                  | erfolgreich     |
| Datenabruf (Bookings Overview)      | erfolgreich     |
| Responsives Layout auf Mobil        | erfolgreich     |

---

## Lessons Learned im Kontrollieren

- Frontend und Backend müssen **frühzeitig** integriert werden  
- Tests sollten nach jedem Feature-Merge erfolgen  
- bei komplexen Setups (Spring Boot) sofort Build-Probleme abfangen  
- sauber dokumentierte Branches helfen bei späteren Kontrollen  
- besseres Monitoring für Versionen von Java/Gradle notwendig

---

## Abschlusskontrolle

✅ alle User Stories wurden funktional abgebildet  
✅ Sitzplatzauswahl, Buchung, Zahlungssimulation getestet  
✅ UI entspricht dem Figma-Prototyp  
✅ Endpräsentation vorbereitet  
✅ IPERKA-Dokumentation vollständig

---

# 🏁 A – Auswerten

## Endprodukt


**Finales Design**

![Screenshot 2025-06-27 111753](https://github.com/user-attachments/assets/d39e2476-14e5-4a75-a4c6-c512844a2272)
![Screenshot 2025-06-27 111830](https://github.com/user-attachments/assets/dc1b265b-7d49-4f1c-ac69-3ad619c3ef50)
![Screenshot 2025-06-27 111844](https://github.com/user-attachments/assets/5a519064-c76e-4f7f-8fcc-022b4afe36d6)
![Screenshot 2025-06-27 111938](https://github.com/user-attachments/assets/b9c4ec23-e834-4871-a277-940701109524)
![Screenshot 2025-06-27 111947](https://github.com/user-attachments/assets/5c826c1f-d444-4fe8-ab67-74adbfd96bb8)
![Screenshot 2025-06-27 112001](https://github.com/user-attachments/assets/71d6dd95-bac4-412a-9fdf-c3c1f261eb05)
![Screenshot 2025-06-27 112030](https://github.com/user-attachments/assets/d4b33172-8da0-42fb-a29a-4100c9f152e4)
![Screenshot 2025-06-27 124738](https://github.com/user-attachments/assets/0ba1c8d3-1778-43aa-9510-85d39e19f0c0)
![Screenshot 2025-06-27 124716](https://github.com/user-attachments/assets/99c32564-8465-4838-9656-f8061fbc237b)


## Zielerreichung

Das Projektziel wurde grundsätzlich erreicht:  
- Eine lauffähige Webapplikation zur Buchung von Business-Flügen wurde erstellt  
- Sitzplatzauswahl, Zahlungssimulation und Buchungsübersicht sind funktionsfähig  
- Frontend vollständig umgesetzt und ansprechend gestaltet  
- Backend konzeptionell sauber, jedoch durch technische Probleme nicht lauffähig  
- Notfalllösung mit Firebase ermöglicht trotzdem eine vollständige Endpräsentation  

---

## Projektergebnis im Vergleich zum Plan

| Geplant                          | Tatsächlich umgesetzt                         |
|----------------------------------|-----------------------------------------------|
| Spring Boot Backend live         | Backend vorbereitet, lokal aber nicht stabil  |
| React Frontend mit REST          | umgesetzt, an Firebase angebunden             |
| MySQL                            | durch Firebase ersetzt                        |
| 5 Testbuchungen                  | mindestens 5 durchgeführt                     |
| Präsentation am 27.06.2025       | wird pünktlich erfolgen                       |

---

## Highlights

- sehr gutes Zusammenspiel im Zweierteam  
- modernes, responsives UI (inspiriert von Skyscanner)  
- eigenständiges Problemlösen durch Wechsel zu Firebase  
- Dokumentation sauber, nachvollziehbar und professionell im Wiki gepflegt  
- hoher Lerneffekt im Bereich Frontend/Backend-Architektur  

---

## Verbesserungsmöglichkeiten

- technisches Grundsetup (Java/Gradle) direkt am ersten Tag testen  
- noch frühere End-to-End-Verbindung zwischen Frontend und Backend  
- automatische Tests (Jest, Cypress) könnten in einem Folgeprojekt integriert werden  
- Risikoanalyse gleich zu Beginn verschärfen  
- bei Zeitknappheit weniger Features einplanen, dafür stabiler liefern

---

## Lessons Learned

- Frontend und Backend müssen **sofort** integriert werden  
- Backend-Setups (Gradle, Java) können sehr fehleranfällig sein  
- Kommunikation im Discord hat sich extrem bewährt  
- Pair Programming hat technische Blockaden schnell gelöst  
- Mockups in Figma vorab erleichtern die Entwicklung erheblich  
- ChatGPT als Copilot spart Zeit und hilft beim Debugging

---

## Fazit

Wir haben trotz schwieriger Backend-Probleme ein **vollständig funktionales** und benutzerfreundliches Frontend samt Datenbank-Fallback erfolgreich präsentiert. Das Team hat alle IPERKA-Phasen sauber dokumentiert, reflektiert und im Github-Wiki bereitgestellt. Somit sind wir überzeugt, dass das Projekt praxisnah, innovativ und qualitativ hochwertig umgesetzt wurde.

---







