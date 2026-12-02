# KuGiS Aktive – Handball Web-App

Die App zeigt Spielplan, Ergebnisse und die Platzierung der jeweils ausgewählten KuGiS-Mannschaft. Die Datenquelle ist Handball4all.

## Änderungen gemäß schriftlicher Freigabe von Handball4all

- Ausschließlich Spiele der ausgewählten KuGiS-Mannschaft werden angezeigt.
- Die Tabelle zeigt nur die eigene Mannschaftszeile/Platzierung.
- Pro Seitenaufruf erfolgt höchstens ein direkter, clientseitiger Abruf bei Handball4all.
- Beim Wechsel der Mannschaft wird die Seite mit einem Team-Parameter neu geladen; damit beginnt ein neuer Seitenaufruf und es erfolgt genau ein Abruf.
- Kein automatischer Hintergrundabruf oder wiederkehrender Timer.
- Kein Proxy, Cloudflare Worker oder Drittanbieter-Fallback.
- Keine dauerhafte Speicherung von Handball4all-Spiel- oder Tabellendaten.
- Keine Spielberichtsauswertung, Spieler- oder Torschützenstatistik.
- Kein eingebetteter Live-Ticker. Das Live-Center verlinkt auf den offiziellen Handball4all-Ergebnisdienst.
- Kalender-Abos und die automatische Handball4all-Kalendergenerierung sind entfernt, da sie nicht Bestandteil der Freigabe sind.
- Handball4all wird als Quelle genannt und verlinkt.

## Technische Hinweise

- `index.html`: App und einmaliger Browserabruf
- `manifest.webmanifest`: Web-App-Installation
- `sw.js`: Cache ausschließlich für statische App-Dateien; keine Sportdaten, Kalender oder Handball4all-Antworten werden gespeichert
- GitHub Pages wird bei Änderungen an `main` veröffentlicht
- Der direkte Abruf kann je nach Browser-/CORS-Konfiguration blockiert werden. In diesem Fall verweist die App auf den offiziellen Ergebnisdienst; es wird kein Proxy als Umgehung eingesetzt.

Die Genehmigung von Handball4all ist widerruflich und gilt längstens bis 30.06.2027. Bei Widerruf muss die Nutzung unverzüglich eingestellt werden.
