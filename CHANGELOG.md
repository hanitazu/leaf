# Update-Log

## 1.1.10

### Geändert
- **YouTube-Werbung wird wieder sofort übersprungen**: stumm und unsichtbar ans Ende gespult, „Überspringen“ mit echtem Klick.
  Geprüft mit 3 Videos: alle Werbungen nach 0,4–0,7 s weg, danach Video mit Ton und normalem Tempo.
  YouTube kann das erkennen und die Wiedergabe sperren. Dagegen setzt Leaf die YouTube-Daten jeden Tag zurück (seit 1.1.9).

## 1.1.9

### Neu
- **Täglicher YouTube-Reset gegen die Werbeblocker-Sperre.** Beim ersten Start jeden Tag löscht Leaf die YouTube-Cookies und gespeicherten YouTube-Daten, bevor YouTube lädt. Du bleibst angemeldet; Cookie-Banner-Entscheidung und Einstellungen bleiben erhalten.
  Läuft Leaf über Nacht, passiert das, sobald gerade kein YouTube-Tab offen ist. So wird nichts unterbrochen.
  Das ist derselbe Schritt, der die Sperre bisher von Hand aufgehoben hat.
  Geprüft: Reset in 0,2 s, danach lädt das Video, Werbung wird übersprungen und das Video läuft mit Ton. Beim zweiten Start am selben Tag passiert kein Reset.

## 1.1.8

### Geändert
- **YouTube: sicheres Überspringen statt sofort.** Das sofortige Vorspulen (1.1.4, 1.1.5, 1.1.7) erkennt YouTube und sperrt dann das **Konto**. Der automatische Reset aus 1.1.7 hilft dagegen nicht: Google meldet einen sofort wieder an. Deshalb ist er entfernt.
  Werbung läuft jetzt stumm und unsichtbar, und „Überspringen“ wird nach etwa 5 s mit echtem Klick gedrückt. Werbung ohne diesen Button läuft stumm bis zum Ende.
  Geprüft mit 3 Videos: alle nach 5–10 s übersprungen, danach Video mit Ton.

## 1.1.7

### Neu
- **YouTube-Werbung wird wieder sofort übersprungen**: stumm und unsichtbar vorgespult, „Überspringen“ wird mit echtem Klick gedrückt. Im Test nach ca. 0,5 s weg.
- **Automatische Hilfe gegen die YouTube-Sperre** („Werbeblocker verstoßen …“): Sobald die Sperrseite erscheint, löscht Leaf die Geräte-Kennung und gespeicherten Daten von YouTube und lädt das Video neu.
  Du bleibst dabei angemeldet; Cookie-Banner-Entscheidung und Einstellungen (Design, Lautstärke) bleiben erhalten. Höchstens alle 10 Minuten, damit nichts in einer Schleife hängt.
  Geprüft mit einer nachgestellten Sperre: Daten zurückgesetzt, Video neu geladen, Werbung übersprungen, Video lief mit Ton.

## 1.1.6

### Behoben
- **YouTube sperrte die Wiedergabe wieder** – das sofortige Vorspulen aus 1.1.4/1.1.5 erkennt YouTube. Leaf spult Werbung jetzt nicht mehr vor:
  Sie läuft **stumm und unsichtbar**, und sobald „Überspringen“ erscheint (meist nach ~5 s), drückt Leaf ihn mit einem echten Mausklick. Werbung ohne Überspringen-Button läuft stumm bis zum Ende (meist 15–20 s).
  Geprüft mit 3 Videos: zweimal nach 5–10 s übersprungen, einmal stumm bis zum Ende, danach Video mit Ton.

## 1.1.5

### Verbessert
- **YouTube-Werbung wird in Sekundenbruchteilen übersprungen** – zusätzlich zum Vorspulen drückt Leaf den „Überspringen“-Button mit einem echten Mausklick, sobald er auftaucht.
  Geprüft mit 5 Videos: alle 5 Werbungen nach 0,2–0,7 s weg, danach lief das Video mit Ton und normaler Geschwindigkeit.

### Hinweis
YouTube kann sofortiges Überspringen erkennen und dann die Wiedergabe sperren („Werbeblocker verstoßen …“). Eine Methode, die das sicher verhindert, gibt es nicht.

## 1.1.4

### Verbessert
- **YouTube-Werbung wird sofort übersprungen**: Leaf reagiert in dem Moment, in dem ein Werbe-Clip lädt, nicht erst beim nächsten Prüftakt. Das Werbebild ist ausgeblendet und stumm, solange der Clip vorgespult wird.
  Geprüft mit 5 Videos: Bei 4 kam Werbung und wurde übersprungen, keine Sperre. Das Video lief danach mit Ton und normaler Geschwindigkeit.

### Behoben
- **Adresse blieb bei YouTube auf `youtube.com/`**, wenn man ein Video öffnete (YouTube lädt die Seite dabei nicht neu). Adressleiste, gespeicherte Tabs und Verlauf zeigen jetzt das richtige Video.

## 1.1.3

### Behoben
- **YouTube sperrte Videos** („Werbeblocker verstoßen gegen die YouTube-Nutzungsbedingungen“). YouTube merkte, dass Werbe-Anfragen geblockt bzw. Werbedaten entfernt wurden.
  Jetzt blockt Leaf auf YouTube nichts mehr. Werbung wird stattdessen sofort stumm vorgespult und übersprungen, du siehst sie nur einen Augenblick.
  Geprüft mit 5 beliebten Videos: Bei allen kam Werbung, alle wurden übersprungen (ca. 0,3 s sichtbar), keine Sperre. Das Video lief danach mit Ton und normaler Geschwindigkeit.
- Nach übersprungener Werbung blieb das Video manchmal stumm oder lief zu schnell. Ton und Tempo werden jetzt zurückgesetzt.
- Werbeblocker auf allen anderen Seiten (inkl. SoundCloud) unverändert.

### Installation
- `install.ps1 -AllUsers` (als Administrator) registriert Leaf systemweit. Auf manchen Windows-Versionen taucht Leaf erst dann unter „Standard-Apps“ auf.

## 1.1.2

### Schneller
- **Neue Tabs öffnen schneller** – Leaf hält im Leerlauf einen unsichtbaren, fertig vorbereiteten Tab bereit. Ein neuer Tab oder ein Tab aus der letzten Sitzung muss dadurch nicht erst erzeugt werden.
  Gemessen (Link öffnen bis Seite geladen, je 4×): **599 ms statt 641 ms** im Median, alle Werte mit Reserve-Tab schneller als alle ohne. Kostet ca. 15–20 MB RAM.

### Geprüft
- **YouTube-Werbung, live:** drei beliebte Musikvideos (Despacito, Shape of You, Bohemian Rhapsody) – ohne Blocker lief bei allen dreien Werbung, **mit Blocker bei keinem**, und die Videos spielten normal.
- **Belastungstest gegen Abstürze:** 2 000 zufällige Aktionen in 2½ Minuten (Tabs öffnen, schließen, wechseln, verschieben, navigieren, zoomen …), dabei rund 580 Tabs erzeugt und wieder zerstört – kein Absturz, kein Hänger, sauber beendet.

### Für Entwickler
Testhilfen (nur mit `LEAF_DEBUG=1`): eigenes Profil `LEAF_PROFILE`, Belastungstest `LEAF_STRESS=<Anzahl>`, Ereignis-Log mit Zeitstempeln in `debug.log`.

## 1.1.1

### Behoben
- **Login-Popups blieben nach dem Schließen von Leaf offen** und hielten die Web-Engine im Hintergrund am Laufen – sie werden jetzt mit Leaf geschlossen.
- **Steam-/App-Links ersetzten die Seite durch die Fehlerseite** (z. B. „Server beitreten“ auf xplay.gg) – die Seite bleibt jetzt stehen, Steam startet.
- **Geblockte Werbe-Skripte** (Google Ads, AdSense, Analytics, Tag Manager) werden durch harmlose Attrappen ersetzt statt mit einem Fehler abgebrochen – so warten Seiten nicht auf Timeouts und Links mit Tracking funktionieren weiter.
- Seiten ohne normale Adresse (z. B. `data:`) wurden fälschlich als leerer Tab behandelt.

### Korrektur zu 1.1.0
Die Aussage „Seiten laden schneller“ war zu optimistisch: Nachgemessen (Spiegel, Chip, GitHub, Wikipedia, je dreimal mit leerem Cache) laden einzelne Seiten **nicht messbar schneller** als vorher. Spürbar schneller ist der Alltag trotzdem, weil Tabs beim Zurückwechseln nicht mehr neu laden.

### Geprüft
- YouTube läuft im Hintergrund-Tab weiter (35 s beobachtet, echtes YouTube-Video)
- YouTube-Werbedaten werden auf echten YouTube-Seiten entfernt
- Login-Popup → eigenes Fenster, `target=_blank` → Tab, ungefragtes Popup → geblockt
- `steam://connect/…` wird an Steam übergeben, die Seite bleibt stehen
- Absturz der Web-Engine → Leaf startet sich mit allen Tabs neu

## 1.1.0

### Neu
- **Seitengröße-Regler** oben rechts – Doppelklick setzt auf 100 %, Mausrad funktioniert auch. Wird pro Website gemerkt (wie Strg+Mausrad).
- **Tabs in der Farbe der Website** – YouTube rot, SoundCloud orange usw., statt immer grün.
- **Popup-Fenster** – Logins mit Google, Steam, Discord & Co. öffnen sich als echtes Popup und funktionieren dadurch. Ungefragte Werbe-Popups werden geblockt.
- **Externe Apps** – Links wie `steam://` öffnen direkt die App: CS2-Server beitreten (z. B. über xplay.gg), Spiele starten, Discord, Spotify, Epic, Battle.net …
- **Download-Anzeige** – Fortschrittsring mit Dateiname und Prozent in der Leiste, danach „Fertig“. Das Download-Panel öffnet sich automatisch.
- **Viel stärkerer Werbeblocker** – über 3 600 Werbe- und Tracking-Server (inkl. der Liste von Peter Lowe), dazu gezielte Filter:
  - **YouTube:** Werbung wird schon aus den Video-Daten entfernt, bevor der Player sie sieht; was trotzdem kommt, wird stumm vorgespult und übersprungen.
  - **SoundCloud:** Audio-Werbung (AdsWizz) wird blockiert.
  - Audio- und Video-Werbenetzwerke (FreeWheel, SpotX, Innovid …) auf allen Seiten.

### Behoben
- **YouTube stoppte beim Tab-Wechsel** – Hintergrund-Tabs werden nicht mehr sofort eingefroren. Musik und Videos laufen weiter.
- **Tabs luden beim Zurückwechseln neu** – Tabs werden erst nach 5 min im Hintergrund pausiert und nach 30 min entladen, nie solange sie Ton abspielen.
- **Manche Seiten zeigten die Fehlerseite** – Leaf zeigt sie nur noch bei echten Verbindungsfehlern. Antwortet der Server (auch mit 403/404), erscheint dessen Seite.
- **Downloads wurden nicht angezeigt** – ein Klick auf einen Download-Link ersetzte die Seite durch die Fehlerseite. Jetzt startet der Download sichtbar und die Seite bleibt stehen.
- **Zufällige Abstürze** – eine Absturzquelle beim Tab-Wechsel beseitigt. Stürzt die Web-Engine selbst ab, startet Leaf sich mit allen Tabs neu. Seiten-Abstürze laden den Tab neu.
- **Weniger Last** – der Werbeblocker prüft nur noch Anfragen an Werbeserver, statt jede Anfrage über Leaf zu leiten; Prozess-Limit entfernt (siehe Korrektur in 1.1.1).

## 1.0.0

Erste Version: Liquid-Glass-Design, Tabs, Verlauf, Favoriten, Werbeblocker, Downloads, Sitzung wiederherstellen, angemeldet bleiben, Passwörter, Standardbrowser.
