# birke

Website der Maigesellschaft Birgel e. V. Das Repo ist öffentlich: keine Zugangsdaten, privaten Kontaktdaten oder internen Informationen einchecken.

## Technik

- Next.js 16 (App Router), React 19, Tailwind CSS 4, daisyUI 5, Node.js 24 (siehe `.nvmrc`).
- Statischer Export nach `out/`, weil die Seite auf normalem Webspace läuft. Nichts einbauen, was einen Node-Server braucht, zum Beispiel Server Actions, Middleware/Proxy, dynamische Route Handler oder die Bildoptimierung von Next.js.
- ESLint bleibt auf Version 9 und TypeScript unter 6.1, bis die Lint-Plugins von Next.js neuere Versionen unterstützen.

## Befehle

```bash
npm run dev     # Entwicklungsserver auf http://localhost:3000
npm run lint
npm run build   # statischer Export nach out/
npm start       # fertigen Export lokal anzeigen
```

## Gestaltung

- Mobil zuerst gestalten, danach für größere Bildschirme erweitern.
- Alle Texte auf Deutsch.
- Farben und Schriftzuordnung stehen in `src/app/globals.css`. Diese Farben verwenden, keine neuen Werte in Komponenten festschreiben. Geladen werden die Schriften in `src/app/layout.tsx`.

## Ablauf

1. Es kommt ein Link zu einem Figma-Frame.
2. Den Abschnitt nachbauen.
3. Auf die Durchsicht in der Vorschau warten.
4. `npm run lint` und `npm run build` ausführen, beide müssen fehlerfrei sein.
5. Einen Pull Request pro Abschnitt öffnen.

Ohne Figma-Link nicht mit dem Design eines Abschnitts anfangen.

## Noch offen

Erledigte Punkte hier im selben Pull Request entfernen.

- Der Footer ist ein englischer Platzhalter.
- Impressum und Datenschutz fehlen.
- Menüpunkte und Social-Icons haben keine Links.
- „Teilen“ und „Alle im Kalender eintragen“ haben keine Funktion.
- Die Termine in `src/_assets/TEMP_DB/CALENDAR_EVENTS.json` sind noch von 2025.

## Social Media

- Instagram: https://instagram.com/maigesellschaftbirgel
- Facebook: https://facebook.com/p/Maigesellschaft-Birgel-eV-100083349758670

## Später geplant

- Bildergalerie nach Jahren mit Einzelansicht und Download.
