# Änderungen

## 1.0.6 – Auswahl, Als Bild, Koordinatensystem (Dezember 2026; 1.0.5 war nur in TestFlight)

- **Auswahl-Werkzeug** (neu in der Werkzeugleiste, kostenlos): Eine Schleife um die Objekte
  ziehen (Freihand, wie in Notability) wählt alles, was ganz darin liegt. Das Werkzeug ein zweites
  Mal antippen schaltet auf Rechteck um und zurück. Antippen wählt ein einzelnes Objekt.
  Ausgewähltes ist farbig markiert und blau umrahmt
  - In den Rahmen greifen und ziehen verschiebt die Auswahl – rastet mit einem Punkt an anderen
    Punkten und Schnittpunkten oder an den Karoecken ein; ein Schritt zum Rückgängigmachen
  - Leiste oben: Duplizieren, Löschen, Fertig (auch Entf-Taste bzw. Escape)
  - Mit dem Stift wählen, mit dem Finger im Rahmen verschieben; daneben bewegt der Finger wie
    gewohnt das Blatt
  - Auf Aufgaben- und Übungsblättern bleibt die Ausgangsfigur fest
- **Als Bild** (Vollversion): Die Auswahl als Bild in Druckqualität, mit Karo oder durchsichtig –
  über das Teilen-Menü kopieren, sichern oder direkt an Notability, GoodNotes usw. geben
- **Koordinatensystem** (Vollversion, unter „Meine Blätter“): Bereich, Wert je Strich und
  Strichabstand (0,5 / 1 / 2 cm) für jede Achse getrennt, eigene Achsennamen (z. B. „Kosten in €“).
  Als neues Blatt oder ins aktuelle Blatt (liegt dann unter der Zeichnung). Die Striche liegen auf
  dem Karo, an den Achsen rasten Punkte ein. Beschriftung je nach Platz an jedem, jedem 2. oder 5.
  Strich. In der Konstruktionsbeschreibung: „Gegeben ist ein Koordinatensystem.“
- **Punkte (Rückmeldung aus TestFlight):** Langes Drücken auf einen Punkt, der an der Konstruktion
  hängt (Schnittpunkt, auf Linie, Kreis oder Achse), erklärt jetzt, dass er sich mit dem
  Auswahl-Werkzeug verschieben lässt – vorher passierte nichts, und weiteres Ziehen setzte einen
  neuen Punkt. Beim Verschieben ist der Punkt blau umringt, auch mit dem Pencil
- **Tastatur:** Im Punkt-Fenster springt sie auf iPad und iPhone nicht mehr von selbst auf (erst
  beim Tippen ins Namensfeld); ein Tipp daneben, z. B. auf die Pfeile der Beschriftung, schließt
  sie. Beim Schließen eines Fensters verschwindet sie zuverlässig. Das Punkt-Fenster sagt, wie
  man Punkte verschiebt

## 1.0.4 – Vollversion sichtbarer, Blattgrenze der kostenlosen Fassung (Dezember 2026)

- **Schloss an den Funktionen der Vollversion** (nur in der kostenlosen Fassung): Präsentieren in
  der Kopfleiste, „Beschreibung kopieren“, „Teilen“ und „Als Video“ in der Konstruktionsleiste,
  QR-Code, PDF, Video und Abgaben im Teilen-Menü, PDF und QR-Code im Blattmenü, QR-Code im
  Aufgabenmenü und im Labor, Präsentieren im „⋯“-Menü (Handy), Abgaben in der Blattliste. Tippen
  zeigt wie bisher den Hinweis auf die Vollversion; nach dem Kauf verschwinden die Schlösser sofort
- **Hinweis „Blätter aufheben?“** (nur kostenlose Fassung): Wer ein Blatt ganz leert (wegradieren
  oder zurücknehmen, vorher mindestens 5 Objekte) oder ein eigenes Blatt mit Inhalt löscht,
  bekommt beim zweiten Mal einen kurzen Hinweis auf die Vollversion („Später“ / „Ansehen“),
  danach höchstens alle 30 Tage. Nie beim Vorführen, Präsentieren oder über einem anderen Fenster
- **„Neues Blatt“ zählt wie überall sonst:** Übungsblätter und die Vorführung einer Übung zählen
  nicht zu den 3 freien Blättern. Bisher kam nach drei Übungen bei „Neues Blatt“ trotzdem der
  Hinweis auf die Vollversion
- **Aufgabe von einem Übungsblatt entfernen:** Ohne Aufgabe wird es ein normales Blatt. In der
  kostenlosen Fassung geht das nur noch, wenn eines der 3 Blätter frei ist (sonst Hinweis auf die
  Vollversion; die Übung bleibt, Zeichnen geht weiter)
- **Sicherung wiederherstellen ohne Vollversion:** Übernommen werden nur so viele Blätter, wie bis
  zur Grenze frei sind (Originale vor Kopien, neueste zuerst); Übungsblätter und Abgaben immer.
  Der Dialog nennt die übrigen und erklärt: schon gekauft → erst „Käufe wiederherstellen“, dann
  die Sicherung noch einmal öffnen. Mit Vollversion ändert sich nichts
- Importierte Dateien, Sicherungen und QR-Blätter sind nie „Vorführung einer Übung“ (die Markierung
  galt sonst auch für von Hand veränderte Dateien und zählte nicht zur Grenze)
- Kopieren und Importieren eines Übungsblatts geht auch, wenn die 3 Blätter belegt sind (es zählt
  ja nicht)

## 1.0.3 – Parabelschablone, Xcode 27 (November 2026)

- **Parabelschablone** (neues Gerät in der Werkzeugleiste, kostenlos wie alle Werkzeuge):
  Normalparabel y = x² mit 1 cm als Einheit, bis x = ±3 cm. Verschieben und drehen wie das
  Geodreieck (ein Finger, zwei Finger, Drehgriff, Winkel eintippen); der Scheitel rastet auf
  Punkte ein, Drehpunkt ist der Scheitel. Um 180° gedreht öffnet sie nach unten
  - Mit Bleistift oder Marker außen an der Kurve entlangfahren zeichnet die Parabel – genau auf
    der Kurve, Enden rasten auf Punkte bzw. ganze Millimeter in x-Richtung
  - Punkt-Werkzeug an der Kurve: Punkt genau auf der Parabel, ebenfalls auf ganze Millimeter
  - Aufdruck: Symmetrieachse mit cm-Teilung, Marken je halben Zentimeter an der Kurve,
    Hilfslinien bei y = 1 und y = 4
  - Speichern, PDF, QR-Code, Radierer und Rückgängig wie bei jedem Strich
  - **Konstruktionsbeschreibung:** eigener Schritt, z. B. „Lege den Scheitel der Parabelschablone
    auf S und zeichne die nach oben geöffnete Normalparabel.“ (auch im Lückentext und beim Vorlesen)
  - **Wiedergabe und Video:** die Schablone gleitet an den Scheitel, dann entsteht die Kurve
- **QR-Codes nacheinander:** Wird derselbe Link zweimal schnell geöffnet (zweimal „In Zirkelwerk
  öffnen“ getippt), entsteht nur noch ein Blatt; zwei verschiedene Links kurz hintereinander gehen
  nicht mehr verloren
- **Übungen** (neuer Reiter im Labor, kostenlos): je Gerät eine kurze Anleitung und
  Grundlagenübungen mit „Prüfen“, gestuften Hilfen, Vorführung und Zufallswerten
  - Geodreieck: Strecke abmessen, Senkrechte, Parallele im Abstand, Winkel antragen
  - Zirkel: Kreis mit Radius, Strecke abgreifen und abtragen, Sechseck im Kreis
  - Parabelschablone: Normalparabel, verschobene Parabel (z. B. y = (x − 2)² + 1), nach unten
    geöffnet (y = −x² + 3), Punkt auf der Parabel markieren – mit Koordinatensystem
  - Gezielte Rückmeldungen, z. B. „Das ist der Durchmesser“, „falsche Gradskala“, „Vorzeichen“
  - „Selbst konstruieren“ legt das passende Gerät gleich bereit
  - Ohne Vollversion öffnet das Labor bei den Übungen; die übrigen Bereiche zeigen ein Schloss
  - Übungsblätter zählen nicht zu den 3 freien Blättern; von Vorführungen bleibt nur die letzte
  - QR-Codes für Übungen (Vollversion), ältere App-Versionen melden „bitte aktualisieren“
- Parabelschablone: Scheitel rastet auf Karopapier an den Kästchenecken ein
- Wiedergabe: Die Ausgangsfigur einer Aufgabe erscheint sofort (ohne Lineal für jede Linie)
- **iOS mit Xcode 27 gebaut** (iOS-27-SDK; Apple verlangt es ab April 2027), cordova-ios 8.2.0:
  Ein QR-Code, der die geschlossene App startet, kommt jetzt sicher in der App an

## 1.0.2 – Präsentieren, Teilen, dichtere QR-Codes (November 2026)

- **Präsentationsmodus** (Vollversion, neues Bildschirm-Symbol oben): Vorführen am Beamer oder
  Smartboard, z. B. in Räumen ohne Tafel. Kopf- und Werkzeugleiste verschwinden, eine kleine
  schwebende Leiste bleibt (Werkzeuge aufklappen, Rückgängig, Zeigestift, Kräftig,
  Schritt für Schritt, Beenden)
  - Kräftig (abschaltbar): dickere Linien, größere Beschriftung, dunkleres Grau, deutlicheres
    Karo – nur am Bildschirm, Blatt, PDF und Vorschaubilder bleiben unverändert
  - Schritt für Schritt: Tippen aufs Blatt, ›, Pfeiltaste oder Presenter (Bild ab) zeigt den
    nächsten Schritt; der Schritt steht groß über der Steuerung. Escape beendet erst die
    Vorführung, dann die Präsentation
  - Zeigestift: roter Punkt mit verblassender Spur, verändert nichts
  - Läuft mit normaler Bildschirmspiegelung (AirPlay, HDMI)
- **Teilen-Menü** statt des PDF-Symbols: QR-Code für die Klasse, Als PDF, Als Datei exportieren,
  Als Video, Abgaben. Der QR-Code war vorher nur im Labor, im Aufgabenmenü und in der Blattliste
- **QR-Codes fassen viel mehr Handschrift:** neues dichtes Linkformat (v2) – Freihand binär und
  für den Code etwas gröber vereinfacht, alles gepackt (Deflate). Drei geschriebene Wörter: vorher
  rund 2 300 Zeichen (zu groß), jetzt rund 500. Codes bis Version 32 statt 27. Kleine Blätter
  bekommen weiter das alte Format, damit auch Geräte mit 1.0.1 sie lesen
- **Zu groß?** Die Meldung sagt, was den Platz kostet (Freihandstriche), und bietet „Ohne
  Freihandstriche teilen“ an, wenn die Konstruktion ohne sie passt – oder direkt den Export als Datei
- QR-Code wird auf ganze Gerätepixel gezeichnet (gleich breite Module, besser vom Beamer lesbar)
- **Körper: „Farben“ in drei Stufen** – aus, Gegenseiten gleich, kongruente Flächen gleich (z. B.
  alle Seitendreiecke einer Pyramide, die gespiegelten Grundflächen eines Dreiecksprismas)
- **Bitte um Bewertung** über den Dialog von App Store bzw. Play Store: erst nach drei Erfolgen
  (Aufgabe richtig, Konstruktion ganz vorgeführt), frühestens drei Tage nach dem ersten Start,
  höchstens alle 120 Tage, nie beim Vorführen. Nicht in der Schul-Edition
- Prüfung: Kerntest (Deflate/Inflate gegen zlib, Link v2, kaputte Daten, Kongruenz),
  Ablauftest (Teilen, QR v2, „Ohne Freihandstriche“, Präsentation, Zeigestift, Bewertung),
  neue Gegenproben in mutate.sh

## 1.0.1 – Aufgabenleiste (Oktober 2026)

- **Behoben:** Die Aufgabenleiste oben war nie breiter als der halbe Bildschirm – auf dem iPad
  brach der Aufgabentext in zwei Zeilen, auf dem iPhone fast Wort für Wort um. Jetzt nutzt sie
  die volle Breite (neben einer offenen Konstruktionsleiste den freien Bereich)
- Auf dem iPhone hochkant steht der Aufgabentext in eigener Zeile, die Knöpfe darunter
- **Behoben:** In der Großansicht der Körper waren „Falten“ und „Farben“ im dunklen Modus kaum
  zu sehen (dunkle Schrift auf dunklem Knopf). Die Großansicht ist immer hell, jetzt auch ihre Knöpfe

## 1.0.0 – Store-Start mit Vollversion (Oktober 2026)

- **In-App-Kauf aktiv:** Zirkelwerk ist kostenlos; die Vollversion (einmalig, kein Abo,
  Familienfreigabe) schaltet unbegrenzt viele Blätter, die ausformulierte Beschreibung, das Labor
  (Kongruenzsätze, Grundkonstruktionen, Körper & Netze), PDF- und Video-Export, QR-Aufgaben und
  Abgaben frei
- Kaufknopf zeigt den Preis aus dem Store, ist während des Kaufs gesperrt (kein Doppelkauf)
- Die Einstellungen beschreiben, was die Vollversion enthält; „Ansehen" im Hinweis springt direkt
  zum Kaufbereich
- Ein Kauf bleibt erhalten, auch wenn die App ohne Netz startet
- Prüfung: Ablauftest für die kostenlose Fassung (Sperren, Blattgrenze, Kaufbereich), iOS-Build
  prüft, dass StoreKit eingebunden ist

## 0.10.3 – Körper frei drehen (Oktober 2026)

- **Körper stehen aufrecht:** Das Netz liegt flach und klappt nach oben zum Körper – die
  Pyramidenspitze zeigt nach oben (vorher falteten alle Netze nach unten)
- **Frei drehen wie eine Kugel in der Hand:** waagerecht wischen dreht, senkrecht wischen kippt –
  ohne Anschlag, auch kopfüber (vorher nur ±83° kippbar)
- **Doppeltippen** auf die 3D-Ansicht stellt die Ausgangsansicht wieder her

## 0.10.2 – Bilder, Sicherung, Ordner, mehr Körper (Oktober 2026)

**Neu:**
- **Bilder auf dem Blatt:** Foto oder Bilddatei einfügen (iOS bietet Fotos, Kamera, Dateien
  an), z. B. eine Aufgabe aus dem Schulbuch. Ecken ziehen = Größe, Kanten ziehen = zuschneiden,
  „Blass" macht es durchscheinend, „Fertig" heftet es fest (mit der Hand antippen = wieder
  bearbeiten). Liegt immer unter der Zeichnung, kommt mit ins PDF; QR-Codes enthalten es nicht
  (Hinweis). Gespeichert verkleinert als JPEG (höchstens 1600 px, 30 Bilder je Blatt)
- **Sicherung aller Blätter** samt Ordnern, Bildern und Abgaben in einer Datei; Wiederherstellen
  ergänzt fehlende Blätter, überschreibt nichts (geänderte als „(Sicherung)"-Kopie); Hinweis in
  „Meine Blätter", wann zuletzt gesichert wurde (rot, wenn nie oder vor über 30 Tagen)
- **Ordner** in „Meine Blätter": Blatt über „⋯" in einen Ordner legen, Ordner filtern,
  umbenennen, auflösen; neue Blätter landen im gewählten Ordner
- **Texte verschieben** mit dem Text-Werkzeug (greifen und ziehen; Antippen bearbeitet)
- **Weitere Körper:** Prisma und Pyramide mit regelmäßigem 3- bis 8-Eck, Pyramide mit
  Rechteck, Tetraeder, Oktaeder, Kegel, Kugel (Orangenschalen-Netz, ausdrücklich angenähert);
  Zylinder und Kegel lassen sich jetzt falten
- **Alle 11 Würfelnetze** zur Auswahl, je mit Faltanimation, und das Quiz **„Ist das ein
  Würfelnetz?"** – bei Nicht-Netzen zeigt die Faltung doppelt belegte Flächen rot und offene
  Seiten gestrichelt
- **Großansicht** der Körper: bildschirmfüllend, drehen, zoomen (zwei Finger/Mausrad), falten;
  **Farben**: Gegenseiten gleich gefärbt
- Kurzanleitung und Datenschutzerklärung ergänzt (Bilder, Kamera, Sicherung)

**Bei der Prüfung gefunden und behoben:**
- Neue Übersetzungen überschrieben still die Texte zum Kauf („wiederhergestellt") – der Validator
  meldet doppelte Schlüssel jetzt
- Beschreibung: Eine Strecke, die vor ihren Punkten gezeichnet und dann durchradiert wurde, hieß
  plötzlich „Verbinde A mit B"
- Quiz: Bewertung und gestrichelte Seiten konnten bei Sechslingen mit 2 × 2-Block voneinander
  abweichen
- Falten setzt sofort auf den Anfang zurück (kein kurzer Ruck)
- iOS: Kamera-Begründung ergänzt (sonst beendet iOS die App bei „Foto aufnehmen"); Texte zur
  Fotomediathek angepasst; Validator und iOS-Build prüfen das

## 0.10.1 – Bedienung nach dem ersten TestFlight-Test (Oktober 2026)

- **Tastatur verdeckt nichts mehr:** Fenster mit Eingabefeld (Punktname, Text, Radius,
  Labor, Rückmeldung an die Lehrkraft) rücken über die Bildschirmtastatur und lassen
  sich dort scrollen
- **Beschriftung ziehen:** Mit dem Punkt-Werkzeug die Beschriftung greifen und um den
  Punkt ziehen – sie rastet in acht Richtungen ein; Antippen öffnet weiterhin den Punkt
- **Punkte verschieben:** Lange drücken auf einen frei gesetzten Punkt und ziehen;
  Strecken, die dort enden, ziehen mit. Schnittpunkte, Mittelpunkte und Punkte auf
  Linien sind konstruiert und bleiben fest
- **Lupe** beim Setzen und Verschieben mit dem Finger: zeigt die Stelle unter dem Finger
  vergrößert mit Fadenkreuz
- **Radierer:** Antippen löscht genau ein Objekt (rot markiert, Punkte vor Linien) –
  ein Punkt im Schnitt zweier Bögen lässt sich allein entfernen. Wischen radiert nur
  das berührte Stück aus Strecken, Kreisbögen und Freihandstrichen, z. B. zu lange
  Hilfsbögen; Konstruktionsbeschreibung und Prüfung behandeln die Teile als Ganzes
- **Stift-Modus:** Ein kurzer Fingertipp öffnet Punkte und Texte, ohne zum Stift zu
  greifen; ein Tipp ins Leere erklärt einmalig, dass der Finger das Blatt verschiebt
- Kurzanleitung: Radierer, Beschriftung ziehen und Punkte verschieben ergänzt

## 0.10.0 – Körper & Netze, Sprachförderung, zweite Prüfung (Oktober 2026)

**Neu:**
- **Körper & Netze** im Labor (Vollversion): Würfel, Quader, Dreiecksprisma, Pyramide,
  Zylinder; Maße in cm; 3D-Vorschau zum Drehen mit dem Finger; Falten per Regler oder
  Animation; Volumen und Oberfläche zum Aufklappen
- **Netz aufs Blatt** mit Klebelaschen (Faltlinien gestrichelt) und **Netz als PDF** in
  Originalgröße zum Basteln; **Schrägbild aufs Blatt** mit gestrichelten verdeckten Kanten
- **Vorlesen**: ganze Konstruktionsbeschreibung oder jeder Schritt beim Abspielen (wo das
  Gerät Sprachausgabe hat; die Wiedergabe wartet, bis ausgesprochen ist)
- **Lückentext**: Beschreibung im PDF mit Lücken für die Fachwörter und Wortspeicher

**Unabhängige Durchsicht – behoben:**
- Speichern spätestens 5 s nach der ersten Änderung, auch beim Weiterzeichnen; im
  Hintergrund schneller (Vorschaubild später), keine Mehrfachspeicherung
- Langsam startender Speicher wird nachträglich übernommen statt die Sitzung zu verlieren
- Sehr große Blätter: Grenze schon beim Zeichnen; gespeicherte Blätter werden notfalls
  gekürzt geladen statt verworfen; Start weicht auf das nächste lesbare Blatt aus
- Löschen des offenen Blatts kann es nicht mehr wiederbeleben
- Große Blätter deutlich schneller (Laden 6×, Beschreibung 2,5×, Zeichnen nur sichtbarer
  Teil); Schnittpunkte jetzt bis 5000 Linien und schrittweise
- Beschreibung: zufällig senkrechte Linealstrecken werden nicht mehr als „Senkrechte"
  beschrieben – nur, was am Geodreieck entstand
- Abgaben: kaputte Zeichnungen in Rückmeldungen abgefangen; gleicher Name → Rückfrage
  „Ersetzen" oder „Beide behalten"; Hinweis, dass Name und Ergebnis selbst gemeldet sind
- iOS: Import zeigt .zirkelwerk-Dateien wieder an; ältere Android-WebViews: Import und Layout
- Android 16: Zurück-Taste bleibt in der App (Opt-out vom neuen Zurück-System)
- Stift mit Radierende radiert; dritter Finger stört das Zoomen nicht mehr; verlorene
  Zeiger blockieren keine Gesten mehr
- VoiceOver: Fokus wandert in Fenster und zurück, Zustände der Umschalter werden angesagt
- Build: Prüfungen in eigenem Job, Signierdaten sicher als JSON, Privacy-Manifeste von
  Plugins bleiben erhalten
- Datenschutzerklärung: Vorlesen ergänzt

## 0.9.0 – Wiedergabe als Video (Oktober 2026)

- **Als Video** (Konstruktionsleiste, Vollversion): Die animierte Wiedergabe wird mit
  den Schritten als Untertitel aufgenommen – MP4 (H.264), wo das Gerät es kann, sonst
  WebM; normales oder doppeltes Tempo; Schlussbild ohne Geräte; Abbrechen jederzeit
- Dateinamen nur noch aus ASCII (ä → ae, α → alpha): sonst speicherten manche Systeme
  die Datei als „download"
- Datenschutzerklärung: Video-Export ergänzt

## 0.8.0 – Rückmeldung per QR und Abgaben (Oktober 2026)

- **Rückmeldung (QR)** für Schülerinnen und Schüler: nach dem Prüfen oder im
  Aufgabenmenü; enthält Aufgabe, Ergebnis, erkannte Fehler, genutzte Hilfestufe,
  Vorname/Kürzel und – wenn der Code es zulässt – die eigene Zeichnung. Für alle frei.
- **Abgaben** für die Lehrkraft (Vollversion, unter „Meine Blätter"): scannen mit der
  Kamera-App; je Aufgabe Anzahl, richtig, Hilfestufen, häufigste Fehler und eine
  Liste aller Abgaben; „Ansehen" öffnet die Zeichnung samt Aufgabe zum Nachprüfen;
  erneutes Scannen derselben Person ersetzt die frühere Abgabe; Löschen je Aufgabe
  oder alles
- Kein Server, kein Konto: Abgaben liegen nur auf dem Gerät der Lehrkraft
- Datenschutzerklärung: Rückmeldungen, Name/Kürzel und Abgaben beschrieben
- Übersetzungen: Platzhalter in einem Durchgang (ein Blattname wie „{name}" bleibt Text)
- Prüfkette: veraltete Gegenproben gelten als Fehler

## 0.7.0 – Prüfung, Fehlerdiagnose, Hilfen, Grundkonstruktionen (Oktober 2026)

**Unabhängige Code-Durchsicht – behoben:**
- Speichern: verlorene Datenbankverbindung (iOS im Hintergrund) wird neu aufgebaut;
  Schreibvorgänge laufen in einer echten Warteschlange; bleibender Warnhinweis
  „Nicht gespeichert" in der Kopfleiste statt einmaliger Meldung; Speichern auch
  beim Wechsel in den Hintergrund; dauerhafter Speicher wird angefragt
- Langsam startende Datenbank: kein Mischbetrieb mehr aus Arbeitsspeicher und Datenbank
- Manipulierte QR-Links lassen die App nicht mehr abstürzen; Vollkreise bleiben
  Vollkreise; doppeltes Scannen auch bei umkodierten Links erkannt
- Android: Start-Link wird nach dem Öffnen vergessen; Import zeigt wieder alle Dateien
- Impressum und Datenschutz im App-Fenster (kein Seitenwechsel mehr)
- Automatische Beschreibung bei großen Blättern bis zu 25-mal schneller
- Punktnamen wie „{l}" verfälschen die Beschreibung nicht mehr
- Gerätewinkel bleiben nach dem Neuladen erhalten; PDF-Umbruch langer Wörter
- iPhone mit Anzeigezoom: Kalibrierung wird empfohlen
- Offenes Blatt in der Liste antippen löscht nicht mehr den Rückgängig-Verlauf
- VoiceOver: Werkzeuge, Farben und Strichstärken haben Namen
- CI: parallele Läufe werden abgebrochen

**Neu:**
- **Fehlerdiagnose** beim Prüfen: falsche Gradskala, Winkel am falschen Eckpunkt,
  vertauschte Seiten, C neben dem Kreisbogen, falsch eingestellter Zirkel, um 1 cm
  verzählt, knapp daneben – jeweils mit Erklärung
- **Gestufte Hilfen** (Glühbirne in der Aufgabenleiste): Denkanstoß → nächster
  Schritt in Worten → nächster Schritt gestrichelt eingezeichnet → Lösung;
  die höchste genutzte Stufe wird im Blatt vermerkt
- **Grundkonstruktionen** im Labor: Mittelsenkrechte, Winkelhalbierende, Lot,
  Senkrechte, Parallele, Umkreis, Inkreis, Thaleskreis – mit Zufallsfigur, Vorschau,
  Vorführen, Selbst konstruieren, Prüfen mit Diagnose, Hilfen und QR-Code

## 0.6.0 – iPhone und Handy (Oktober 2026)

- **Universal:** iPad und iPhone (iOS), Tablet und Handy (Android); Hoch- und Querformat
- **Echte Größe auf dem iPhone:** Bildschirmmaße aller aktuellen Modelle hinterlegt
- Handy: neue Blätter und Aufgaben starten mit 50 % statt in Originalgröße
- **Kopfleiste in schmalen Fenstern** (Handy, iPad in Split View/Slide Over): was
  nicht passt, kommt ins „⋯"-Menü; vorher wurden Hilfe und Einstellungen abgeschnitten
- Handy quer: Werkzeugleiste zweispaltig, alles ohne Blättern erreichbar
- **Zahlen auf Lineal und Geodreieck immer lesbar**, auch wenn das Gerät gedreht ist
- **Hilfe & Über** in einem Fenster: Kurzanleitung, „Über Zirkelwerk", Version,
  Sprache (Flaggen), Impressum, Datenschutz; beim ersten Start Sprachwahl ganz oben
- Einstellungen: Knopf „Kurzanleitung"

## 0.5.0 – Stufe 3c (Oktober 2026)

- **Aufgaben per QR-Code** (Vollversion zum Erstellen, Öffnen für alle):
  im Labor („QR-Code"), im Aufgabenmenü „⋯" („QR-Code für die Klasse") und über
  „⋯" in der Blattliste („Als QR-Code")
- Großer Code für den Beamer, immer auf Weiß, mit der Aufgabe als Überschrift
- Schüler scannen mit der Kamera-App; ist Zirkelwerk installiert, öffnet sich die
  Aufgabe als neues Blatt – auch über die Grenze von 3 Blättern hinaus
- Zweimal gescannt → dasselbe Blatt wird wieder geöffnet, kein Doppel
- Laboraufgaben als kurzer Link (`zirkelwerk://a?…`), eigene Blätter als kompakter
  Link (`zirkelwerk://s?…`), solange sie in den Code passen; sonst Hinweis auf den
  Datei-Export
- Alles Ankommende wird geprüft wie eine importierte Datei; Links aus einer neueren
  Version melden „Bitte aktualisieren"
- Eigener QR-Erzeuger ohne Bibliothek (bitgenau wie die Referenz geprüft)
- Datenschutzerklärung: PDF-Export und QR-Codes ergänzt (keine Kamera, nichts übertragen)
- Android: ein Link aus der Kamera startet keine zweite App-Instanz (singleTask)

## 0.4.0 – Stufe 3b (Oktober 2026)

- **PDF-Export** (Blatt-Symbol mit Pfeil oben oder „⋯" in der Blattliste, Vollversion):
  A4, Vektorgrafik, ohne Internet erzeugt
- In **Originalgröße**, wenn die Zeichnung auf A4 passt; sonst auf ganze Prozent
  verkleinert, mit Hinweis „Verkleinert auf … %"
- Hoch- oder Querformat automatisch, je nachdem, wo die Zeichnung größer herauskommt
- Wählbar: Karopapier (im Raster der Zeichnung), Zeile für Name und Datum,
  Konstruktionsbeschreibung (unter der Zeichnung oder auf Folgeseiten)
- **Arbeitsblatt** bei Laboraufgaben: „Nur die Aufgabe" – Aufgabenzeile, Planfigur
  und Gegebenes, darunter Karo zum Konstruieren, ohne Lösung
- Griechische Buchstaben, Umlaute und C₁/C₂ werden im PDF richtig gesetzt
- Kopfleiste: Zoomanzeige bricht auf dem iPad mini nicht mehr um
- Dateinamen ohne doppelte Leerzeichen
- Android-CI: `cordova clean` entfernt (löschte den deutschen App-Namen vor der Prüfung)

## 0.3.0 – Stufe 3a (Oktober 2026)

- **Kongruenzsätze-Labor** (Dreieck-Symbol oben, Vollversion): SSS, SWS, WSW, SsW;
  Werte eingeben oder Zufallswerte; Anzeige „eindeutig / zwei Lösungen / nicht
  konstruierbar" mit Begründung
- **Vorführen**: neues Blatt mit Planfigur (Gegebenes rot) und Konstruktion, die sofort
  animiert abläuft; Winkel werden wie im Unterricht angetragen (Nullpunkt in den
  Scheitel, Markierung, anlegen, Schenkel zeichnen)
- Sonderfälle sichtbar: SsW mit zwei Lösungen (C₁, C₂), verletzte Dreiecksungleichung,
  α + β ≥ 180°, zu kurze Seite – jeweils mit Erklärung auf dem Blatt
- **Selbst konstruieren**: Blatt mit Planfigur und Aufgabenleiste; „Prüfen" vergleicht
  die gegebenen Größen (Toleranz 1,5 mm / 1,5°), meldet fehlende Beschriftung oder
  Seiten; Spiegelbild zählt als richtig; „Lösung ansehen" spielt die Lösung ab
- Beschreibung: „Trage in A an AB den Winkel α = 50° an.", „freier Schenkel",
  „Fertige eine Planfigur an …"
- Umriss von Kreisbögen genau berechnet (Ansicht, Vorschaubilder)
- Datenschutzerklärung: Blätter können eine gestellte Aufgabe enthalten

## 0.2.0 – Stufe 2 (Oktober 2026)

- **Konstruktionsleiste** (Symbol oben rechts): alle Schritte nummeriert, wird beim
  Zeichnen laufend aktualisiert
- **Animierte Wiedergabe**: Lineal, Geodreieck und Zirkel gleiten an ihren Platz und
  zeichnen die Konstruktion Schritt für Schritt nach; vor/zurück, Anfang/Ende,
  Abspielen, Tempo 0,5×/1×/2×, Schritt antippen springt dorthin
- Schwebende Steuerung für den Beamer (auch bei geschlossener Leiste),
  Tastatur: ←/→, Leertaste, Esc
- **Automatische Konstruktionsbeschreibung in Befehlsform** (DE/EN): erkennt Strecken,
  Kreisbögen und Kreise um benannte Punkte, abgegriffene Längen, Schnittpunkte
  (auch mehrere, z. B. Mittelsenkrechte), Senkrechte, Parallelen und Verbindungen;
  stimmt auch, wenn erst gezeichnet und später beschriftet wird
- Beschreibung kopieren und teilen (Vollversion, derzeit noch frei)
- Zirkel merkt sich, ob der Radius eingetippt, aufgezogen oder von einer Strecke
  abgegriffen wurde

## 0.1.0 – Stufe 1 (Oktober 2026)

Erste Fassung.

- Karopapier (5 mm) oder Blanko, Zoom und Verschieben, Anzeige in echter Größe
  (iPad-Erkennung, Kalibrierung mit Scheckkarte oder Lineal)
- Bleistift (6 Farben, 3 Stärken), Marker, Radierer, Punkte mit automatischer
  Beschriftung, Text
- Lineal, Geodreieck und Zirkel: verschieben, drehen (zwei Finger oder Drehgriff),
  an der Kante zeichnen, Zirkel einstechen, aufziehen, Strecke abgreifen, Bogen und Vollkreis
- Einrasten an Punkten, Schnittpunkten und Skalen, abschaltbar
- Apple-Pencil-Modus mit Handballen-Schutz
- Rückgängig/Wiederholen
- Mehrere Blätter, automatisch gespeichert, Export und Import als Datei
- Deutsch und Englisch, heller und dunkler Modus, Werkzeugleiste links oder rechts
- Impressum und Datenschutzerklärung (DE/EN), auch für GitHub Pages
- Kauflogik für die Vollversion vorbereitet, noch abgeschaltet
