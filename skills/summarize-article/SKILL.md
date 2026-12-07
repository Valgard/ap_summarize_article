---
name: summarize-article
description: Use only when explicitly invoked via /summarize-article. Never auto-trigger.
---

# Artikel zusammenfassen

Verarbeite **{$ARGUMENTS}** — je nach Argument-Typ im passenden Modus.

## Modus-Erkennung

| Argument | Modus | Aktion |
|----------|-------|--------|
| URL (`http://…` / `https://…`) | **Neu erstellen** | Artikel abrufen, zusammenfassen und mit Originaltext speichern |
| Dateipfad (`.md`) | **Aktualisieren (Einzeldatei)** | Zusammenfassung und Originaltext neu generieren |
| Verzeichnispfad | **Aktualisieren (Batch)** | Alle MD-Dateien im Verzeichnis aktualisieren |

## Ablageordner

Der Ablageordner ist der Wert der Umgebungsvariable `ARTICLE_SUMMARIES_DIR`; ist sie nicht gesetzt oder leer, gilt `~/Documents/article_summaries/`. Per Shell auflösen, nicht raten:

```bash
echo "${ARTICLE_SUMMARIES_DIR:-$HOME/Documents/article_summaries}"
```

Beginnt der Wert mit `~`, das `~` durch `$HOME` ersetzen — in einer Variable expandiert die Shell es nicht. Existiert der Ordner noch nicht, vor dem Speichern mit `mkdir -p` anlegen.

## Abrufen

Zuerst WebFetch. Bei 403/401 einmal mit cURL nachfassen:

```bash
curl -sL -A "Mozilla/5.0" "<URL>"
```

## Vorgehen: Neu erstellen (URL)

1. **Abrufen** des Artikels (siehe *Abrufen*)
2. **Originaltext sichern:** Den abgerufenen Artikeltext (bereinigt um Navigation, Werbung, Footer etc.) für den `<details>`-Block aufbewahren
3. **Duplikat-Check:** Prüfen ob im Ablageordner bereits eine Datei für diesen Artikel existiert → falls ja, den User fragen: überschreiben, abbrechen oder neuen Slug wählen?
4. **Kernthese bestimmen** (siehe *Inhalt*), bevor der Rest geschrieben wird — Hauptteil und Fazit bauen auf ihr auf
5. **Schreiben** der MD-Datei im unten beschriebenen Format (inkl. Originaltext im `<details>`-Block)
6. **Speichern** nach `<Ablageordner>/{dateiname}.md`
7. **Länge prüfen** (siehe *Inhalt*) und bei Überschreitung kürzen

**Bei Zugriffsfehler** (Paywall, 403 + cURL-Fallback schlägt fehl): User informieren und abbrechen. Keine Teildatei auf Basis unvollständiger Inhalte erstellen.

## Vorgehen: Aktualisieren (Einzeldatei)

1. **Datei lesen** — bestehende Metadaten (Autor, Quelle, Datum) und Dateiname merken
2. **Quell-URL extrahieren** aus den Metadaten (`- **Quelle:** <URL>`)
3. **Artikel abrufen** (siehe *Abrufen*)
4. **Datei komplett neu schreiben** — Zusammenfassung und Originaltext auf Basis des aktuellen Artikeltexts neu generieren, im selben Format und mit denselben Schritten wie bei "Neu erstellen" (Kernthese bestimmen, Länge prüfen)
5. **Dateiname beibehalten** — den bestehenden Dateinamen nicht ändern

**Bei Zugriffsfehler:** User informieren, Datei unverändert lassen.

## Vorgehen: Aktualisieren (Batch)

1. **Verzeichnis scannen** — alle `.md`-Dateien auflisten
2. **User informieren** — Anzahl der zu aktualisierenden Dateien anzeigen, Bestätigung einholen
3. **Nacheinander aktualisieren** — für jede Datei den Einzeldatei-Ablauf (s.o.) durchführen
4. **Übersicht** — am Ende: wie viele aktualisiert, wie viele übersprungen (Zugriffsfehler etc.)

## Dateiname

Slug-Formel: **Kernbegriffe aus dem Titel + Quelle/Autor + Jahr**

- Lowercase, Bindestriche statt Leerzeichen
- Stoppwörter weglassen (a, the, my, going, into, of, …)
- Kein Datumspräfix, aber Veröffentlichungsjahr als Suffix (bei unbekanntem Jahr: weglassen)
- Beispiele:
  - "Spec-Driven Development" (ThoughtWorks, 2025) → `spec-driven-development-thoughtworks-2025.md`
  - "My LLM Coding Workflow Going into 2026" (Addy Osmani) → `llm-coding-workflow-addy-osmani-2026.md`
  - "No Coding Before 10am" (Michael Bloch, 2026) → `no-coding-before-10am-bloch-2026.md`

## Inhalt

Die Zusammenfassung arbeitet heraus, was der Artikel behauptet und womit er es begründet. Ihre Teile:

- **Kernthese:** die Behauptung des Autors — eine Aussage über die Sache, die zutreffen oder nicht zutreffen kann, mit ihrer wichtigsten Begründung. Prüffrage: Würde der Autor diese Sätze als seine Aussage unterschreiben?
- **Kernthese, wenn der Artikel selbst keine These aufstellt** (Chronik, Anleitung, Ankündigung, Dokumentation): die wichtigste Erkenntnis, die der Text belegt, als Aussage formuliert und mit „(aus dem Text abgeleitet)" am Ende gekennzeichnet.
- **Hauptteil:** trägt die Kernthese. Jeder Abschnitt liefert ein Argument, einen Beleg, ein Beispiel oder eine Einschränkung dazu; seine Überschrift sagt, was er beiträgt. Was ein Leser später nachschlagen will — Befehle, Einstellungen, Zahlen, Namen —, bleibt erhalten, auch wenn es die Kernthese nicht trägt. Alles Übrige schrumpft auf einen Satz.
- **Fazit:** zwei Absätze in fester Reihenfolge, wie in der Vorlage unten — erst der Schluss des Autors, dann die eigene Einordnung. Die Einordnung bewertet den Artikel aus seinem Text heraus; eine Aussage aus eigenem Wissen beginnt mit „Nach eigenem Wissen:".
- **Länge:** Kernthese und Hauptteil zusammen höchstens 30 % des Originals; Metadaten und Fazit zählen nicht mit. Nach dem Speichern messen:

  ```bash
  awk '/^## Kernthese/{z=1} /^## Fazit/{z=0} /^<details>$/{o=1} z{s+=NF} o{n+=NF} END{if(!n){print "kein Originaltext-Block"; exit 1}; printf "%.1f %% von %d Wörtern\n", 100*s/n, n}' "<Pfad der Datei>"
  ```

  Über 30 %: kürzen und neu messen; zuerst fällt, was weder die Kernthese trägt noch zum Nachschlagen dient. Hat das Original unter 500 Wörter, entfällt die Grenze.

## Format der MD-Datei

~~~markdown
# Originaltitel des Artikels

- **Autor:** Name des Autors
- **Quelle:** <URL>
- **Datum:** Veröffentlichungsdatum (z.B. "11. Februar 2026")

---

## Kernthese

Die Behauptung des Autors mit ihrer wichtigsten Begründung in 1-3 Sätzen (siehe *Inhalt*). Reiner Fließtext, keine Inline-Formatierung.

---

## {Überschrift, die sagt, was dieser Teil zur Kernthese beiträgt}

[Argument, Beleg, Beispiel oder Einschränkung. ###-Unterabschnitte, Bullet-Listen und Tabellen wo sinnvoll.]

## {Nächster Teil}

[Weitere Abschnitte, so viele die Kernthese braucht.]

---

## Fazit

**Autor:** Der Schluss, den der Autor selbst zieht. Zieht er keinen: „Kein eigenes Resümee."

**Einordnung:** Eigene Bewertung — wie tragfähig die Belege sind, was fehlt, welche Interessen der Autor hat, wofür der Artikel taugt.

---

<details>
<summary>Originaltext</summary>

[Vollständiger, bereinigter Artikeltext — ohne Navigation, Werbung, Footer, Cookie-Banner etc.]

</details>
~~~

### Originaltext-Block

- Der `<details>`-Block steht **nach dem letzten `---`-Trenner**, ganz am Ende der Datei
- **Bereinigung:** Nur den eigentlichen Artikeltext speichern — Navigation, Werbung, Sidebar, Footer, Cookie-Banner, Social-Media-Buttons etc. entfernen
- **Formatierung:** Den Text als sauberes Markdown aufbereiten (Überschriften, Absätze, Listen beibehalten), nicht als rohes HTML
- **Sprache:** Originalsprache des Artikels beibehalten (nicht übersetzen)
- **Typora-Kompatibilität:** Innerhalb des `<details>`-Blocks keine doppelten Leerzeilen verwenden — Typora splittet den Block sonst in separate HTML-Blöcke

### Verbindliche Format-Details

- **H1-Titel:** Immer der **Originaltitel** des Artikels (nicht übersetzen)
- **Überschriften `## Kernthese` und `## Fazit`:** Exakt so verwenden — keine Varianten ("Kernidee", "Fazit des Autors")
- **Metadaten-Format:** Ungeordnete Liste mit `- **Feld:** Wert` — keine Blockquotes, keine andere Formatierung
- **Metadaten-Reihenfolge:** Autor → Quelle → Datum
- **Quelle:** Nackte URL in spitzen Klammern `<https://...>` — kein benannter Markdown-Link
- **`---`-Trennlinien:** Nur zwischen den fünf Hauptblöcken: Metadaten / Kernthese / Hauptteil / Fazit / Originaltext — **nicht** zwischen den Abschnitten des Hauptteils
- **Unterüberschriften (`###`):** Erlaubt innerhalb der `##`-Abschnitte des Hauptteils für Untergliederung
- **Umlaute:** UTF-8 verwenden (ä, ö, ü, ß) — keine Umschreibungen (ae, oe, ue)

### Fehlende Metadaten

| Feld | Fallback |
|------|----------|
| Autor | `Unbekannt` — nicht die Domain oder Organisation einsetzen |
| Datum | Aus URL oder Meta-Tags ableiten, Format: "März 2025 (geschätzt)". Wenn nichts ableitbar: `Unbekannt` |

## Stilregeln

- **Sprache:** Deutsch, Fachbegriffe dürfen englisch bleiben
- **Ton:** Sachlich, nah am Original, aber eigenständig formuliert
- **Abschnitte** richten sich nach dem, was die Kernthese trägt — kein festes Schema
- **Tabellen** für strukturierte Vergleiche oder Auflistungen
- **Tiefe:** Ganze Sätze, die Begründungen mittragen, statt Stichworten. Länge: 20–30 % des Originals, höchstens 30 % (siehe *Inhalt*)
- Keine Emojis
