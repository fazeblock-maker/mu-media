# Money Uncensored – Auto-Posting-Regeln

Diese Datei steuert die geplante Aufgabe, die zweimal pro Woche (Mo + Do) die Warteschlangen nachfüllt.
Stand der bereits geplanten Posts: `state.json` (nach jedem Lauf aktualisieren und pushen).

## Werkzeuge und IDs

- **Buffer** (Connector „Buffer“), Organisation `6b11417bea51624369ae3021`, Free-Plan: max. 10 geplante Posts pro Kanal.
  - Pinterest Wealthiq: Kanal `6b1142318541f09ecb2db7bd`
    - Boards (serviceId): Budgeting for Beginners `242561198619912478`, Debt Payoff Tips `242561198619912493`, Investing for Beginners `242561198619912484`, Money Mindset `242561198619912496`, Money Tips for Your 20s `242561198619912494`, Saving Money Tips `242561198619912492`
  - Pinterest Money Uncensored (moneyuncensoredd): Kanal `6b1142df8541f09ecb2dbe6b`
    - Boards (serviceId): Budgeting for Beginners `272890127360486672`, Debt Payoff Tips `272890127360489313`, Finance `272890127360431747`, Investing for beginners `272890127360431749`, Money Tips for Your 20s `272890127360489315`, Saving Money Challenges `272890127360489304`, Saving Money Tips `272890127360489312`
    - Achtung: „Money Mindset“ gibt es bei Money Uncensored nicht → stattdessen „Money Tips for Your 20s“.
  - TikTok moneyuncensored: Kanal `6b1142ad8541f09ecb2dbcaa` (nur Wochenend-Posts, `schedulingType: notification`)
- **Metricool** (Connector „Metricool“), blogId `8541409`, Free-Plan: **max. 20 Posts pro Kalendermonat**.
  - TikTok-Werktagsposts (Mo–Fr) mit `tiktokData.autoAddMusic: true`, `autoPublish: true`.
- **Bilder**: öffentliches Repo `fazeblock-maker/mu-media`, Ordner `library/`.
  - URL-Schema: `https://raw.githubusercontent.com/fazeblock-maker/mu-media/main/library/<ordner>/<datei>`
  - `library/tiktok/<Dateiname ohne .png>.jpg` (alle TikTok-Slides als JPEG, flach, Dateiname = Name aus dem Notion-Plan)
  - `library/pinterest-wealthiq/WQxx-....png`
  - `library/pinterest-moneyuncensored/set3-<nr>-....png`, `set4-<nr>-....png` (Notion „# Set 4“) bzw. `set2-<nr>-....png`
- **Notion** (Quelle für Texte, nur lesen, nichts löschen):
  - TikTok-Plan: Seite „Posting-Plan ab 3.12. (aktuell)“ `42b3d3c4-fbd6-81ae-9d36-fb6990117287`
  - Pinterest Wealthiq: Seite „Pinterest Wealthiq“ `4223d3c4-fbd6-80a4-bfd4-fd6e812ee737`
  - Pinterest Money Uncensored: Seite „Pin-Metadaten Set 2 moneyuncensored … + Set 3“ `4273d3c4-fbd6-811e-a3b3-f76131e2c61a`
  - Lu löscht Metadaten von geposteten Pins selbst. Was in Notion steht und nicht in `state.json` als „used“ steht, ist frisch.

## Pinterest-Regeln (beide Accounts)

- 2 Pins pro Tag, lückenlos ab dem Tag nach `scheduled_until`.
- Zeiten: Wealthiq 13:00 + 20:30, Money Uncensored 15:00 + 21:30 (Europe/Berlin), `mode: customScheduled`, `schedulingType: automatic`.
- Auffüllen, bis pro Kanal 10 Posts geplant sind (vorher mit `list_posts` status scheduled zählen).
- Wealthiq: pro Tag ein Budgeting/Saving-Pin + ein Investing/Debt-Pin (Regel aus Notion). Money Uncensored: Boards abwechseln.
- Titel, Beschreibung, Alt-Text und Board 1:1 aus Notion. Kein Link setzen (Landingpage existiert noch nicht).
- Bild-URL vorher mit HTTP-Request prüfen (muss 200 liefern). Fehlt das Bild in `library/`, Pin überspringen und im Bericht nennen.

### Testserie (läuft bis etwa Ende Januar 2027)

- Beide Notion-Seiten haben unten den Abschnitt „Testserie Dezember 2026“. Diese Pins haben eine andere Optik und werden gegen die normalen Pins getestet.
- **Jeder dritte geplante Pin je Kanal kommt aus diesem Abschnitt**, in der Reihenfolge der Seite; die anderen zwei Drittel wie bisher aus dem normalen Teil. Nie zwei Testpins hintereinander.
- Sind alle Testpins aufgebraucht, wieder nur normale Pins planen und das im Bericht erwähnen.
- Die Testpins im Bericht einzeln nennen (ID und Datum), damit Lu sie später wiederfindet.
- Auswertung frühestens 4 Wochen nach dem Posten. Neue Pins vorher nicht nach Impressionen beurteilen: Im Dezember kamen rund 95 % der Reichweite von Pins, die mindestens 2–3 Wochen alt waren.

## TikTok-Regeln (moneyuncensored)

- 1 Post pro Tag um 18:00 Europe/Berlin, nie zwei am selben Tag.
- **Mo–Fr → Metricool** (`createScheduledPost`, providers tiktok, `tiktokData.title` = Titel, `autoAddMusic: true`, privacy PUBLIC_TO_EVERYONE, media = Slide-URLs in exakter Reihenfolge).
  - Wenn das Monatslimit von 20 erreicht würde: diesen Werktag stattdessen wie einen Wochenendtag über Buffer-Benachrichtigung planen.
- **Sa + So → Buffer** TikTok-Kanal mit `schedulingType: notification`, `mode: customScheduled`, `metadata.tiktok.title` = Titel. (Lu postet dann selbst mit Sound.)
- Slides genau in der Reihenfolge aus dem Notion-Plan, Titel und Beschreibung 1:1 aus den Code-Blöcken.
- Nach dem 16.12. gilt der Abschnitt „Nach dem 16.12.: Backlog in dieser Reihenfolge“. Backlog #5 (H23) ist bereits verwendet (8.12.). Backlog #7 (N12, Neujahr) gehört auf den 29.12.
  - Backlog-Posts haben keine Texte in Notion → Titel und Beschreibung selbst schreiben, im Stil der bisherigen Posts: klein geschrieben, englisch, Beschreibung endet mit einer Frage + 👇 und 3–4 Hashtags, kein #fyp/#viral. Inhalte der Slides vorher ansehen (Bild-URL lesen), damit der Text stimmt.
  - Dateizuordnung Backlog: Nummern wie „54“ = `slides Kopie`-Datei mit dieser Nummer (z. B. `54-savings-rate`), H-Nummern = `hooks Kopie`, N12 = `hooks neu`, L7 = `lists Kopie/L7-studies`, V6 = `video Kopie/V6-start-tiny`, O1–O4 = `Last Page Kopie`.
- Wenn der Plan leer ist (keine Posts mehr), nichts erfinden: Lu per Bericht Bescheid geben, dass neue TikTok-Posts in Notion gebraucht werden.

## Nach jedem Lauf

1. `state.json` aktualisieren (used-Listen, scheduled_until, Metricool-Zähler pro Monat) und mit Commit pushen.
2. Kurzen Bericht an Lu (Deutsch): was neu geplant wurde, bis wann alles läuft, was fehlt (z. B. Bilder, die nicht im Repo sind, oder neue Notion-Inhalte nötig).
3. Neue Bilder, die Lu später auf dem Mac erstellt, sind NICHT automatisch im Repo. Wenn Notion Pins/Posts nennt, deren Bild fehlt → im Bericht auflisten, damit Lu sie hochladen lässt.

## noughts + Built Simple (Pinterest per CSV-Bulk-Upload, kein Buffer)

- Diese zwei Pinterest-Accounts laufen NICHT über Buffer, sondern über Pinterests eigenen CSV-Bulk-Upload (Lu lädt die Datei am Desktop hoch: Einstellungen → Bulk create Pins).
- Bilder: `library/pinterest-noughts/<Datei aus Notion>` und `library/pinterest-builtsimple/<id>-<slug>.jpg`.
- Texte: Notion-Seiten „Pinterest noughts“ `4293d3c4-fbd6-8192-a0fa-decb44da656c` und „Built Simple – Pinterest Launch Kit“ `4223d3c4-fbd6-815d-a6f2-c032044534e9` (Reihenfolge = Reihenfolge auf der Seite).
- CSV-Spalten: `Title,Media URL,Pinterest board,Thumbnail,Description,Link,Publish date,Keywords`. Publish date in **UTC** (`YYYY-MM-DDTHH:MM:SS`). Zeiten: noughts 13:00 + 20:00 UTC, Built Simple 11:30 + 18:30 UTC, 2 Pins/Tag, ab dem Tag nach `csv_until`, maximal bis Monatsende.
- Board-Namen exakt: noughts → Mental Math Tricks, Quant Interview Prep, Math Cheat Sheets, Probability for Quant Interviews. Built Simple → Board-Titel aus der Notion-Tabelle.
- **Wann:** Beim ersten Lauf, bei dem `csv_until` weniger als 7 Tage entfernt ist, die CSV für den nächsten Zeitraum nach `exports/<account>-<JJJJ-MM>.csv` schreiben, pushen, `state.json` aktualisieren und Lu im Bericht den Link schicken: `https://github.com/fazeblock-maker/mu-media/raw/main/exports/<datei>.csv` mit der Bitte, sie hochzuladen.
- Fehlen Bilder (neue Pins aus Notion, die nicht in `library/` liegen) → im Bericht auflisten, nicht in die CSV aufnehmen.
