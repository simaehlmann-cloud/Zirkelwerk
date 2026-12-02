# Zirkelwerk – Projektwissen, Stand 1.0.6 (Auswahl, Als Bild, Koordinatensystem)

## Entscheidungen

- **Name:** Zirkelwerk (Deutsch), Compasswork (alle anderen Sprachen).
  Grundname in config.xml ist Compasswork; Deutsch kommt über
  `res/ios/de.lproj/InfoPlist.strings` und `res/android/values-de/strings.xml`.
  Entwicklungsregion iOS: `en` → Sprachen ohne eigene Datei fallen auf Englisch.
- **Paketkennung:** `de.zirkelwerk.app` (iOS und Android, unveränderlich nach dem ersten Upload).
- **Universal** (`target-device = universal`, seit 0.6.0): iPad und iPhone; Android Tablet und Handy.
  Nicht mehr auf iPad zurückstellbar, sobald hochgeladen. Store braucht iPhone-Bildschirmfotos (6,9").
- **Preis:** kostenlos + Einmalkauf „Vollversion" für 2,99 €, kein Abo, Familienfreigabe an.
  Produkt-ID: `de.zirkelwerk.app.vollversion` (nicht verbrauchbar).
- **Kostenlos:** alle Werkzeuge, bis 3 gespeicherte Blätter.
  **Vollversion (ab 1.0.0 aktiv):** unbegrenzte Blätter, automatische Konstruktionsbeschreibung,
  Kongruenzsätze-Labor, Aufgaben per QR-Code, Körper/Netze/Schrägbild, PDF-Export.
- **Keine Kids-Kategorie** (sonst Elternschranke vor jedem Kauf/Link), Kategorie Bildung, 4+.

## Technik

- Alles in `index.html`, ein Inline-Skript. Abschnitte: Sprachpakete → Kern → App.
- **Kern** (zwischen `==CORE-BEGIN==` und `==CORE-END==`): reine Geometrie ohne DOM –
  Schnittpunkte, Fangen, Rückgängig, Geräte-Geometrie, Prüfung importierter Dateien.
  `coretest.js` testet genau diesen Block in Node.
- **Weltmaß in Millimetern.** Karo 5 mm. Bildschirm: `ppm` (Punkte je mm) × Zoom.
  iPad: 132 Punkte/Zoll, iPad mini: 163, iPhones meist 153,3 (Tabelle in `detectScale`, mit dpr).
  Unbekannte Bildschirmmaße → Kalibrieren empfehlen. Handy (kurze Seite < 600 pt): Startzoom 50 %.
- **Zwei Canvas:** unten Papier und Zeichnung (nur bei Änderung neu), oben Geräte und Vorschau.
- **Eingabe:** Pointer Events. Stift zeichnet; sobald ein Stift erkannt wurde, verschieben
  Finger nur noch (Einstellung „Apple Pencil": automatisch/nur Stift/Finger auch).
  Handballen: Finger während eines Stiftstrichs werden ignoriert.
- **Speicher:** IndexedDB (`zirkelwerk` / `docs`), Einstellungen in localStorage (`zw.settings`).
  Gespeicherte Blätter laufen beim Laden durch `sanitizeDoc`.
- **Objekte:** point, segment, arc (cx, cy, r, a0, sweep – Vorzeichen = Drehsinn), stroke, text.
  Freihandstriche erzeugen keine Schnittpunkte.
- **Rückgängig:** Einträge add / del (mit Index zum Zeitpunkt) / mod, rückwärts zurückgespielt.

## Konstruktionsbeschreibung und Wiedergabe (Stufe 2)

- `describe(objects, lang, i18n[lang])` im Kern erzeugt Schritte `{ids, text, short}`.
  Befehlsform („Zeichne …", „Verbinde …", „Der Schnittpunkt … ist C.").
- Fast alles wird **aus der Geometrie erschlossen** (Mittelpunkt = benannter Punkt,
  Schnittpunkt = Punkt auf zwei früheren Linien, Senkrechte/Parallele über Winkel).
  Ein später beschrifteter Punkt in einem Schnittpunkt gilt als konstruiert.
- **Mitgeschrieben** wird nur: Strecke `m.via` (ruler/geo, für die Animation) und
  Bogen `m.rs` = `{t:'set'|'typed'|'taken', p:[idA,idB]}`. `sanitizeDoc` schreibt
  die Kennungen beim Laden um (Objekte werden neu nummeriert).
- Satzbausteine in i18n: `d_*` Sätze, `dv_*` Dativ-Satzteile, `s_*` Kurzformen.
- **Kostenlos:** Leiste (Kurzformen) und Wiedergabe. **Vollversion:** ausformulierte
  Beschreibung in der Leiste, Kopieren, Teilen (`canDescribe()`).
- Wiedergabe (`PB`): nur Verschieben/Zoomen, Werkzeuge gesperrt. Jede Animation hat
  eine Kennung, ein veralteter Lauf beendet sich selbst. Ansicht wird beim Start
  eingepasst (nur verkleinern, knapp unter 100 % → 100 %) und beim Ende wiederhergestellt.

## Kongruenzsätze-Labor (Stufe 3a)

- Konvention: c = AB unten, A links, B rechts, C oben; a = BC, b = AC, α bei A, β bei B.
- Grundvarianten: SSS (c, b, a), SWS (c, b, α), WSW (c, α, β), SsW (c, a, α).
- Kern: `solveTriangle` (Gründe ohne Lösung: ineq/angles/short), `labRandom(kind, rng)`,
  `labConstruction` (Objekte zum Vorführen), `labPlan` (Planfigur, `m.plan`),
  `checkTask` (Toleranz 1,5 mm / 1,5°, Spiegelbild ok), `sanitizeTask`.
- Neue Metadaten: Strecke `m.angle = {deg, sym}` (freier Schenkel), Strich/Text `m.plan`,
  Blatt `task = {kind, given}` (mm, Grad).
- Blätter aus dem Labor: Planfigur links, Konstruktion bei (0|0).
- Vollversion: Labor (`canUseLab()`). Prüfen einer Aufgabe ist kostenlos (für QR-Aufgaben in 3c).
- Entscheidungen 3b/3c: PDF mit Karo und Beschreibung nur auf Wunsch (Vollversion);
  QR-Aufgaben nur bei installierter App, ohne Webseite; öffnen kostenlos, erstellen Vollversion.

## PDF-Export (Stufe 3b)

- Eigener PDF-Schreiber im Kern (`pdfCompose`, `pdfLayout`, `PdfCanvas`, `pdfBuild`),
  keine Bibliothek. `PdfCanvas` bildet die Canvas-Befehle nach, die `drawObjects()`
  nutzt – PDF und Bildschirm teilen dieselbe Zeichenroutine.
- Schriften: Standard-14 (Helvetica, Helvetica-Bold, Symbol), nicht eingebettet.
  Breiten aus den Adobe-AFM (über reportlab erzeugt). Griechisch und Mathezeichen
  über Symbol, tiefgestellte Ziffern als kleine Helvetica-Ziffern, Rest „?".
- Datei ist reines ASCII (Oktal-Escapes) → xref-Positionen = Stringlänge;
  ausgegeben über `pdfBytes()`.
- Seite: A4, Rand 12 mm, Kopf 12 mm (Name/Datum), Aufgabenzeile 9 mm, Abstand um die
  Zeichnung 8 mm. Format automatisch (größerer Maßstab, Gleichstand → hoch).
  Maßstab 1 oder auf ganze Prozent abgerundet; Karo im Raster der Zeichnung.
- „Nur die Aufgabe": nur Objekte mit `m.plan`, immer hoch, 1 : 1, oben links;
  Beschreibung dann gesperrt (verriete die Lösung).
- Wahl im Dialog gilt für die Sitzung (`pdfOpts`), Karo startet mit der Papier-Einstellung.
- Prüfung: coretest (Struktur, xref, Stream-Längen, Bögen, Layout; qpdf/pdftotext,
  falls installiert), smoketest (Dialog, Download, qpdf).

## Aufgaben per QR-Code (Stufe 3c)

- Entscheidungen: Laboraufgaben + kleine Blätter; Scannen mit der Kamera-App (kein
  Kamerazugriff in Zirkelwerk); Anzeige groß auf dem Bildschirm; QR-Blätter zählen
  nicht zur Grenze der kostenlosen Fassung. Erstellen: Vollversion (`canCreateQr()`).
- Links: `zirkelwerk://a?v=1&k=sws&c=60&b=45&alpha=50` (mm, Grad) und
  `zirkelwerk://s?v=1&d=<base64url>` mit kompaktem JSON `{n, t?, o:[[typ, felder…, m]]}`.
  Lagen auf 1/10000 mm (Schnittpunkte bleiben für `describe` erkennbar), Winkel 6
  Stellen, Freihand in Zehntel-mm als Differenzen, Standardwerte als null/weggelassen,
  Abgriff-Verweise als Listenposition. `LINK_V` erhöhen, wenn sich das Format ändert.
- `parseLink` → `sanitizeTask` bzw. `sanitizeDoc`; Grenze 4000 Zeichen.
  Android-Plugin liefert teils prozentkodiert → wird erkannt.
- Doppeltes Scannen: `doc.src = linkKey(url)` (FNV-1a), `sanitizeDoc` behält `src`.
- QR: `qrEncode(bytes, level, maxVer)` Byte-Modus; App nutzt M bis Version 22,
  sonst L bis 32 (seit 1.0.2, vorher 27), sonst „zu groß" (`qrBest`, siehe 1.0.2). Bitgleich mit Python-`qrcode` geprüft, Bekannte-
  Antwort-Tests in coretest (Hash der Matrix).
- Einstieg: `window.handleOpenURL` (iOS: Cordova selbst, CDVHandleOpenURL;
  Android: cordova-plugin-customurlscheme 5.0.2). Kaltstart: Link wird gemerkt und
  am Ende von `init()` verarbeitet. Android `AndroidLaunchMode = singleTask`.
- CI prüft: iOS `CFBundleURLTypes` = zirkelwerk; Android intent-filter, singleTask,
  kein Filter mit Schema " ".
- Auf echten Geräten noch zu bestätigen: Kamera-App bietet „In Zirkelwerk öffnen" an
  (iOS); Android-Kamera/Google Lens öffnen eigene Schemata nicht immer.

## Fehlerdiagnose und gestufte Hilfen (0.7.0)

- `checkTask` ergänzt Befunde um `why` (aus `diagnose`): scale (180° − α), vertex,
  swap, offarc, radius, cm, close; Texte `why_*`.
- `taskProgress(task, objects)`: Musterlösung (`labSolutionSteps`) wird über A, B
  (Drehung, Spiegelung nach bester Übereinstimmung) auf die Schülerzeichnung gelegt;
  `stepDone` prüft je Lösungsschritt Strecken/Bögen/Punkte (Toleranz 2 mm, 3°).
  Ergebnis: `next` (Schrittindex) und `ghost` (Objekte in Schülerkoordinaten).
- Hilfe-Stufen: 1 Denkanstoß (`hint_<art>`), 2 nächster Schritt, 3 Geisterbild
  (orange gestrichelt, bis zur nächsten Änderung), 4 Lösung. `doc.help` = höchste Stufe.

## Grundkonstruktionen (0.7.0)

- `GEO_KINDS` msk, wh, lot, senk, par, umk, ink, thal; `GEO_TASKS[kind]` mit keys,
  valid, random, start (Ausgangsfigur, `m.giv`), solution (mit `m.say`), target bzw.
  circle (Prüfziel). `checkGeoTask` → Befunde `g_*` mit Diagnose (radii, small, …),
  Hinweis `g_noCompass` bei Geodreieck statt Zirkel.
- `m.giv`: Ausgangsfigur – in der Beschreibung ein Schritt „Gegeben …", zählt nicht
  als Schülerobjekt. `m.say`: fester Satz (`SAY_KEYS`), gleiche aufeinanderfolgende
  Sätze bilden einen Schritt. Gerade g: `m.name`.
- Aufgaben-Links: Koordinaten mit Vorzeichen (`zirkelwerk://a?…&k=msk&ax=…`).

## Rückmeldung und Abgaben (0.8.0)

- Link `zirkelwerk://r?v=1&d=<base64url>` mit `{t: Aufgabe, n: Name, ok, h: Hilfestufe,
  w: Codes, o?: Zeichnung}`; `linkForResult(r, mitZeichnung)`, Zeichnung ohne
  Plan-/Ausgangsfigur; passt sie nicht in den Code (M ≤ 22 / L ≤ 27), ohne Zeichnung.
- Codes = `resultCodes(check)`: Diagnose (`why`) vor Befundart (`k`); Kurztexte `res_*`.
- `parseLink` → kind 'result': Aufgabe per `sanitizeTask`, Name ≤ 30 Zeichen, Codes
  gefiltert, Zeichnung per `decodeObjs` (später `sanitizeDoc` beim Ansehen).
- Lehrkraft: Vollversion (`canCreateQr`). Ablage `localStorage['zw.results']`, höchstens
  600 Einträge; Schlüssel je Aufgabe `taskKey(task)`; gleicher Name → ersetzt.
  Auswertung `summarizeResults`. Schülername in `S.studentName`.
- Einstieg: Prüfdialog und Aufgabenmenü („Rückmeldung (QR)"), Lehrkraft unter
  „Meine Blätter → Abgaben"; eingehende Rückmeldung öffnet die Abgaben der Aufgabe.

## Video (0.9.0)

- `exportVideo`: Wiedergabe von vorn (`pbFirst`), Aufnahme-Leinwand = Zeichenflächen
  (höchstens 1920 breit) + Untertitelband; `captureStream(30)` + `MediaRecorder`
  (`videoMime`: mp4/avc1 bevorzugt, sonst webm). Bedienung gesperrt (`#recOverlay`,
  Zurück-Taste/Esc = Abbrechen). Ende: Geräte weg, 1,8 s Schlussbild.
- Auf echten Geräten prüfen: MediaRecorder/captureStream im WKWebView (iOS) bzw.
  Android-WebView; sonst Meldung „nicht verfügbar". Große Videos gehen als Data-URL
  ans Teilen-Plugin (Speicherbedarf beobachten).
- `safeFileBase`: ASCII-Dateinamen (Umlaute/Griechisch umschreiben).

## Robustheit (Durchsicht 0.7.0)

- IndexedDB: `dbRun` mit einem Wiederholversuch nach verlorener Verbindung,
  `onclose`; später Start (> 4 s) → Sitzung bleibt im Arbeitsspeicher.
- `saveNow` ist eine Warteschlange (`saveQueue`); `setSaveProblem` zeigt ⚠ in der
  Kopfleiste. Speichern auch bei visibilitychange/pagehide.
- Rechtstexte: `openLegal` lädt die Seite per fetch in `#legalPanel`
  (Rückfall: Seitenwechsel). Panels: zuletzt geöffnet liegt oben.
- `describe`: Punktsuche über Raster, `segName` gemerkt (identische Ausgabe).
- Build-Nummern bleiben aus der Version abgeleitet (Validator prüft); ein zweiter
  Upload derselben Version braucht eine neue Versionsnummer.

## Geräte

- Lineal 20 cm (passt auf jedes iPad bei 100 %), Skala an der Oberkante.
- Zahlen auf Lineal und Geodreieck stehen nie kopf: ab 90° Drehung wird jede Zahl um
  ihre Mitte gedreht (`textFlip`, `uprightText`).
- Kopfleiste: Was nicht passt, wandert ins „⋯"-Menü (`layoutTopbar`, gemessen;
  Reihenfolge Präsentieren, Hilfe, Einstellungen, Teilen, Bild, Zoom ±, Konstruktion, Labor).
- Hilfe & Über in einem Fenster: Kurzanleitung, Über, Sprache, Impressum, Datenschutz;
  Sprachwahl zusätzlich oben beim ersten Start.
- Geodreieck 16 cm Hypotenuse, mm-Skala ±7 cm, Gradskala an den Katheten (zwei Reihen).
- Zirkel: Spitze ziehen = einstechen (rastet ein), Mine ziehen = aufziehen/abgreifen,
  Griff drehen = Bogen. Schloss hält den Radius; Radius per Eingabe setzt das Schloss.
- Einrasten (abschaltbar): Punkte, Schnittpunkte, Endpunkte, Zirkel-Einstich,
  Länge auf ganze mm, Drehung auf ganze Grad / 45° / parallel-senkrecht zu nahen Strecken,
  Lineal-Kante an einen oder zwei Punkte, Geodreieck-Nullpunkt auf Punkte.

## Körper und Netze (0.10.0)

- Kern: `bodyNet` (Netz mit Faltbaum), `foldNet(net, t)` (3D bei Faltgrad t), `bodyFaces`,
  `bodyMeasures` (V, O), `netDrawing` (Kanten, Faltlinien, Klebelaschen aus Kantenpaaren),
  `obliqueDrawing` (Kavalierperspektive 45°, ½, verdeckte Kanten), `bodySheetObjects`.
- Körper: Würfel, Quader, Dreiecksprisma (Seiten a, b, c, Höhe h), quadratische Pyramide,
  Zylinder (nicht faltbar; Netz = Rechteck 2πr × h + zwei Kreise).
- Labor-Bereich „Körper & Netze": Eingabe in cm, 3D-Vorschau (Maler-Algorithmus,
  Drehen mit dem Finger), Falt-Regler/Animation, V und O zum Aufklappen.
- Strecken können gestrichelt sein (`d: 1`): Zeichnen, Speichern, QR-Link (Feld am Ende),
  PDF (`setLineDash` → `d`-Operator).

## Sprachförderung (0.10.0)

- Vorlesen (Web Speech API, nur wo vorhanden – im Android-WebView meist nicht): ganze
  Beschreibung („Vorlesen" in der Konstruktionsleiste) oder Schritt für Schritt beim
  Abspielen (Lautsprecher-Knopf, `S.speakSteps`); die Wiedergabe wartet, bis ausgesprochen
  ist; Punktnamen buchstabiert (`speechText`).
- Lückentext im PDF: `clozeSteps(steps, words)`, Fachwörter je Sprache in `clozeWords`,
  längste zuerst, nur ganze Wörter (ohne Lookbehind – iOS 15), Wortspeicher alphabetisch
  mit Anzahl.

## Prüfung 0.10.0 (zweite unabhängige Durchsicht)

- Speichern: höchstens 5 s Verzug; Hintergrund ohne Vorschaubild, Läufe zusammengefasst;
  Listener einmal; Löschen lässt das Blatt vorher los; spät startende Datenbank wird
  übernommen (`dbLateRecover`); Start weicht auf das nächste lesbare Blatt aus.
- Grenzen: beim Zeichnen (20 000 Objekte, lange Striche geteilt); gespeicherte Blätter
  werden gekürzt geladen (`sanitizeDoc(..., { stored: true })`), Importe bleiben streng.
- Leistung: Beschreibung mit Raster (`geoBefore`), Schnittpunkte mit Vorauswahl
  (bis 5000 Linien) und schrittweise beim Hinzufügen (`intersectionsAdded`),
  Zeichnen nur des sichtbaren Ausschnitts, Radierer mit Umriss-Vorfilter.
- Beschreibung: Senkrechte/Parallele nur, wenn am Geodreieck gezeichnet.
- Abgaben: Objekte aus Rückmelde-Links bereinigt; gleicher Name → Rückfrage.
- iOS-Import ohne Dateifilter; `file.text()`-Ersatz; kein `inset`.
- Android: `enableOnBackInvokedCallback="false"` (Zurück-Taste ab Android 16),
  `AndroidEdgeToEdge` aus; CI prüft beides.
- CI: Prüfkette in eigenem Job (Android), `persist-credentials: false`, `build.json` per jq,
  Privacy-Manifest nur der App ersetzen.
- Barrierefreiheit: Fokus in Fenster und zurück, `aria-pressed`, Richtungsnamen.
- CSP: `object-src 'none'; base-uri 'none'`.
- Offen/auf Gerät prüfen: Zurück-Taste Android 16, Ränder Android 15/16, iOS-Dateiauswahl,
  Vorlesen-Stimmen, `target=_blank` in den Rechtstexten.

## Bedienung nach dem ersten TestFlight (0.10.1)

- **Radierer:** Antippen = genau ein Objekt (`eraseTarget`: Punkte/Texte vor Linien),
  rot markiert bis zum Abheben. Wischen schneidet (`cutObject` → `cutSegment`, `cutArc`,
  `cutStroke`; Teile < `CUT_MIN` 0,8 mm fallen weg). Erstes Teil behält Kennung und
  Platz (`mod`), weitere direkt dahinter (`ins`); ein Wisch = ein `grp`-Eintrag.
- **Rückgängig:** neue Einträge `{t:'ins', items:[{obj,index}]}` und `{t:'grp', list}`.
- **Beschreibung:** Teilstücke einer Strecke (kollinear, gleiche Herkunft, Stoßenden
  unbenannt) und direkt folgende Bögen mit gleichem Mittelpunkt, Radius und `m.rs`
  bilden einen Schritt; Strecke wird als Ganzes beschrieben (`segUnion`), von bekanntem
  zu bekanntem Punkt als „Verbinde". Prüfung: `segCovered` akzeptiert Teilstücke.
- **Beschriftung ziehen:** Punkt-Werkzeug, Beschriftung greifen (`hitLabel`, gleiche
  Maße wie `drawPoint` über `labelBox`), Lage nach `labelDirFor` (8 Richtungen, erst ab
  10 Bildschirmpunkten Abstand); Antippen öffnet den Punkt.
- **Punkt verschieben:** langes Drücken (450 ms) auf einen Punkt mit `pointMovable`
  (frei gesetzt: kein Mittelpunkt, nicht auf Bogen/Strecke, kein `giv`/`plan`, kein
  Winkelscheitel); `pointMoveEntry` zieht Streckenenden mit; kein Einrasten beim Ziehen.
- **Lupe** (`drawLoupe`): beim Setzen mit dem Finger (nach Bewegung) und beim Verschieben,
  2×, über dem Finger bzw. seitlich am oberen Rand.
- **Stift-Modus:** Fingertipp ohne Bewegung öffnet Punkt/Text bzw. Beschriftung;
  ins Leere einmal Hinweis `msgFingerPans` (`S.fingerHint`).
- **Tastatur:** `fitToKeyboard` über `visualViewport`; bei offener Tastatur (> 80 pt
  verdeckt, Eingabefeld fokussiert) `body.kb` → Panels nur im sichtbaren Teil,
  `#dialogBody` scrollt. Android verkleinert selbst.
- Auf Gerät prüfen: Lupe/Verschieben mit dem Finger auf dem iPhone, Tastatur iPhone
  quer, Radierer-Markierung mit dem Pencil.

## Bilder, Sicherung, Ordner (0.10.2)

- **Bild-Objekt** `{type:'image', x, y, w, h, cr:[l,o,r,u], src, pw, ph, al}`: x/y/w/h = ganzes
  Bild in mm, `cr` = sichtbarer Ausschnitt in Anteilen (`imgRect`). Nur JPEG-Data-URL
  (`jpegFromDataUrl` liest Maße aus dem SOF, höchstens `IMG.maxChars` 6 MB, `IMG.maxPerDoc` 30).
  Einfügen: `shrinkImage` (Canvas, ≤ 1600 px, weißer Grund, JPEG 0,85 → kleiner bis 0,4).
- Gezeichnet zuerst (unter allem), Wiedergabe zeigt Bilder immer; `describe` überspringt sie,
  `encodeObjs` lässt sie weg (QR-Hinweis `msgQrNoImages`), Radierer: nur Antippen (Priorität
  nach Linien), nie Wischen.
- Bearbeiten (`imgSel`): Hand antippen wählt; Ecken = Größe (Gegenecke fest, Verhältnis bleibt),
  Kanten = `cr`, innen = schieben (`imgEditResult`), Leiste `#imgBar` (Blass/Löschen/Fertig).
- PDF: `PdfCanvas.imageObj` + `pdfImage` (Hex-verpacktes JPEG, `/ASCIIHexDecode /DCTDecode`,
  gleiche Bilder einmal) – Datei bleibt ASCII; coretest prüft mit qpdf und pdfimages.
- iOS: `NSCameraUsageDescription` (config.xml + beide `InfoPlist.strings`), CI-Schritt prüft.
- **Sicherung** `{format:'zirkelwerk-backup', v:1, docs, results}` (`makeBackup`, `readBackup`,
  `planRestore`: gleiche Kennung + Stand → übersprungen, anderer Stand → Kopie „(Sicherung)").
  Import erkennt Sicherungen (bis 150 MB). `S.lastBackup` für den Hinweis (`BACKUP_DUE_DAYS` 30).
  Wiederherstellen ohne Vollversion nur bis zur Blattgrenze (seit 1.0.4, siehe dort).
- **Ordner** = Feld `folder` am Blatt (`cleanFolder`, `folderList`, `sameFolder` ohne Groß/klein);
  Filter `sheetFolder`, neue/importierte Blätter landen im gewählten Ordner.
- **Text verschieben**: Text-Werkzeug auf vorhandenem Text → `tmove` (ein `mod`).
- Validator: doppelte Übersetzungsschlüssel, Körperschlüssel aus `BODY_KINDS`, Kamera-Texte.

## Körper und Würfelnetze (0.10.2)

- **Abwickler** `unfoldFaces(F, parent)`: konvexe 3D-Flächen + Faltbaum → Netz (Kantenabstände
  bleiben, Faltwinkel aus den Normalen). `foldNet` faltet jetzt Eltern vor Kindern, unabhängig
  von der Listenreihenfolge.
- `bodySolid`: Prisma/Pyramide über beliebigem Polygon (Mantel als Streifen bzw. Stern, Kegel als
  Fächer), Oktaeder (Fächer + untere Dreiecke), Kugel als Globus (`SPHERE_BANDS` = 13, ungerade:
  Äquator mitten im Rechteckband → gerade Linie), `BODY_SEG` = 36 für Zylinder/Kegel.
  `bodySmooth`: Gruppen gekrümmter Flächen (keine Facettenkanten in 3D und Schrägbild).
- `BODY_INT`: ganzzahlige Angaben (n: Prisma/Pyramide 3–8, Kugelschalen 8–16), nicht in mm.
- Netze aufs Blatt: Polyeder allgemein (Laschen = Ecken − 1), Kegel exakt (Kreisausschnitt
  `arcs`, Laschen am Bogen), Kugel nur Schalenumrisse (`approx`).
- **Würfelnetze**: `hexominos()` erzeugt die 35 Sechslinge, `cubeRolls` prüft durch Abrollen
  → genau 11 (`cubeNets`, Kreuz zuerst). `gridNet(cells, a, root)`, Wurzel `gridRoot` (meiste
  Nachbarn) – für Prüfung (`cubeFoldCheck`) und Darstellung gleich, sonst weichen sie bei
  2 × 2-Blöcken ab. Kästchennetze falten nach −z.
- Quiz (`bodyState.quiz`): halb Netze, halb nicht, zufällig gedreht/gespiegelt; nach der Antwort
  Faltung, doppelt belegte Flächen rot, offene Seiten gestrichelt (Würfelraum aus allen Flächen).
- **3D-Ansicht (0.10.3):** `foldNet` faltet zur Unterseite der Netzebene (−z). Die Ansicht
  spiegelt dann (`bodyFlip`, im Szenen-Cache), damit Körper aufrecht stehen; Blattzeichnungen
  nutzen weiter `bodyFaces` (eigene Ausrichtung). Drehung als Matrix `bodyState.view`
  (Welt → x rechts, y Tiefe, z oben), Wischen = `m3RotZ(dx)`/`m3RotX(dy)` von links, `m3Ortho`
  gegen Drift, Doppeltippen → `bodyViewReset` (`bodyViewHome`).
- Großansicht `#bodyFull` (Panel, Escape/Zurück schließt), Zoom `bodyState.zoom`, Farben
  `bodyState.colors` (seit 1.0.2: 0 aus, 1 Gegenseiten gleich, 2 kongruente Flächen gleich;
  gekrümmte Flächen einfarbig, `BODY_PALETTE`).
- Auf Gerät prüfen: Kamera beim Bild einfügen (iOS/Android), Großansicht iPhone, Faltleistung
  der Kugel mit 16 Schalen auf älteren iPads.

## Prüfkette

`node make-legal-pages.js`, `node validate.js`, `node coretest.js`, `node smoketest.js`, `./mutate.sh`.
CI: Node 22, Playwright 1.63.0 für den Ablauftest.

## Beim ersten CI-Lauf genau ansehen

- iOS: Schritt „Erzeugtes Projekt bestätigen" – Sprachdateien eingebunden?
  Gerätefamilie 1,2 (iPhone und iPad)? Falls cordova-ios die `.lproj`-Dateien nicht als
  Sprachvarianten einträgt, braucht es einen kleinen Hook.
- Android: deutscher App-Name in `values-de`. **Nie `cordova clean android` vor einer
  Prüfung:** es löscht alle `<resource-file>`-Kopien (cleanFileResources). Englischer
  Grundname steht bei cordova-android 15 in `values/cdv_strings.xml`.

## Aufgabenleiste und Großansicht (1.0.1)

- `#taskBar` mit `left`/`right` (aus `updateTaskBar`, Konstruktionsleiste berücksichtigt),
  `margin: 0 auto`, `width: fit-content`. Früher `left: 50%` + `translate` → höchstens halbe
  Breite, Text brach auf dem iPhone Wort für Wort um. Ablauftest prüft die Breite.
- Schmal: `flex-wrap`, `#taskText { flex: 1 1 240px }` → Text eigene Zeile, Knöpfe darunter.
- Großansicht der Körper ist immer hell: `.body-full-card` setzt die hellen Farbvariablen
  (sonst im dunklen Modus dunkle Schrift auf dunklem Knopf). Ablauftest prüft Kontrast ≥ 4,5.

## Vollversion / In-App-Kauf (1.0.0)

- Aktiv: `LIMITS_ACTIVE = true`, `IAP_ENABLED = true`, `cordova-plugin-purchase` fest 13.19.1
  (Validator: Schalter und Plugin passen zusammen; iOS-CI: `InAppPurchase.m` + StoreKit im Projekt).
- Produkt `de.zirkelwerk.app.vollversion`, nicht verbrauchbar. Ohne Prüfserver:
  `approved → finish` (Android bestätigt damit, sonst Erstattung nach 3 Tagen).
- Besitz in `localStorage['zw.full']`, gelesen beim Start (`Purchase.load`, auch ohne Cordova).
  **Einmal gekauft bleibt gekauft:** `refresh` setzt nur auf „gekauft", nie zurück
  (Start ohne Netz/Beleg noch nicht gelesen). Folge: Erstattungen behalten die Vollversion;
  zum erneuten Sandbox-Test die App löschen.
- Kaufknopf zeigt den Store-Preis (`btnBuyPrice`), gesperrt während Kauf/Wiederherstellen
  (`Purchase.busy`). Paywall „Ansehen" → Einstellungen, Kaufbereich in Sicht gescrollt.
- Kostenlos: alle Werkzeuge, Bilder, Texte, Farben, Wiedergabe und Kurzbeschreibung,
  3 Blätter, QR-Aufgaben öffnen und prüfen, Rückmeldung zeigen.
- Wiederherstellen aus einer Sicherung: bis 1.0.3 ohne Blattgrenze, seit 1.0.4 begrenzt (siehe dort).
- Ablauftest: Hauptteil als Besitzer (`zw.full = 1`), eigener Abschnitt für die kostenlose Fassung.

## 1.0.2 – Präsentieren, Teilen, dichte QR-Codes

- **Linkformat v2** (`zirkelwerk://s?v=2&z=…`, ebenso `r`): `packLink` = Deflate von
  [1][Varint Länge][JSON][Freihand]. Striche im JSON mit Platzhalter 0, Punkte binär
  (`packStroke`: `simplify` mit `QS_STROKE_TOL` 0,25 mm, Zehntel-mm, Differenzen, ZigZag-Varint).
  Eigenes `deflateRaw` (feste Huffman-Codes, LZ77 mit Hash-Ketten) und `inflateRaw` (alle
  Blocktypen, Grenze `QS_INFLATE_MAX` 1 MB) – synchron, ohne CompressionStream (iOS 15–16.3).
  `decodeObjs(rows, rd)`: kaputter Binärteil → dieser und alle folgenden Striche fallen weg.
  `LINK_V` = höchste lesbare Fassung (2). Aufgaben-Links bleiben `v=1`.
- **Auswahl** (`qrBest`): v1, wenn es mit Stufe M ≤ 22 passt (lesbar für 1.0.1), sonst der
  kleinste Code mit L ≤ 32. `showQr` nimmt Adresse oder fertige Wahl. Zu groß (`showSheetQr`):
  Meldung mit Zahl der Freihandstriche, „Ohne Freihandstriche teilen", „Als Datei exportieren".
  Rückmeldungen genauso (mit Zeichnung v1/v2, sonst ohne Zeichnung).
- QR-Anzeige: ganze Gerätepixel je Modul, CSS-Größe daraus (`cv.style.width`).
- **Teilen** (`openShareMenu`, `#btnShare` statt `#btnPdf`): QR, PDF, Datei, Video, Abgaben
  (der Aufgabe, falls das Blatt eine hat). Sperren prüfen die Funktionen selbst.
- **Präsentation** (`PRESENT`, `presentEnter/Exit`, Vollversion `canPresent`): `body.present`
  (`--top-h: 0`, Kopfleiste weg, Werkzeugleiste nur mit `present-tools`, überlagert das Blatt),
  `#presentBar`, `#presentCap` (Schritt groß, aus `presentUpdate` über `updatePbControls`).
  `boostFor(ctx)` = 1,7 nur für `ctxBase`/`ctxOver` (nie PDF/Vorschaubild; coretest setzt 1):
  Linien ≥ 2 px, Grau → fast Schwarz, Beschriftung/Kreuz größer, Text fett, Karo kräftiger;
  `labelBox` rechnet gleich. Deckende Linien nur – Marker bleiben. `S.presentBold` (Einstellung).
  Tippen ohne Bewegung in der Wiedergabe = `pbNext`; Bild ab/Pfeil rechts startet sie;
  Escape: erst Wiedergabe, dann Präsentation; Zurück-Taste beendet die Präsentation.
  Zeigestift: Geste `laser` vor allem anderen (auch in der Wiedergabe), Spur `LASER` in
  Bildschirmkoordinaten, 700 ms; Werkzeugwahl schaltet ihn aus.
- **Kongruente Flächen** (Kern `faceCongruenceGroups`): Folge (Seitenlänge, Innenwinkel) bis auf
  Startpunkt und Umlaufsinn, Längen relativ 1e-6; gekrümmte Gruppen je eine Klasse.
  `bodyFaceInfo` liefert `color` (Gegenseiten) und `congColor`; Quiz nutzt immer Gegenseiten.
  Knopfbeschriftung `bodyColors`, `bodyColors1`, `bodyColors2` (data-i18n wandert mit).
- **Bewertung** (`rateWin`, `rateMaybe`, `RATE_ENABLED`): `cordova-launch-review` 4.2.0
  (+ `cordova-plugin-device` 3.0.0, eigenes Privacy-Manifest), `LaunchReview.rating()`.
  Erfolge: Aufgabe richtig (Dialog mit OK geschlossen), Wiedergabe bis zum Ende (nicht beim
  Video). Fällig ab 3 Erfolgen, 3 Tage nach `S.rateFirst`, Abstand 120 Tage (`S.rateAsked`); nie
  bei Präsentation, Wiedergabe, Video, Geste, offenem Fenster. Validator: Schalter ↔ Plugin.
  Schul-Edition: `make-schule.js` setzt `RATE_ENABLED = false` und nimmt beide Plugins heraus
  (sonst StoreKit im Projekt → iOS-Workflow bricht ab).
- Auf Gerät prüfen: Bewertungsdialog (TestFlight zeigt ihn nie – erst im Store), Android
  In-App-Review (nur bei Installation aus Play), Lesbarkeit am Beamer, Zeigestift mit Pencil,
  Scannen von Version-32-Codes vom Beamer, CI-Build mit den zwei neuen Plugins.

## 1.0.3 – Parabelschablone, Xcode 27

- **Parabelschablone** `inst.parab` `{on, x, y, rot}` (Kern `PARAB` = half 30, depth 90, a 0,1,
  handle 62): lokal Scheitel im Ursprung, Kurve y = −x²/10 (mm), Kunststoff = Inneres bis
  y = −90. `parabNearestU` (Kubik 2a²u³ + (1 + 2a·py)u − px = 0, Newton von mehreren Starts –
  tief innen drei Lösungen), `parabHit` → u (begrenzt), s (> 0 außen), over (Überstand in x),
  `parabContains`, `parabPoint`, `parabStrokePts` (Schritt 0,25 mm, `simplify` 0,02 mm).
- Reihenfolge `INST_ORDER` = ruler, geo, parab, compass; `INST_FLAT` = Geräte mit Kanten.
  Alte Blätter (drei Einträge) behalten ihre Reihenfolge, parab kommt nach unten.
- `hitEdges` liefert für die Parabel `{kind:'parab', parab:true, u, s}` (Treffer nur bis 0,5 mm
  Überstand). Geste `pedge` (`beginParab/moveParab/finishParab`): Strich als gewöhnliches
  `stroke` (keine Schnittpunkte, keine Beschreibung). Einrasten `parabSnapU`: Fangpunkt nahe der
  Kurve, sonst u auf ganze mm. Punkt-Werkzeug über `pointPos` genauso. Verschieben: nur der
  Scheitel rastet (`snapInstPosition`), Drehung wie Geodreieck (um den Scheitel).
  Winkelanzeige `#chipParab` unter dem Scheitel. Icon `parab`, Texte `instParab`, `ariaParab`,
  `helpParab(T)`.
- **Markierung** `m = {via:'parab', p:[x, y, rot]}` (`parabMeta`: Scheitel auf 1/10000 mm, Drehung
  normalisiert auf 6 Stellen). `sanitizeObject` übernimmt sie nur, wenn alle Punkte auf dieser
  Parabel liegen (`parabMetaOk`, 0,3 mm – QR v2 rundet auf 0,1 mm), Planfigur geht vor. Radierer-
  Teile behalten sie (`cutPiece`). Ältere Versionen verwerfen sie → gewöhnlicher Strich.
- **Beschreibung:** Schritt `parab` (nur deckend, Marker = kein Schritt), Teile mit gleichem `p`
  ein Schritt, später benannter Scheitelpunkt gehört dazu. Texte `d_parab(U)(Up|Down)`,
  `s_parab`, `s_vertex`; oben = Drehung 0 (Bildschirm-y nach unten). Lückentext-Wörter ergänzt.
- **Wiedergabe:** `pbPhases` → `pbMovePhase('parab', parabInstOf(m))`, dann der Strich (über der
  Schablone gezeichnet, wie Strecken über dem Lineal). `PB.inst.parab`.
- **Links nacheinander** (`linkQueue`, `drainLinks`, `linkBusy`): vorher überschrieb ein zweiter
  Link `pendingLink`, und zwei gleiche liefen parallel (doppeltes Blatt). Bewusst ohne Zeitsperre
  (zweites Scannen einer Rückmeldung soll die Rückfrage zeigen). Höchstens 20 in der Schlange.
- `parabSnapU`: Vorfilter der Fangpunkte (Kasten um den Stift) – vorher Newton für jeden Punkt.
- **Übungen** (`EX_GROUPS` geo/compass/parab, `EX_KINDS` xlen, xsenk, xpar, xwin, xcirc, xcopy,
  xhex, xnorm, xshift, xdown, xpoint; `EX_TASKS` in `GEO_TASKS` eingehängt, `FIX_KINDS` =
  Grundkonstruktionen + Übungen, `taskBase` für xsenk → senk). Je Art: keys, valid, random,
  start, solution, params (Werte mit Einheit für Texte, `exFmt`), check(g, mine) → issues
  `ex_*` (Texte `chk_ex_*`, Kurzform `res_ex_*`, Diagnosen `why_ex_*`), Hilfe `hint_<art>`,
  Titel `ex_<art>`, Anleitung `guide_<gruppe>`. Parabel-Prüfung `exCheckParab`: Scheitel ±1 mm,
  Drehung ±2°, mindestens x = ±2 cm um den Scheitel, gespiegelter Scheitel → `ex_sign`.
  Koordinatensystem `exAxes` (Achsen, Striche, Texte mit `m.giv`; sanitize behält giv jetzt auch
  bei Text und Strich). Gegebene Parabel (xpoint) = Strich mit giv + Parabel-Markierung.
- Labor: Reiter `labMode_ex` (vorne), `labState.exGroup/exKind/exGiven`, `labRenderEx`,
  `labDrawPreview`. Ohne Vollversion: `openLab` → Übungen, übrige Reiter `.locked` → Paywall,
  QR-Code einer Übung gesperrt (`labQr`). `labSelf` blendet das Gerät ein (xpoint: Punkt-Werkzeug).
- Blattgrenze `countSheets()`: ohne Blätter mit Übungs-Aufgabe und ohne `exDemo`
  (Vorführung/Lösung einer Übung; beim nächsten Mal gelöscht, offenes Blatt vorher losgelassen
  wie in `deleteSheet`). Kopie eines Blatts: `exDemo = false`.
- Links: Übungen als `v=3` (`LINK_V_TASK` = 3 nur für a-Links; Blätter/Rückmeldungen weiter
  `LINK_V` = 2) → ältere Apps melden „neuer“.
- Fortschritt/Hilfen (`taskProgress`, `stepDone`): Parabelstriche zählen; Scheitelpunkt (say `xS`)
  gilt auch als erledigt, wenn eine Parabel dort ihren Scheitel hat.
- Wiedergabe: Objekte der Ausgangsfigur (`m.giv`) erscheinen sofort, ohne Gerät.
- Parabel-Scheitel rastet auf Karo (5 mm) ein, wenn kein Fangpunkt näher ist.
- **iOS-Build mit Xcode 27:** `runs-on: xcode-27` (GitHub benennt die macOS-Abbilder seit
  Xcode 27 nach der Xcode-Fassung), Auswahl nur fertiger Fassungen `Xcode_27.<n>.app`, SDK ≥ 27
  geprüft. Apple: ab April 2027 Pflicht; mit dem 27er-SDK startet nur, wer den
  Szenen-Lebenszyklus nutzt. cordova-ios 8 hat `SceneDelegate` (Weiterleitung geöffneter Links
  an `handleOpenURL`); 8.2.0 liefert Kaltstart-Links erst nach dem Laden der Seite – mit 8.1.1
  gingen sie verloren (apache/cordova-ios #1671), QR-Code bei geschlossener App öffnete nur die App. CI prüft
  `UIApplicationSceneManifest` mit Scene-Delegate, ein Fenster, `openURLContexts`.
- Auf Gerät prüfen: Start unter iOS 27 (TestFlight), QR-Code bei geschlossener App (Kaltstart),
  Teilen-Blatt und Bewertungsdialog unter Szenen, Parabel mit Pencil und Finger.

## 1.0.4 – Vollversion sichtbarer, Blattgrenze der kostenlosen Fassung

- Anlass: viele Downloads, wenige Käufe. Zirkelwerk hat keinen Knopf „Blatt leeren“ – geleert wird
  durch Wegradieren/Rückgängig oder Löschen + neues Blatt. Das bleibt erlaubt.
- **Schlösser** (`.locked`, CSS `::after` 🔒; `.tb.locked` als kleines Abzeichen): feste Knöpfe in
  `LOCKED_BUTTONS` → `updateLocks()` (beim Start und in `refreshSettingsUI`, also auch nach dem
  Kauf); Menüs über `openDialog`-Knopf `locked: true` (Klasse + aria-label „… (Vollversion)“).
  Gesperrt bleibt alles über die `can…`-Funktionen; das Schloss ist nur Anzeige.
- **Hinweis „Blätter aufheben?“** (`keepHintEvent`/`keepHintMaybe`, Texte `keepHint*`): Anlässe =
  Blatt wird leer, nachdem es seit dem Laden ≥ `KEEP_PEAK` (5) Objekte hatte (`peakObjects` in
  `contentChanged`, gesetzt in `loadDoc`), oder `deleteSheet` eines gezählten Blatts mit Inhalt.
  Kern `keepHintDue(n, at, now)`: ab dem 2. Anlass, dann höchstens alle 30 Tage (`KEEP_HINT`).
  Einstellungen `keepHintN`, `keepHintAt`. Nur kostenlos, nie bei Präsentation/Wiedergabe/Video/
  Geste/offenem Fenster/Hintergrund. „Ansehen“ → `openPurchase()`.
- Kern: `sheetCounts(d)` (zählt mit: kein `exDemo`, keine Übung als Aufgabe) – einzige Regel,
  `countSheets()`, `newSheet`, Kopieren, Import, Aufgabe entfernen und Wiederherstellen nutzen sie.
  QR-Blätter und Nicht-Übungs-QR-Aufgaben werden ohne Prüfung angelegt, zählen danach aber mit.
- `sanitizeDoc` behält `exDemo` nur mit `{ stored: true }` – Importe, Sicherungen, Links nie.
- **Aufgabe entfernen** (`removeTask`): würde ein Übungsblatt dadurch mitzählen → `canAddSheet`,
  sonst Paywall `taskRemove`.
- **Wiederherstellen** (`limitRestore(plan, free)` im Kern): ohne Vollversion `free` = 3 − gezählte
  Blätter; nicht zählende immer, zählende Originale vor Kopien, neueste zuerst; `left` → Text
  `restoreLimit` und Knopf „Ansehen“ (`openPurchase`). Abgaben immer. Ersetzt die Entscheidung
  „Wiederherstellen prüft die Grenze nicht“ (gekauft → erst Käufe wiederherstellen).
- Bewusst offen: Erstattung behält die Vollversion (`zw.full`), Leeren eines Blatts ist erlaubt.
- Zu entscheiden: QR-Blätter/-Aufgaben zählen nach dem Öffnen mit (3c sagt „zählen nicht“).
- Ablauftest: Wächter 8 Minuten; Funktionen, die eine Paywall öffnen können, nur anstoßen und
  mit Zeitlimit auf den Zustand warten – sonst hängt eine Mutation, statt zu scheitern.

## 1.0.6 – Auswahl, Als Bild, Koordinatensystem (1.0.5 nur TestFlight)

- Anlass: Wunsch einer Lehrkraft (Gymnasium) – Gezeichnetes markieren und verschieben, Bereich als
  Bild z. B. in Notability, Vorlage mit skalierbarem Koordinatensystem.
- **Entscheidungen:** Auswählen/Verschieben/Duplizieren/Löschen kostenlos (Werkzeug), „Als Bild“
  (`canExportImage`) und Koordinatensystem (`canUseAxes`) Vollversion. Achsen getrennt einteilbar.
- **Werkzeug `select`** (in `ENUMS.tool`, Knopf nach dem Radierer). Kern: `normRect`,
  `selectableObj` (mit Aufgabe: `m.giv`/`m.plan` fest), `objectInRect` (Umriss `boundsOf` ganz im
  Rechteck, Toleranz 1 mm), `selectInRect`, `translateObject` (Kopie; Parabel-`m.p` wandert mit),
  `moveSelectionEntry` (ein `mod`; Bogen mit `rs` „taken“ → `set`, wenn |AB| ≠ r danach – auch
  nicht ausgewählte Bögen), `duplicateObjects` (ohne Kennung).
- **Freihand (Standard, wie „Freeform“ in Notability)** – Wunsch von F. Dirmeier: `S.selMode`
  'free' | 'rect' (Einstellung, `ENUMS`), zweites Antippen des Werkzeugs schaltet um (Hinweis
  `msgSelFree`/`msgSelRect`, Symbol `lasso`/`select` über `updateSelModeIcon`, auch in
  `applyLanguage` für das aria-label). Kern: `insidePoly` (gerade/ungerade, auch nicht konvex),
  `nearPolyEdge`, `objectSamples` (Punkte alle 1 mm, höchstens 400; Strich ausgedünnt + Ende;
  Text/Bild: vier Ecken), `objectInPoly` (alle Prüfpunkte drin oder ≤ tol am Rand),
  `selectInPoly` (Vorfilter über den Umriss der Schleife; < 3 Punkte → nichts). Schleife ist
  offen erlaubt (Ende ↔ Anfang). Geste `marq` mit `free`/`path` (Punkte ab 1,5 Bildschirmpunkten,
  über 4000 ausgedünnt), Zeichnung gefüllt und gestrichelt.
- App: `selIds`/`selSet`, `setSelection`, `pruneSelection` (in `contentChanged`), Leiste `#selBar`
  (Zahl, Als Bild, Duplizieren, Löschen, Fertig; breit wie `#taskBar`, Zahl unter 500 px aus).
  Gesten `marq` (Rechteck; ohne Bewegung = Antippen → `eraseTarget` über wählbare Objekte) und
  `smove` (im Rahmen `inSelBox`, mind. 44 pt Greiffläche; live ersetzt, Abbruch stellt her).
  Reihenfolge in `startGesture`: Bild-Bearbeitung → Zirkel → Gerätekörper → Auswahlrahmen (auch
  Finger im Stift-Modus) → Finger = Blatt (Tipp wählt, `fingerTap`) → Rechteck.
  Einrasten beim Verschieben: erster Punkt bzw. erstes Streckenende der Auswahl auf Fangpunkte der
  übrigen Objekte (bis 3000), sonst Karoecke (halbe Fangweite). Zirkel-`pid` in verschobenem Punkt
  → gelöscht. Hervorhebung über `drawObjects(..., selSet)`, Rahmen und Griff in `drawSelFrame`.
  Aufheben: anderes Werkzeug, Escape, Fertig, Blattwechsel, Wiedergabe; Entf/Rücktaste löscht.
- **Als Bild:** `selectionCanvas(objs, grid)` – 12 px/mm, höchstens 4096 px je Seite und 16 Mio.
  Pixel (iOS-Grenze), Rand 3 mm + Strichbreite + Platz für Beschriftung; Karo im Weltraster oder
  durchsichtig. Bilder vorher laden (`imagesReady`). Ausgabe über `deliverFile` (Teilen-Blatt:
  „Kopieren“, „Bild sichern“, Notability). Browser: `navigator.clipboard.write` mit Promise im
  `ClipboardItem` (Safari), sonst Download. Bewusst kein Zwischenablage-Versuch in Cordova.
- **Koordinatensystem:** Kern `axesSpecError` (num, step, order, zero, ticks ≤ 200, long ≤ 2 m;
  Strichabstand nur `AXES_MM` 5/10/20 mm → Striche auf dem Karo), `axesNum` (Stellen wie die
  Einteilung, „−“), `axesObjects(s, ox, oy, lang)` – Strecken (via ruler) und Texte, alle
  `m = {giv, ax}`; beschriftet wird jeder 1./2./5./10. … Strich, je nach Platz. `withGiv` und
  Text-Bereinigung behalten `ax`; QR-Links tragen es mit (ältere Apps: „Ausgangsfigur“).
  Beschreibung: aufeinanderfolgende `giv` mit gleichem `ax` = ein Schritt `given` mit `st.ax` →
  `d_axes`/`s_axes`. Auf freien Blättern sind die Achsen wähl- und verschiebbar.
- Dialog (`openAxesDialog`, „Meine Blätter → Koordinatensystem“, Schloss über `LOCKED_BUTTONS`):
  Formular in `dialogExtra`, Fehler → Hinweis und Dialog erneut mit den getippten Werten
  (`axesRawForm`), letzte Werte in `axesLast` (Sitzung). „Neues Blatt“ (`axesNewSheet`, prüft die
  Blattgrenze, Ursprung (0|0), Ansicht eingepasst) oder „In dieses Blatt“ (`axesInsertHere`: als
  `ins` an Index 0 → unter der Zeichnung und erster Beschreibungsschritt; Ursprung auf Karoecke,
  verkleinert die Ansicht nur, wenn nötig).
- **TestFlight-Rückmeldung (Pencil):** Langes Drücken auf nicht verschiebbaren Punkt
  (`pointMovable` falsch) → Geste `held` (Hinweis `msgPointFixed`, Ziehen tut nichts, Loslassen
  ohne Ziehen öffnet den Punkt); vorher setzte das anschließende Ziehen einen neuen Punkt.
  `drawMoveRing` beim Verschieben (Lupe gibt es nur für den Finger). Dialog: `input.noFocus` +
  `coarsePointer()` (nur `pointer: coarse`, nicht any-pointer) → keine Tastatur von selbst im
  Punkt-Fenster; `dialogBlurOutside` (pointerdown im Dialog außerhalb von Feldern) und Blur in
  `finishDialog` gegen stehenbleibende iOS-Tastatur. Hinweiszeile `dlgPointMove`.
- Parabelschablone hat weiter 1 cm Einheit – passt nur bei Strichabstand 1 cm und Wert 1.
- Auf Gerät prüfen: Teilen-Blatt mit PNG (iPad-Popover, „Kopieren“, Notability), Speicher bei
  großen Auswahlen auf älteren iPads, Auswahl mit Pencil und Finger, Formular mit Tastatur iPhone.

## Offen

- Kauf auf echtem Gerät mit Sandbox-Konto testen (Kaufen, Abbrechen, Wiederherstellen, Neustart offline).
- Store-Texte, Bildschirmfotos, Vorschauvideos, YouTube-Video.
