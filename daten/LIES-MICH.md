# DiaKompass – Inhaltsdaten (`daten.json`)

Diese Datei enthält **nur Inhalte, keinen Programmcode**. Die Android-App lädt sie täglich von hier
(`raw.githubusercontent.com/.../main/daten/daten.json`), die Claude-Version von DiaKompass hat eine Kopie
als Datei `daten.json`. Neuere Daten (`stand`) ersetzen ältere.

## Aufbau (schema 1)
| Feld | Inhalt |
|---|---|
| `schema` | immer `1` |
| `stand` | Datum der letzten inhaltlichen Änderung, `JJJJ-MM-TT` – **bei jeder Änderung erhöhen** |
| `geprueft` | Datum der letzten Prüfung, `JJJJ-MM-TT` |
| `kassen.stand` | Text vor dem Link zur GKV-Krankenkassenliste unter dem Kassenvergleich |
| `kassen.liste[]` | eine Kasse: `n` Name, `t` Art (Ersatzkasse, AOK, BKK, IKK, Knappschaft, LKK), `z` Zusatzbeitrag in % als Text mit Komma (z. B. `"2,69"`), `g` Gebiet (`bundesweit`, Bundesländer mit `, ` getrennt oder `nur für Mitarbeitende`), `d` DMP-Angebot, `db` Prämie für DMP-Teilnahme, `b` Bonusprogramm, `x[]` besondere Diabetes-Angebote, `top` true = große Kasse ausführlich |
| `kassen.gleich[]` | Leistungen, die bei allen Kassen gleich sind |
| `leistungen.stand` | Stand der Leistungsübersicht (`TT.MM.JJJJ`) |
| `leistungen.themen[]` | `id`, `title`, `text`, `tip` |
| `leistungen.hinweise[]` | allgemeine Hinweise unter der Übersicht |
| `aktuelles[]` | Meldungen „Neu & geändert“: `id` (eindeutig), `datum` (`JJJJ-MM-TT`), `kategorie` (Krankenkasse, Leistungen, Medikamente, Hilfsmittel, Recht, Leitlinie, App), `titel`, `text`, `quelle` (https-Link), `quelleName` – höchstens 40 Einträge, neueste zuerst |

Regeln: nur belegte Fakten mit Quelle, keine Therapie- oder Dosisempfehlungen, sachlich und neutral, Texte in Du-Form.
Die App prüft den Aufbau; ungültige Daten werden ignoriert.
