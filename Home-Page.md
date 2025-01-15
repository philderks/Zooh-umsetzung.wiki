# Home Page Beschreibung

***

## Übersicht

Die **Home Page** der Zoo-Anwendung zeigt eine interaktive und benutzerfreundliche Oberfläche mit Inhalten zu Veranstaltungen und anderen Informationen über den Zoo. Der Inhalt der Seite ist klar strukturiert, mit einem Seitenmenü (Sidebar), der auf der linken Seite mit einem Linksklick auf die zooh Logo erscheint, und einem Hauptinhalt auf der rechten Seite.

---

![image](https://github.com/user-attachments/assets/575a1bd2-771f-4b56-970a-dcd93193a1b3)

***

## **Seitenaufbau**

### **1. Kopfzeile (Header)**

- **Logo-Bereich:** Enthält das Zoo-Logo, das interaktiv ist und zum Ein-/Ausblenden der Sidebar verwendet wird. 
- **Logout-Button:** Rechts oben befindet sich ein Logout-Button, um sich von der Anwendung abzumelden.

### **2. Seitenleiste (Sidebar)**

- Die Sidebar wird auf der linken Seite angezeigt und bietet Zugriff auf verschiedene Seiten im Zoo-Webapplikation:
  - **General:** Home Page, wo sich der User aktuell befindet
  - **Zoo Map:** Karte des Zoos
  - **Tickets:** Übersicht über Ticketoptionen
  - **Fotospots:** Informationen zu besonderen Fotospots im Zoo
  - **Waiting Time Tracking:** Anzeige der Wartezeiten bei Attraktionen
  - **Food and Drinks:** Übersicht der Restaurants und Snackstände im Zoo
- **Branding:** Im unteren Bereich der Sidebar befindet sich das BBW-Logo (Berufsbildungsschule Winterthur).

### **3. Hauptinhalt (Content Area)**

- **Titelbereich:** Im Hauptinhalt wird als Begrüssung ein grosser Titel ("Erkunde die Tierwelt") angezeigt.
- **Bildbanner:** Grosse Bilder mit Tieren vermittelt einen einladenden Eindruck.
- **Event-Sektion:** Unterhalb des Banners werden Veranstaltungen im Zoo angezeigt:
  - **Night Safari**
  - **Lewa Savanne**
  - **Australien**
  - **Affen Fütterung**

---

## **Funktionsweise**
![image](https://github.com/user-attachments/assets/bc62ce6c-9556-4de8-980f-d9a9c3c194d0)

### **Sidebar ein-/ausblenden**

- Wenn auf das Zoo-Logo in der Kopfzeile geklickt wird, wird die Sidebar ein- oder ausgeblendet.
- Der Hauptinhalt passt sich dynamisch an und verschiebt sich zur Seite, wenn die Sidebar sichtbar ist.

---

## **Design-Highlights**

- **Farbschema:** Das Layout verwendet ein modernes, kontrastreiches Farbschema aus Grau- und Weisstönen.
- **Responsivität:** Das Layout passt sich automatisch an verschiedene Bildschirmgrösse an und bleibt benutzerfreundlich.

---

## **Technische Hinweise**

- **React-Komponenten:** Die Struktur basiert auf einer Komposition aus React-Komponenten (`Header`, `Sidebar`, `Content`).
- **State-Management:** Der Zustand der Sidebar wird mithilfe von React State gesteuert, um eine dynamische Anpassung des Layouts zu ermöglichen.
- **Flexbox-Layout:** Das Seitenlayout verwendet Flexbox für die Anordnung der Sidebar und des Inhaltsbereichs, sodass sich der Inhalt verschiebt, wenn die Sidebar eingeblendet wird.

---

## **Zukünftige Verbesserungen**

- Integration von Animationen für ein flüssigeres Ein-/Ausblenden der Sidebar.
- Erweiterung der Event-Übersicht mit zusätzlichen Informationen und Aktionen wie „Jetzt teilnehmen“ oder „Tickets buchen“.
- Authentifikation hinzufügen, damit User Möglichkeit hat, sich mit eigenen Daten an- bzw. abzumelden.  