# Zoo Map Page Beschreibung

***

## Übersicht

Die **Zoo Map Page** bietet eine statische Übersicht über den gesamten Zoo mit einer detaillierten Karte. Nutzer können anhand der Karte verschiedene Attraktionen, Tiergehege und Einrichtungen des Zoos schnell lokalisieren und erkunden.

---
![image](https://github.com/user-attachments/assets/e8320f95-0e79-49d8-9ef1-4782c8819278)

---

## **Seitenaufbau**

### **1. Kopfzeile (Header)**

- **Logo-Bereich:** Enthält das Zoo-Logo, das interaktiv ist und zum Ein-/Ausblenden der Sidebar verwendet wird.
- **Logout-Button:** Rechts oben befindet sich ein Logout-Button, um sich von der Anwendung abzumelden.

### **2. Seitenleiste (Sidebar)**

- Die Sidebar wird auf der linken Seite angezeigt und bietet Zugriff auf verschiedene Seiten im Zoo-Webapplikation:
  - **General:** Home Page, allgemeine Informationen über den Zoo
  - **Zoo Map:** Karte des Zoos, aktuell User befindet sich hier
  - **Tickets:** Übersicht über Ticketoptionen
  - **Fotospots:** Informationen zu besonderen Fotospots im Zoo
  - **Waiting Time Tracking:** Anzeige der Wartezeiten bei Attraktionen
  - **Food and Drinks:** Übersicht der Restaurants und Snackstände im Zoo
- **Branding:** Im unteren Bereich der Sidebar befindet sich das BBW-Logo (Berufsbildungsschule Winterthur).

### **3. Hauptinhalt (Content Area)**

- **Titelbereich:** Im Hauptinhalt wird der Titel "Zoo Map" angezeigt.
- **Statische Karte:** Die detaillierte Zoo-Karte ist zentriert dargestellt und zeigt:
  - Tiergehege und Attraktionen mit entsprechenden Symbolen.
  - Wichtige Standorte wie **Toiletten**, **Restaurants**, **Ausgänge** und **Parkplätze**.
  - Bereiche wie die **Lewa Savanne**, das **Panthera-Gehege** und der **Affenbereich**.
  - Orientierungspunkte wie das **Elefantenhaus**, **Spielplätze** und **Notfallstationen**.

Die Karte ist visuell klar strukturiert, sodass sich Besucher leicht zurechtfinden können.

---

## **Funktionsweise**

- Die Karte bietet eine Übersicht über alle Zoo-Bereiche und wichtige Einrichtungen.
- Der Hauptinhalt passt sich automatisch an, wenn die Sidebar ein- oder ausgeblendet wird.

---

## **Design-Highlights**

- **Farbschema:** Die Karte nutzt ein angenehmes Farbschema mit Kontrasten zur besseren Erkennung der einzelnen Bereiche.
- **Icons:** Verschiedene Symbole auf der Karte helfen beim schnellen Identifizieren von Gehegen, Attraktionen und Einrichtungen.
- **Responsives Design:** Die Karte passt sich an verschiedene Bildschirmgrößen an, bleibt jedoch immer gut lesbar.

---

## **Technische Hinweise**

- **State-Management:** Der Zustand der Sidebar wird durch React State gesteuert.
- **Flexbox-Layout:** Das Layout der Seite nutzt Flexbox, um die Sidebar und den Kartenbereich dynamisch nebeneinander anzuordnen.

---
