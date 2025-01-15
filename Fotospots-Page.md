# Fotospots Page Beschreibung

***

## **Übersicht**

Die **Fotospots-Page** enthält interaktive, einklappbare Kategorien mit hilfreichen Tipps zur Fotografie im Zoo. Besucher können durch Anklicken eines Themas den dazugehörigen Text ein- und ausklappen, um die Übersichtlichkeit zu bewahren. 

***
![image](https://github.com/user-attachments/assets/dcdc6daa-7be8-4412-bbb5-9d06775779ba)
***

## **Seitenaufbau**

### **1. Seitenüberschrift**

- Der Titel **"Tipps zum Fotografieren"** wird groß und zentral dargestellt und erklärt den Zweck der Seite.

### **2. Interaktive Kategorien der Fotografie-Tipps**

Die Seite ist in verschiedene Themen unterteilt. Durch einen Linksklick auf den jeweiligen Abschnitt kann der zugehörige Inhalt angezeigt oder versteckt werden. Folgende Themen stehen zur Verfügung:

1. **Generelle Hinweise** 
   - Enthält allgemeine Tipps zur Fotografie im Zoo, z. B. Fütterungszeiten für gute Motive, die richtige Schärfeeinstellung und Kompositionstipps.

2. **Bei Gegenlicht** 
   - Tipps zum Umgang mit starkem Gegenlicht, z. B. der Einsatz von Reflektoren oder der HDR-Modus.

3. **Durch Glasscheiben** 
   - Hinweise, wie man Reflexionen beim Fotografieren durch Glas vermeiden kann.

4. **Durch Aquariumglasscheiben** 
   - Spezielle Hinweise für Aquarienaufnahmen, z. B. die Anpassung des Weißabgleichs und Vermeidung von Blitzlicht.

5. **Bei starkem Hell-/Dunkel-Kontrast** 
   - Tipps zur Nutzung des Belichtungsausgleichs und des Histogramms, um starke Kontraste auszugleichen.

6. **Bei schwachem Licht** 
   - Empfehlungen für den Einsatz eines Stativs und hohe ISO-Werte bei schwacher Beleuchtung.

7. **Im Nahbereich (Makro)** 
   - Hinweise zur Verwendung des Makromodus und zur manuellen Fokussierung bei Nahaufnahmen.

8. **Durch Gitter** 
   - Tipps, wie man ein Gitter "verschwinden" lässt, indem man es im Unschärfebereich ausblendet.

9. **Schnell bewegte Objekte** 
   - Hinweise zur Verwendung kurzer Belichtungszeiten und des Serienbildmodus für schnelle Bewegungen.

***
![image](https://github.com/user-attachments/assets/7491b1ba-b79c-46a5-add3-281ba4529ba6)
***

## **Interaktivität und Animation**

- **Einklappen/Ausklappen:** Jeder Abschnitt kann per Klick geöffnet oder geschlossen werden.
- **Animation:** Das Ein- und Ausblenden der Inhalte erfolgt mit einer sanften Animation, um das Nutzererlebnis zu verbessern.
- **State-Management:** Die Sichtbarkeit der Abschnitte wird über React-States gesteuert.

---

## **Bildbereich**

- Rechts neben den Fototipps befindet sich ein Bild (hier: ein Grüner Baumpython), das den Inhalt visuell ergänzt.
- Das Bild bleibt an einer festen Position und verschiebt sich nicht, wenn Inhalte ausgeklappt werden.

---

## **Design-Highlights**

- **Interaktives Layout:** Zweispaltiges Layout mit einem Textbereich links und einem Bildbereich rechts.
- **Responsivität:** Das Design passt sich verschiedenen Bildschirmgrößen an, sodass die Tipps und Bilder auch auf mobilen Geräten gut lesbar sind.
- **Typografie:** Klare Überschriften und strukturierte Listen verbessern die Lesbarkeit.

---

## **Technische Details**

- **React-Komponenten:** Jeder Abschnitt der Fototipps ist eine React-Komponente mit einem eigenen State für die Sichtbarkeit.
- **CSS-Transitions:** Für das Ein- und Ausblenden der Inhalte werden CSS-Übergänge genutzt.
- **Flexbox-Layout:** Das Layout basiert auf Flexbox, um die Texte und das Bild nebeneinander anzuordnen.

---

## **Mögliche Verbesserungen**

- **Icons hinzufügen:** Pfeile oder Symbole neben den Kategorien, um anzuzeigen, ob ein Abschnitt geöffnet oder geschlossen ist.
- **Suchfunktion:** Eine Möglichkeit zur schnellen Suche nach bestimmten Tipps.
- **Weitere Beispiele:** Bilder für jede Kategorie, um die Tipps zu veranschaulichen.
