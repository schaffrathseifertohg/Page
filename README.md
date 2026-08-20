# Linkpage — Allianz Schaffrath & Seifert OHG

Statische Linkpage („Link in Bio") für Instagram, Facebook und TikTok.
Kein Build, kein Framework — eine HTML-Datei plus zwei Bilder.

## Dateien

```
index.html              komplette Seite (HTML, CSS und Skript in einer Datei)
favicon.svg             Allianz-Logo als Browser-Symbol
assets/banner.jpg       Agenturbanner im Kopfbereich
assets/fachagentur.png  Fachagentur-Plakette auf dem Ladescreen
ANLEITUNG.txt           ausführliche Schritt-für-Schritt-Anleitung
```

> Die ausführliche Anleitung inklusive GitHub-Konto, Upload und späteren
> Änderungen steht in **ANLEITUNG.txt**. Unten nur die Kurzfassung.

## Veröffentlichen (GitHub Pages)

1. Alle vier Dateien in das Repository `SocialPage` legen (Ordnerstruktur beibehalten).
2. Im Repository unter **Settings → Pages** als Quelle den Branch `main`, Ordner `/ (root)` wählen.
3. Die Seite ist danach unter `https://<benutzername>.github.io/SocialPage/` erreichbar.

Der Link kann direkt in die Profile bei Instagram, Facebook und TikTok eingetragen werden.

## Anpassen

Alles Änderbare ist in `index.html` kommentiert:

- **Farben** — ganz oben im Block `:root`. Die Werte stammen aus dem offiziellen
  Allianz Design System (`#003781` Allianz Blue, `#006192`, `#007ab3`, `#f86200`,
  `#3da556`, `#bd417f`, Grautöne `#414141`/`#767676`/`#ececec`).
- **Links** — im Abschnitt `LINKS`. Je Eintrag: `href` (Adresse), `.t` (Titel), `.s` (Unterzeile).
  Ein Eintrag lässt sich löschen, indem der ganze `<a class="link" …> … </a>`-Block entfernt wird.
  Die Reihenfolge der Einblendung steuert `style="--i:0"`, `--i:1`, … — beim Umsortieren einfach
  fortlaufend neu durchnummerieren.
- **Ladescreen** — der Abschnitt `LADESCREEN` im CSS sowie das Skript am Seitenende.
  Der Screen verschwindet, sobald alles geladen ist, frühestens nach 0,9 s und spätestens nach 3,5 s.
- **Bilder** — Dateien in `assets/` mit gleichem Namen ersetzen.

## Hinweise

- Dunkelmodus wird automatisch anhand der Systemeinstellung übernommen.
- Die Jahreszahl in der Fußzeile aktualisiert sich selbst.
- Ohne aktiviertes JavaScript wird der Ladescreen übersprungen; die Seite bleibt voll nutzbar.
