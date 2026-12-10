# TRIAGE — uncommitted Arbeitsbaum

Stand 2026-11-16. Mission `M-20261116T183514-dc03eccb`, Contract v1
(`sha256:44cf1c76…`), Session `S-20261116T183523-3de9f35a` (Läuft bis 19:05Z).
Grundlage: vier unabhängige Audits (git, projekt, ui, prozess, scope) plus eigene
Nachprüfung. Nichts in dieser Datei ist eine Empfehlung zum Löschen ohne Owner-Ja.

## Baseline (vor jeder Änderung, `python -m pytest tests/ -q`)

```
4 failed, 23 passed
FAILED tests/test_bilanz.py::test_3_overfull_zensiert_und_ueberlaufquote
FAILED tests/test_kalibrierung.py::test_overfull_quote_gesamt
FAILED tests/test_kalibrierung.py::test_overfull_quote_je_farbe[green]
FAILED tests/test_kalibrierung.py::test_overfull_quote_je_farbe[white]
```

Alle vier sind Überlauf-Quotienten. Ursache ist in `AGENTS.md` §4.3 benannt und von
Samuel parkiert (Hypothese A3b). Kein Schwellenwert in dieser Datei wird angefasst.

## Einordnung je Datei

Legende: **behalten** = gehört in den kanonischen Stand · **drift** = behalten, aber
einzelne Aussage ist falsch · **parkieren** = außerhalb von `SCOPE.md`, nicht
committen, nicht löschen · **verwerfen** = Altlast, Owner-Freigabe zum Löschen nötig.

### Geändert (9)

| Datei | Klasse | Beleg |
|---|---|---|
| `src/modell.py` | behalten | `rate_fit` = MAE-Fit je Container; erreicht MAE 13,6 Pp. Owner-Entscheid 2026-11-16, `docs/grenzwerte.md:24-32` |
| `scripts/fakten.py` | **drift** | `+print("… Mittel <= 12.0 Pp …")` ist der zurückgezogene Grenzwert; `AGENTS.md` §4 sagt 14,0, `src/modell.py:37` sagt 14,0. Muss auf 14,0 |
| `tests/test_kalibrierung.py` | behalten | Deckt den neuen Schätzer ab; 3 der 4 roten Tests stammen hierher, nicht aus einem Regress |
| `AGENTS.md` | behalten | §3 A2 geprüft, §4 neue Zahlen + 14,0 mit Klassenschranke, §5 Parkierung V-4 |
| `docs/grenzwerte.md` | behalten | §1 Korrekturhistorie 12,8 → 13,6 → 14,0 offen dokumentiert, inkl. „post-hoc-Herkunft dokumentiert, nicht neu gerechtfertigt" |
| `docs/externe_parameter.md` | behalten | V-1…V-4 mit Quelle/Abruf/Unsicherheit; V-5 LKW nur als wirkungsloser Platzhalter deklariert |
| `README.md` | behalten | 4 Zeilen A6-Verweis, keine neue Zahl ohne Quelle |
| `docs/KINO_VERTRAG.md` | behalten | 2 Zeilen Jahreskonstanz, verweist auf `fakten.py` Abschnitt 10 |
| `sim/kino.html` | behalten | 2 Kommentarzeilen; stellt Build-Reproduzierbarkeit aus Vorlage+Engine wieder her |

### Untracked (14)

| Datei | Klasse | Beleg |
|---|---|---|
| `data/derived/kalibrierung.json` | behalten | Test-Seiteneffekt aus `tests/test_kalibrierung.py:169`; Belegdatei für den Grenzwert. Nur zusammen mit `modell.py` committen, sonst driftet sie |
| `data/derived/baseline_grenzwert.csv` | behalten | Baseline-Tabelle aus `docs/grenzwerte.md`, aus `lade_messungen()`, keine Modellraten |
| `docs/UPSTREAM_SEARCH.md` | **drift** | `:89-90` behauptet „Kein Feature-Code geschrieben", während `lkw_katalog.py`, `bilder_lkw.py`, `drehbuch_bauen.py`, `drehbuch_pruefen.py` und `data/derived/drehbuch/*.json` existieren. Aussage korrigieren oder Skripte entfernen |
| `Projek-Managment/` | behalten, **nicht committen** | HAI-Artefaktverzeichnis (`hai_health.artifact_dir`). Enthält absolute Pfade mit Nutzernamen (`history/accept_20261116T171723.json`). Ordnername „Managment" ist falsch geschrieben |
| `scripts/lkw_katalog.py` | **parkieren** | LKW-Kapazität steht namentlich in `SCOPE.md` „Nicht im Scope". `:44-46` Maße als „Naeherung fuer die maßstaebliche Skizze" — erfundene externe Zahl, `AGENTS.md` §1 |
| `scripts/bilder_lkw.py` | **parkieren** | Zeichnet LKW-Maße (`:65-110`), gleiche Begründung |
| `scripts/drehbuch_bauen.py` | **parkieren** | `:80` schreibt `volumen_m3` ins Drehbuch; Ladevolumen ist keine Zielzahl (§5) |
| `scripts/drehbuch_pruefen.py` | **parkieren** | Validiert nur das Drehbuch, existeiert also nur mit dem Creep |
| `data/derived/drehbuch/`, `drehbuch.schema.json` | **parkieren** | `gc23.json:14` `volumen_m3: 23.0` usw. |
| `bilder/lkw/arkm36.png`, `presse20.png` | **parkieren** | Binaries ohne Skript-Verweis im Commit; 3 LKW-PNGs sind bereits in `48f857f` committed (das ist der Prozess-Fehler, nicht dieser Baum) |
| `sim/kino_alt.html` | **verwerfen** | 181.404 B, alte Engine mit Warmlauf im `reset`, Tag-0-Harness ROT (41.455/82.217/125.824). Das sind exakt die Zahlen, die `NEXT_STEP.md:5` fälschlich `kino_test_neu.html` zuschreibt |
| `sim/kino_test_neu.html` | **verwerfen** | 185.476 B, ältere Kopie von `kino.html`; Engine-Kern bereits identisch zu `engine.js`, Tag-0-Harness GRÜN (0/0/0) |

## Was die Audits falsch hatten

Zwei Befunde halte ich nach Nachprüfung nicht:

1. **„Grenzwert nachträglich gelockert"** — die 12,0 → 14,0-Änderung ist ein
   dokumentierter Owner-Entscheid mit unabhängigem Anker (zeilengewichtete
   Klassenschranke 13,6 Pp, `fakten.py` §12.5 F, gemessen ohne den getunten
   Schätzer). 12,0 lag *unterhalb* der Schranke und war in der Modellklasse
   unerreichbar. `docs/grenzwerte.md:20-21` sagt das selbst.
2. **„Tag-0-Bug im Live-Stand"** — `origin/master:sim/kino.html` enthält
   `warmupPending` und liefert Tag 0 mit Füllsumme 0. Der Fix ist seit `1467fc7`
   draußen. Betroffen ist nur `kino_alt.html`, eine untracked Altlast.

Was bleibt: `test_3` **war** bei HEAD grün (13,74 % vs. 11,16 % = 2,58 Pp) und ist
durch den Schätzerwechsel rot geworden (19,2 % = 8,0 Pp). Das ist eine echte
Verschlechterung an genau dem Gate-Teil, der die Zielzahl schützt (§5: „höchstens
gleiche Überlaufquote"). Sie ist diagnostiziert und parkiert, aber nicht behoben.

## Commit-Sequenz

| # | Commit | Dateien | Risiko |
|---|---|---|---|
| 1 | `feat(model): rate_fit als clipping-bewussten MAE-Fit je Container` | `src/modell.py`, `scripts/fakten.py`, `tests/test_kalibrierung.py`, `data/derived/kalibrierung.json` | **Owner-Ja nötig**: macht `test_3` rot. Erst nach dem 12,0-Drift-Fix in `fakten.py` |
| 2 | `docs(model): Grenzwert MAE 14,0 mit Klassenschranke begruendet` | `docs/grenzwerte.md`, `data/derived/baseline_grenzwert.csv`, `AGENTS.md` (§4) | keins |
| 3 | `docs(model): A2-Jahreskonstanz belegt` | `AGENTS.md` (§3), `docs/KINO_VERTRAG.md` | keins |
| 4 | `docs(data): A6-Kammervolumen und V-4-Parkierung` | `README.md`, `docs/externe_parameter.md`, `AGENTS.md` (§5) | keins |
| 5 | `chore(sim): Kino-Kommentare reproduzierbar` | `sim/kino.html`, `sim/engine.js`, `sim/kino_vorlage.html` (falls Build-Diff) | keins |

`AGENTS.md` liegt in drei Commits (§3, §4, §5) → `git add -p` nötig.

**Nicht committen:** alles aus Klasse *parkieren* und *verwerfen*.
**Vorher:** `master` ist `ahead 1` (`ded50d6` unpushed, `git branch -vv`).

## Offen — nicht durch Agenten lösbar

1. **Project-Binding.** `~/.hai/core/projects.json` bindet
   `/Users/samuelfleig/Projects/prezero-clean` unter `project_id:
   computer-day-audit-2026` (falsche ID, gesetzt 17:17:20Z). Für `prezero-clean`
   existiert kein Eintrag, deshalb schlug `hai_bind_project` mit
   `unknown project_id` fehl. Die aktuelle Mission läuft mit `project_id: null`.
2. **Capacity-Window.** `~/.hai/CAPACITY_WINDOW.json` ist `enabled: true`, aber am
   **2026-11-14** abgelaufen und zeigt auf ein fremdes Projekt
   (`01_WORK/…/prezero-routing-hackathon-2026`). `hai_status` meldet deshalb
   `remaining_mission_capacity: 0` und `remaining_writer_capacity: 0`. Mission
   öffnen ging trotzdem, Writer-Lease nur mit `capabilities` — das ist Glück, kein
   Zustand.
3. **Kein `PLAN_VALIDATION_REPORT.md`** für die LKW/Drehbuch-Lane, obwohl
   `~/Projects/AGENTS.md` das Plan-Acceptance-Gate vor Build-Lanes verlangt.
4. **`NEXT_STEP.md`** ist veraltet: Schritt 1 (Tag-0) ist erledigt, Schritt 3
   (Fächeransicht) verletzt `AGENTS.md` §6 bei rotem Gate. Der Gegenvorschlag
   argumentiert mit dem zurückgezogenen 12,0 und ist damit ebenfalls zu
   korrigieren.

Nächster Schritt: Owner entscheidet über Commit 1, dann `NEXT_STEP` neu fassen.

## Nachtrag 2026-11-16, 18:47 — Kino-Bugfix veröffentlicht

Owner-Priorität im Chat geändert (Live-Demo muss laufen, keine Dauer-GPU-Last).
Contract per Recontract auf v2 erweitert, Mission `M-20261116T183514-dc03eccb`.

Zwei echte Fehler, beide in `sim/kino_vorlage.html` (Quelle von `sim/kino.html`):

1. **Seite komplett tot.** `:965` hatte `/^\\.\\//` statt `/^\.\//`. Der
   SyntaxError (`Unexpected token ','`) liegt im einzigen `<script>`-Block, also
   lief gar kein JavaScript. Die Seite zeigte nur statische HTML-Defaults; Slider,
   Tabs und „Kino starten" waren wirkungslos. Das war der Live-Zustand seit
   `ded50d6`.
2. **60 fps Leerlauf.** `if (!buehneCache) { schmutzig = true; fordertFrameAn(); return; }`
   forderte sich bei ausgeblendeter Bühne (`ring.clientWidth` 0) sofort selbst neu
   an — 60 rAF/s ohne einen Zeichenaufruf. Jetzt nur noch bei sichtbarer Bühne
   (`ring.offsetParent`); geweckt wird über `setzeAnsicht()` und den `resize`-Listener.

Nachweis (headless Chrome, CDP, gegen die Live-URL):

| Messung | vorher | nachher |
|---|---|---|
| JS-Exception | `SyntaxError` | keine |
| Frames im Stand (4 s) | 240 (60 fps) | **0** |
| Frames im Lauf (3 s) | – | 180 (60 fps) |
| Frames nach Pause (3 s) | – | **0** |
| Canvas | 0×0 | 674×674, gemalt |

Commit `f81f0cb` (genau `sim/kino_vorlage.html` + `sim/kino.html`), gepusht
`48f857f..f81f0cb`. GitHub Pages liefert byte-identisch
(`sha256:53622bb7…`). `node tests/test_sim_day0.js` grün, `pytest` unverändert
4 rot / 23 grün.

**Weiterhin offen:** Mission nicht abschließbar — `hai_proof` antwortet
`no project_path configured`, weil der Contract ohne `project_path` geöffnet
wurde und `hai_recontract` das Feld nicht kennt. Das ist derselbe Blocker wie
oben unter „Offen — nicht durch Agenten lösbar", Punkt 1.

## Nachtrag 2026-11-16, 18:50 — Arbeitsbaum gepusht

Die oben geplante 5er-Sequenz wurde als **zwei** Commits ausgeführt. Grund:
`AGENTS.md` trägt Änderungen an §3, §4 und §5 in einer Datei; sie auf drei
Commits zu verteilen hätte Hunk-Staging gebraucht, ohne dass der Gewinn die
Fehlerquelle wert war. Inhaltlich bleibt die Trennung erhalten (Code+Artefakt,
dann alle Doku).

```
eae182c feat(model): rate_fit als clipping-bewussten MAE-Fit je Container
c7e57e9 docs(model): Grenzwert 14,0, A2-Jahreskonstanz und A6-Kammervolumen belegen
```

Gepusht `f81f0cb..c7e57e9`. `pytest` danach unverändert 4 rot / 23 grün;
Live-Kino-Hash unverändert `53622bb7…`.

**Bewusst nicht committet** (weiter untracked, wie oben klassifiziert):
`scripts/lkw_katalog.py`, `scripts/bilder_lkw.py`, `scripts/drehbuch_*.py`,
`data/derived/drehbuch*`, `bilder/lkw/arkm36.png`, `bilder/lkw/presse20.png`,
`sim/kino_alt.html`, `sim/kino_test_neu.html`, `Projek-Managment/`,
`docs/UPSTREAM_SEARCH.md` (behauptet „kein Feature-Code geschrieben", während
die Skripte auf der Platte liegen — erst nach Bereinigung committbar).
