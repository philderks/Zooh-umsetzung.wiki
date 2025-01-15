# Tickets Page Beschreibung

***

## Übersicht

Die **Tickets Page** zeigt eine detaillierte Auflistung der Eintrittspreise für den Zoo. Die Preise sind in verschiedene Kategorien unterteilt, abhängig von der Saison (Hauptsaison oder Nebensaison)  und weiteren Kriterien (wie z.B. dem Alter der Besucher). Zudem bietet die Seite eine Möglichkeit, Tickets direkt online zu kaufen.

---
![image](https://github.com/user-attachments/assets/4b0eaa23-fa57-40de-8ae5-c3aa8b7f9a32)
---

## **Seitenaufbau**

### **1. Kopfzeile (Header)**

- **Logo-Bereich:** Enthält das Zoo-Logo, das interaktiv ist und zum Ein-/Ausblenden der Sidebar verwendet wird.
- **Logout-Button:** Rechts oben befindet sich ein Logout-Button, um sich von der Anwendung abzumelden.

### **2. Seitenleiste (Sidebar)**

Die Sidebar bietet verschiedene Navigationslinks:
- Die Sidebar wird auf der linken Seite angezeigt und bietet Zugriff auf verschiedene Seiten im Zoo-Webapplikation:
  - **General:** Home Page, allgemeine Informationen über den Zoo
  - **Zoo Map:** Karte des Zoos, aktuell User befindet sich hier
  - **Tickets:** Übersicht über Ticketoptionen
  - **Fotospots:** Informationen zu besonderen Fotospots im Zoo
  - **Waiting Time Tracking:** Anzeige der Wartezeiten bei Attraktionen
  - **Food and Drinks:** Übersicht der Restaurants und Snackstände im Zoo
- **Branding:** Im unteren Bereich der Sidebar befindet sich das BBW-Logo (Berufsbildungsschule Winterthur).

## **3. Hauptinhalt (Content Area)**

### **Ticketübersicht: Hauptsaison (März – Oktober)**

Die Hauptsaison umfasst die Monate März bis Oktober. Die Preise sind wie folgt:
| **Kategorie**                           | **Online/Zookasse** | 
|-----------------------------------------|--------------------|
| Erwachsene (ab 21 Jahren)               | CHF 29.- / CHF 30.- |
| Jugendliche (16–20 Jahre)                | CHF 24.- / CHF 25.- |
| Kinder (6–15 Jahre)                      | CHF 15.- / CHF 16.- |
| Kinder unter 6 Jahren                    | gratis              |
| IV-Bezüger mit gültigem Ausweis          | online nicht erhältlich / CHF 16.- |
| Familientageskarte (Lebenspartner mit eigenen Kindern 6–15 Jahre) | CHF 78.- / CHF 80.- |
| Sunset-Ticket (ab 90 Minuten vor Zooschließung) | 40% Rabatt auf nicht rabattierte Einzeleintritte |
### **Ticketübersicht: Nebensaison (November – Februar)**

Die Nebensaison umfasst die Monate November bis Februar. Die Preise sind wie folgt:
| **Kategorie**                           | **Online/Zookasse** |
|-----------------------------------------|--------------------|
| Erwachsene (ab 21 Jahren)               | CHF 27.- / CHF 28.- |
| Jugendliche (16–20 Jahre)                | CHF 22.- / CHF 23.- |
| Kinder (6–15 Jahre)                      | CHF 14.- / CHF 15.- |
| Kinder unter 6 Jahren                    | gratis              |
| IV-Bezüger mit gültigem Ausweis          | online nicht erhältlich / CHF 15.- |
| Familientageskarte (Lebenspartner mit eigenen Kindern 6–15 Jahre) | CHF 74.- / CHF 76.- |
| Sunset-Ticket (ab 90 Minuten vor Zooschließung) | 40% Rabatt auf nicht rabattierte Einzeleintritte |

---

## **Funktionsweise**

- **Saisonabhängige Preise:** Die Seite zeigt Preise getrennt nach Hauptsaison und Nebensaison.
- **Ticketkauf:** Es gibt einen Einkaufswagen-Button (🛒) in jeder Zeile, über den Nutzer direkt Tickets kaufen können.
- **IV-Rabatt:** Für IV-Bezüger sind spezielle Preise verfügbar.
- **Familienticket:** Für Familien gibt es ermäßigte Preise.
- **Sunset-Ticket:** Für Besuche kurz vor Schließung gibt es ein rabattiertes Ticket.
- **Trennung von Alter:** Die Preise variieren sich je nach Alter des Besuchers.

---

## **Design-Highlights**

- **Tabellenlayout:** Übersichtlich angeordnete Kategorien in zwei Spalten für Haupt- und Nebensaison.
- **Responsivität:** Die Seite passt sich verschiedenen Bildschirmgrößen an.
- **Icons:** Der Einkaufswagen-Button erleichtert den Zugang zum Ticketkauf.

---

## **Technische Hinweise**

- **React-Komponenten:** Die Seite nutzt React-Komponenten zur Darstellung der Tabellen.
- **Flexbox-Layout:** Flexbox wird verwendet, um die Spalten der Ticketübersicht nebeneinander anzuordnen.

---

## **Zukünftige Verbesserungen**

- Möglichkeit zur Auswahl von Mehrfach-Tickets direkt in der Tabelle.
- Kauf des Tickets ermöglichen.
