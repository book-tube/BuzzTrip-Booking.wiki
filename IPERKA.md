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

### Visualisierung (optional)

```mermaid
graph TD
  User[Geschäftsreisender]
  Frontend[React Frontend]
  Backend[Spring Boot Backend]
  DB[(MySQL)]
  User --> Frontend
  Frontend --> Backend
  Backend --> DB
