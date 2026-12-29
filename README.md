# Emil o’Clock

Bilderuhr für Kleinkinder (ab ca. 2 Jahren): Was ist jetzt, was kommt danach, wie lange dauert es noch, wer ist zu Hause und wer auf der Arbeit? Läuft als installierbare PWA, komplett offline.

## Was das Kind sieht
Zwei Seiten, dazwischen wird gewischt (oder unten auf Uhr bzw. Haus getippt). Nach 1 Minute ohne Berührung geht es zurück zur Uhr.

**Seite 1: Wie lange noch?**

| Bereich | Bedeutung |
|---|---|
| Große Uhr | Zeigt nur jetzt und die nächsten zwei Bilder. Sie sitzen am Rand dort, wo der rote Stundenzeiger ankommt, wenn es losgeht. Die farbige Fläche ist die Zeit bis dahin. |
| Straße „jetzt“ → „danach“ | Der Bagger räumt Steine weg. Großer Stein = 1 Stunde, kleiner Stein = 10 Minuten, immer gleich. Nachts sind es Sterne. |

**Seite 2: Wer ist wo, was kommt heute noch?**

| Bereich | Bedeutung |
|---|---|
| Haus, Krankenhaus, Kita, Autos | Wer ist zu Hause, wer arbeitet, wer kommt heute noch zu Besuch |
| Weg mit Bildern | Der Tag als Spielbrett. Das Fahrzeug steht bei „jetzt“, Erledigtes verschwindet bis auf das letzte Bild. Ein Kopf an einem Bild heißt: dann kommt diese Person. |
| Vorfreude-Schild | Besonderes in den nächsten Tagen, Monde = so oft noch schlafen |

Antippen verstellt nichts. Es zeigt und spricht nur, z. B. „Mama ist auf der Arbeit. Nach dem Mittagsschlaf kommt Mama wieder nach Hause.“ Wer eine Person oder ein späteres Bild antippt, sieht für 16 Sekunden den Weg und auf Seite 1 die Steine bis dahin.

## Uhr lernen in drei Stufen
1. **Ein Zeiger:** nur der rote Stundenzeiger, er wandert zu den Bildern
2. **Zwei Zeiger:** dazu der blaue Minutenzeiger; in der letzten Stunde schrumpft eine rote Fläche
3. **Ganze Uhr:** Minutenstriche und Digitalanzeige

## Eltern-Bereich
Schloss oben rechts **1,2 Sekunden halten**, dann PIN.

- **Tag:** Dienste und Besuche mit einem Tipp, Einträge ändern, „Nächstes startet in … Min.“ (schiebt den Rest mit), Vorschau mit Zeitregler, Tag kopieren
- **Woche:** Vorlage je Wochentag, Dienste mit eigenen Zeiten (auch über Mitternacht)
- **Bilder:** Personen und Aktivitäten mit Zeichnung, Emoji oder eigenem Foto, eigene Aktivitäten
- **Mehr:** Uhr-Stufe, alle Bilder an der Uhr (an/aus), Fahrzeug, Ton, Sperre, Plan ans andere Handy schicken, Sicherung

Der Eltern-Bereich sperrt sich nach 3 Minuten ohne Eingabe und beim Wegwechseln (ab 45 Sekunden) von selbst. PIN vergessen: Rechenaufgabe lösen, neue PIN festlegen.

## Datenschutz
Plan, PIN und Fotos liegen nur auf dem Gerät (localStorage, IndexedDB). Nichts davon kommt in dieses Repository. Beim Teilen steckt der Plan im Link hinter dem `#`; dieser Teil wird nicht an den Server übertragen. Fotos sind nur in der Sicherungsdatei enthalten.

## Installation
Seite in Chrome öffnen → Menü ⋮ → „App installieren“. Damit das Kind die App nicht verlassen kann: Android-Funktion „App anpinnen“ bzw. auf dem iPhone „Geführter Zugriff“ (Anleitung in der App unter Mehr → Sperre).

## Technik
- `index.html` – komplette App (Vanilla JS, eigene SVG-Zeichnungen, Web Audio, Sprachausgabe des Systems)
- `manifest.webmanifest`, `sw.js` (HTML network-first, Rest cache-first), `icons/`, `fonts/` (Andika, SIL Open Font License)
- Bei Updates `VERSION` in `sw.js` hochzählen.
- Test-Parameter: `?t=2026-12-30T14:20` startet die App mit dieser Uhrzeit.

## Legende
| Abkürzung | Bedeutung |
|---|---|
| PWA | Progressive Web App (installierbare Web-App) |
| PIN | Persönliche Identifikationsnummer |
| SVG | Scalable Vector Graphics (Vektorgrafik) |
| JS | JavaScript |
| HTML | Hypertext Markup Language |
| SIL | Herausgeber der Schrift Andika und ihrer freien Lizenz |
| IndexedDB | Datenbank im Browser, speichert Fotos lokal |
