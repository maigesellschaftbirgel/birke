# birke

Website der Maigesellschaft Birgel e.V., gebaut mit Next.js, Tailwind CSS und daisyUI.

## Lokal starten

Voraussetzung ist Node.js 24 (siehe `.nvmrc`).

```bash
npm install
npm run dev
```

Danach läuft die Seite unter [http://localhost:3000](http://localhost:3000) und aktualisiert sich bei jeder Änderung.

## Prüfen und bauen

```bash
npm run lint
npm run build
npm start
```

`npm run build` erzeugt eine statische Website im Ordner `out/`, die auf jedem normalen Webspace läuft. `npm start` zeigt diese fertige Version lokal an.
