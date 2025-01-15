# Wartezeiten Page Beschreibung

***

## **Übersicht**

Die **Wartezeiten-Page** bietet eine Übersicht der aktuellen Besucherzahlen an verschiedenen Attraktionen im Zoo. Sie zeigt an, wie viele Personen sich derzeit an den jeweiligen Orten befinden und ermöglicht den Nutzern, sich selbst über den Button **„Bin dabei!“** zu registrieren.

***
![image](https://github.com/user-attachments/assets/128bec88-224e-4037-9096-8d3e8a717cf5)
***
## **Seitenaufbau**

### **1. Überschrift**

- Oben auf der Seite befindet sich der Titel **„Wartezeiten“**, der klar den Zweck der Seite beschreibt.

### **2. Attraktionenliste**

- Die Seite enthält eine Liste mit verschiedenen Attraktionen des Zoos:
  - **Panterra** – **Frei** (keine registrierten Personen)
  - **Affen Welt** – **1 registrierte Person**
  - **Terrarium** – **3 registrierte Personen**
  - **Savanne** – **15 registrierte Personen**
  - **Elefantenpark** – **25 registrierte Personen**
  - **Zoolino** – **30 registrierte Personen**
  - **Afrika** – **45 registrierte Personen**

### **3. Buttons „Bin dabei!“**

- Neben jeder Attraktion befindet sich ein Button **„Bin dabei!“**:
  - Durch Klicken auf diesen Button kann sich der Nutzer zur Warteliste hinzufügen.
  - Die Anzahl der registrierten Personen wird automatisch aktualisiert.

---

## **Design-Highlights**

- **Karten-Layout:** Die einzelnen Attraktionen sind in separate Boxen unterteilt, um eine klare Übersicht zu bieten.
- **Farbgestaltung:** Ein neutrales Farbschema mit klaren Kontrasten sorgt für eine gute Lesbarkeit.
- **Button-Hervorhebung:** Der **„Bin dabei!“**-Button ist prominent gestaltet und gut sichtbar.

---

## **Technische Details**

- **Dynamische Daten:** Die Anzahl der registrierten Personen wird dynamisch aktualisiert.
- **State-Management:** Die Registrierung wird über einen React-State gesteuert, sodass Änderungen in Echtzeit sichtbar sind.
- **Responsives Design:** Das Layout passt sich verschiedenen Bildschirmgrößen an und bleibt auch auf mobilen Geräten benutzerfreundlich.

---

## **Mögliche Verbesserungen**

- Hinzufügen einer Anzeige der geschätzten Wartezeit.
- Implementierung einer Echtzeit-Aktualisierung der Besucherzahlen ohne manuelles Neuladen.
- Einführung eines Indikators (z. B. grün/gelb/rot), um auf stark frequentierte Attraktionen aufmerksam zu machen.
- Option, eine Benachrichtigung zu aktivieren, wenn eine Attraktion frei wird.
