Stand 2026-11-16, Mission "Simulations-Kino zeitbasiert machen" (M-20261116T162427-7c4ebd09). Ersetzt den vorherigen Vorschlag (Fächeransicht); Reihenfolge wie unten.

SCHRITT 0 — Recovery: Project-Binding der Mission + Writer-Kapazität (heute 0). Ohne das keine Schreibarbeit.

SCHRITT 1 — Tag-0-Bug, Fix A (Owner-Entscheid 2026-11-16): kino_test_neu.html auf die Engine aus sim/engine.js synchronisieren (stepDayCore/ensureWarmup, Warmlauf wird beim ersten Schritt nachgeholt). Tag 0 zeigt danach leeren Zustand, unabhängig von s und M. Regression: Harness /private/var/folders/cp/51bmm8v964s4mtd3ydyys65m0000gn/T/opencode/kino_tag0_harness_embedded.js muss gegen die extrahierte kino_test_neu-Engine GRÜN sein (heute ROT: Fuellsumme 41.455/82.217/125.824 bei s=5/10/20). Darstellung im Kino klar machen: "Startzustand leer, Warmlauf folgt im ersten Schritt". Vertragspflege: KINO_VERTRAG §1 Satz zum Nachziehen des Warmlaufs; Default-Lauf bleibt bit-identisch.

SCHRITT 2 — A2-Jahreskonstanz dokumentieren (Owner-Annahme bestätigt, Befund geprüft): fakten.py neuer Abschnitt "Saisonalität" mit exakt dem §6-Filter (Vorlauf: n=9.204, Monats-Mediane 0,955-1,062 relativ, kein Muster; Sa n=21 Rauschen); AGENTS.md §3 A2-Wortlaut "geprüft, kein Saisonalitätsmuster"; KINO_VERTRAG §1 ein Satz Jahreskonstanz.

SCHRITT 3 — Fächeransicht + Container-Fokus (Owner-Entscheid 2026-11-16, siehe Checkpoint 20261116T162427-Verlauf): Ansicht "container" zum Fächer schärfen (radiale Tiefe statt 9 px, Spalt zwischen Segmenten), Ring-Reihenfolge nach Füllrate absteigend (im UI benannt), neuer Modus "fokus" mit Auto-Fokus auf den gerade geleerten Ort, alle drei Kammern springen gemeinsam auf 0 (A1). Alles Darstellung (S), keine neuen Zahlen; Vertragsänderung KINO_VERTRAG §5; Abnahme §6 maßgeblich.

---
_Accepted via hai-mcp_
- at: 2026-11-16T17:17:23+0100
- reason: Owner hat 2026-11-16 im Chat zugesagt (ja) auf den NEXT_STEP-Vorschlag: Recovery, Tag-0-Fix A (Engine-Sync), A2-Saisonalitaet-Doku, Faecheransicht+Fokus in dieser Reihenfolge.
- gate: nonce
