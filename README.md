# AI Tutorials

Korte, geteste tutorials over AI voor studenten en collega's van de creatieve mbo-vakscholen.

De site is gewone HTML, CSS en JavaScript zonder build-stap. GitHub Pages serveert hem direct, en je kunt hem net zo makkelijk naar een andere webhost kopiëren.

## Hoe het werkt

| Bestand | Wat het doet |
|---|---|
| `index.html` | De hele site, inclusief CSS en JavaScript |
| `tutorials/lijst.json` | De lijst met tutorials die op de site staan |
| `tutorials/*.md` | Elke tutorial is een los Markdown-bestand |
| `tutorials/_sjabloon.md` | Leeg sjabloon om te kopiëren (komt niet op de site) |
| `.nojekyll` | Zorgt dat GitHub Pages de `.md`-bestanden ongewijzigd laat |

De site laadt `lijst.json`, haalt daarna elk Markdown-bestand op, leest de frontmatter en zet de tekst om naar HTML met [marked](https://marked.js.org/) en [DOMPurify](https://github.com/cure53/DOMPurify).

## Een tutorial toevoegen

1. **Kopieer het sjabloon.** Kopieer `tutorials/_sjabloon.md` naar een nieuw bestand, bijvoorbeeld `tutorials/03-claude-code-installeren.md`.
   - Gebruik alleen kleine letters, cijfers en streepjes in de bestandsnaam, zonder spaties.
   - Begin de naam niet met `_`: zulke bestanden worden overgeslagen.
   - De bestandsnaam (zonder `.md`) wordt het adres van de tutorial: `#t-03-claude-code-installeren`.

2. **Vul de frontmatter in** (het blok tussen de `---` bovenaan):

   | Veld | Waarde |
   |---|---|
   | `titel` | Titel van de tutorial |
   | `niveau` | 1 tot en met 10 (zie de leerlijn op de site) |
   | `doelgroep` | `iedereen`, `studenten` of `collega's` |
   | `duur` | Bijvoorbeeld `20 minuten` |
   | `tool` | Welke tool je gebruikt, bijvoorbeeld `Claude` |
   | `getest` | Datum van de laatste test, als `dd-mm-jjjj` |
   | `samenvatting` | Eén of twee zinnen, deze staat op de kaart |
   | `voorbeeld` | `ja` als het een voorbeeldtutorial is, anders `nee` |

   Zet elke waarde op één regel en gebruik geen dubbele punt aan het begin van een waarde.

3. **Schrijf de inhoud** onder de vaste koppen: *Wat leer je?*, *Wat heb je nodig?*, *Stappen*, *Probeer het zelf* en *Let op*. Gewone Markdown werkt: koppen, lijsten, tabellen, codeblokken, citaten en links.
   - Afbeeldingen zet je in bijvoorbeeld `tutorials/img/` en je verwijst ernaar vanaf de hoofdmap: `![Uitleg](tutorials/img/stap1.png)`.

4. **Zet hem op de site** door de bestandsnaam toe te voegen aan `tutorials/lijst.json`:

   ```json
   [
     "01-eerste-goede-gesprek.md",
     "01-veilig-werken-met-ai.md",
     "02-vaste-werkplek-projects.md",
     "03-claude-code-installeren.md"
   ]
   ```

   Let op de komma's: na de laatste regel staat geen komma. De site sorteert zelf op niveau; binnen een niveau geldt de volgorde in deze lijst.

5. **Test lokaal** (zie hieronder) en zet de wijziging daarna online:

   ```bash
   git add .
   git commit -m "Tutorial toegevoegd: Claude Code installeren"
   git push
   ```

   GitHub Pages werkt de site binnen een paar minuten bij.

Een tutorial tijdelijk van de site halen? Haal hem uit `lijst.json`; het bestand mag blijven staan.

## Lokaal testen

De site haalt bestanden op met `fetch`. Dat werkt niet als je `index.html` direct opent (`file://`), dus start een kleine webserver in de hoofdmap:

```bash
python3 -m http.server
```

Open daarna <http://localhost:8000>. Op Windows heet het commando vaak `python` of `py` in plaats van `python3`.

Geen Python? Met Node.js kan het ook:

```bash
npx http-server -p 8000
```

Controleer of:

- de nieuwe tutorial in het overzicht staat met de juiste labels;
- het aantal bij het juiste niveau in de trap en de leerlijn klopt;
- de tutorial opent en de Markdown goed wordt weergegeven.

Klopt er iets niet? Open de ontwikkelaarstools van je browser (F12), tabblad *Console*. Een tutorial die niet geladen kan worden, staat daar met de reden.

## Naar een andere host

Kopieer alle bestanden (inclusief `tutorials/`) naar een willekeurige statische webhost. Er is geen server-side code of build-stap nodig.
