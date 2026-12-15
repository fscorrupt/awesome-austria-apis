# Mitmachen (Contributing)

Vielen Dank für dein Interesse an **Awesome Austria APIs**! Pull Requests und Hinweise auf neue oder geänderte APIs sind jederzeit willkommen.

## Aufnahmekriterien

Neue Einträge sollten folgende Kriterien erfüllen:

1. **Österreich-Bezug:** Die API oder Open-Data-Quelle deckt Österreich ab (Bund, Länder, Gemeinden oder überregionale Dienste mit expliziten Österreich-Daten).
2. **Kostenlos nutzbar:** Der Zugriff ist kostenlos möglich (entweder komplett offen oder über einen kostenfreien API-Key / ein kostenloses Entwicklerkonto).
3. **Aktiv & dokumentiert:** Der Endpunkt ist erreichbar und öffentlich dokumentiert (oder eine maschinenlesbare Open-Data-Quelle wie GTFS, GeoJSON, CSV, XML, WFS/WMS).
4. **Direktlinks verwenden:** Keine URL-Shortener (`t.co`, `bit.ly` etc.) – bitte immer die direkte API- oder Dokumentations-URL angeben.
5. **Auth & Format angeben:** Klar angeben, ob ein API-Key/Login erforderlich ist und welches Format bzw. Protokoll verwendet wird.

## Tabellenformat in der `README.md`

Bitte füge neue Einträge in die passende Kategorie im folgenden Markdown-Tabellenformat ein:

```markdown
| **Name der API** | Kurze, prägnante Beschreibung | [anzeigetext](https://beispiel.gv.at/api) | Keine / Gratis API-Key | REST / JSON |
```

Spaltenübersicht:

- **Name:** Offizieller Name des Dienstes (fett formatiert).
- **Beschreibung:** Ein kurzer Satz zum Inhalt/Nutzen.
- **Endpunkt / Doku:** Direkter Link zur Dokumentation oder zum API-Endpunkt.
- **Auth:** `Keine`, `Gratis API-Key`, `Gratis Login` o. Ä.
- **Format / Hinweis:** z. B. `REST / JSON`, `GTFS`, `WFS / GeoJSON`, `CSV / XML`.

## Vorschläge & defekte Links per Issue melden

Du möchtest keinen eigenen Pull Request erstellen? Nutze gerne unsere Issue-Vorlagen:

- **Neue API vorschlagen:** [Issue erstellen (`new-api`)](https://github.com/fscorrupt/awesome-austria-apis/issues/new?template=new-api.yml)
- **Defekten Link oder Änderung melden:** [Issue erstellen (`broken-link`)](https://github.com/fscorrupt/awesome-austria-apis/issues/new?template=broken-link.yml)
