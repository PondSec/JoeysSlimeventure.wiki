
# Joey's Slimeventure Wiki

Willkommen im *Joey's Slimeventure* Wiki! Hier findest du alles, was du über die Mechaniken, Gegner, Gegenstände und Welten deines Spiels wissen musst. Diese Seiten sind eine wertvolle Ressource für Spieler, die tiefer in die Abenteuer von Joey eintauchen möchten.

---

## Inhaltsverzeichnis
1. [Spielanleitung](#spielanleitung)
2. [Charaktere](#charaktere)
3. [Gegner und Kreaturen](#gegner-und-kreaturen)
4. [Gegenstände & Upgrades](#gegenstände--upgrades)
5. [Welten und Level](#welten-und-level)
6. [Tipps & Tricks](#tipps--tricks)

---

## 1. Spielanleitung
Hier erfährst du, wie du *Joey's Slimeventure* spielst.

### Steuerung
- **Bewegung**: W, A, S, D oder Pfeiltasten
- **Angriff**: Linke Maustaste
- **Sprung**: Leertaste
- **Leuchten an/aus**: F
- **Inventar öffnen**: I (noch nicht vorhanden)
- **Pause-Menü**: Esc

### Ziel des Spiels
In *Joey's Slimeventure* übernimmst du die Rolle von Joey, einem mutigen Abenteurer, der das Königreich von einer Schleim-Invasion befreien muss. Besiege Feinde, sammle mächtige Artefakte und erkunde gefährliche Welten!

### Spielmodi
- **Abenteuer-Modus**: Erkunde verschiedene Level, besiege Feinde und löse Rätsel.
- **Überlebens-Modus**: Kämpfe gegen endlose Wellen von Slimes und halte so lange wie möglich durch.
- **Herausforderungs-Modus**: Schließe besondere Missionen mit einzigartigen Regeln ab.

---

## 2. Charaktere

### Joey
- **Beschreibung**: Joey ist der Hauptcharakter und ein talentierter Abenteurer mit einer Vielzahl von Fähigkeiten.
- **Fähigkeiten**: 
  - Nahkampfangriff
  - Spezialangriff (aufgeladen durch das Sammeln von Energie)
  - Heilung (erfordert Sammeln von Heiltränken)

---

## 3. Gegner und Kreaturen

### Slimes
- **Beschreibung**: Die Hauptgegner im Spiel, die in verschiedenen Varianten auftreten (z.B. Feuer-Slime, Eis-Slime).
- **Verhalten**: Greifen in Gruppen an und können spezielle Fähigkeiten haben, abhängig von ihrem Typ.

### Entity Bat
- **Beschreibung**: Eine fliegende Kreatur, die den Spieler erkennt und angreift.
- **Code-Details**:
  ```gdscript
  extends CharacterBody2D
  const SPEED = 140.0
  # Weitere Details findest du im Abschnitt zum "Entity Bat" in diesem Wiki
  ```

- **Mechaniken**:
  - Patrouilliert die Umgebung und greift an, wenn sie den Spieler entdeckt.
  - Hat eine Gesundheitsanzeige und kann Schaden nehmen.

---

## 4. Gegenstände & Upgrades

### Heiltränke
- **Effekt**: Stellt Joeys Gesundheit wieder her. Kann in Truhen oder nach dem Besiegen von Feinden gefunden werden.

### Waffen-Upgrades
- **Beschreibung**: Erhöhen Joeys Angriffsstärke oder fügen spezielle Effekte hinzu, z.B. Feuer- oder Giftschaden.

### Rüstungen
- **Funktion**: Erhöhen den Verteidigungswert von Joey und reduzieren den erlittenen Schaden.

---

## 5. Welten und Level

### Das Slime-Königreich
- **Beschreibung**: Das Hauptgebiet des Spiels, voller herausfordernder Gegner und versteckter Schätze.
- **Level-Design**: Enthält Hindernisse, Plattform-Rätsel und geheime Bereiche.

### Der Verzauberte Wald
- **Feinde**: Besondere Gegner wie riesige Spinnen und verfluchte Bäume.
- **Umgebungsgefahren**: Giftige Sümpfe und stachelige Pflanzen.

---


