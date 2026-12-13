# FRONT Team Assignment 3

Team Members: Mario Steindl & Fanny Mozes

AI Disclosure: Refer to logs in the ai-logs directory.

The app can be reached at https://ct26m039.github.io/FRONT-assignment3/. No further setup is required.

## Setup steps for local launch

npm run build

npm run preview

## Rendering Decision: Overview Page

**Reference to Task A:** Users repeatedly switch days, tracks, and levels. Since the entire data set is compact (20 sessions), the data is held on the client via `useConferenceData()`. The filter logic runs instantly and reactively directly in the browser. SSR is ruled out because of the latency when filtering. CSR provides the smoothest experience for attendees.

### Implementation

The overview page (`ConferenceList.vue`) is rendered entirely in the browser (client-side rendering in a Vue 3 SPA with Vite and Vue Router).

- **Data:** The 20 sessions are stored statically in `conference-data.json` and are bundled at build time via import. There are no network requests at runtime.
- **Preparation:** `useConferenceData()` builds the lookup maps (session, speaker, track, room) once when the module loads and resolves ID references into objects.
- **Filtering:** Track, conference day, and level (plus text search and format) are applied through `filterSessions()`. Multiple active filters are combined with AND. The result list is a `computed` value, so the display updates without a reload and without a server.
- **Grouping:** `groupSessionsByDay()` groups the result by day and sorts it by start time.


Addendum:

The original Fanny-Mozes branch caused issues during development and so was depricated mid-development. 
A new branch was created to fix issues, but the old branch is still available with all commits for proof of work.

## AI-Reflexion

### Steindl Mario

i. Was hat euch beim AI-Einsatz in diesem Schritt am meisten überrascht —
positiv oder negativ — und warum?

A: Der AI-Einsatz in diesem Abschnitt war sehr überraschend, sowohl positiv als auch negative. Die KI hat zwar die erforderliche Funktionalität bereitstellt, aber sehr viele Fehler hat was Clean Code anbelangt. Variablen werden definiert und dann nie verwendet, Magic Numbers kommen vor und viele Kosmetische fehler sind ebenfalls vorhanden. Sie begründet zwar extrem gut ihre Entscheidungen und oft sind diese auch korrekt, jedoch sickern viele kleine Fehler durch vor allem bei großen Code-Snippets oder gar ganzen files.

ii. Eine konkrete Stelle, an der ihr einen AI-Vorschlag bewusst abgelehnt oder stark
verändert habt — was war der Auslöser?

A: Die gesamte Implementierung des Linters/Biome. Die AI hat zwar Vorschläge bezüglich der Linter-Einstellungen gegeben, diese sind jedoch viel zu seicht ausgefallen und sind so eingestellt worden, dass der AI generierte Code ohne große Probleme durchgewunken werden könnte. Exact Vorschläge stehen im AI-LOG.

iii. Wo würdet ihr AI künftig bewusst nicht einsetzen — und warum nicht?

A: Bei der visuellen Gestalltung bzw. CSS-Files. AI hat einen sehr einfach erkennbaren Stil der extrem oft verwendet wird und somit sehr schnell zu homogenen Seiten und Menüs führt. Ganz oft kommt es auch vor, das wichtige Elemente für die User Experience nicht gut genug sind, oder ganz fehlen.

### Fanny Mózes

i. Was hat euch beim AI-Einsatz in diesem Schritt am meisten überrascht —
positiv oder negativ — und warum?

Mich hat postitiv überrascht, dass AI zusätzlich auch angemerkt hat, das der Room-Filter auch beim Reset Filter Button hinzugefügt gehört, ohne, dass ich diesen extra erwähnt hätte. Ich fand auch gut wie genau beschrieben und begründet die Antworten sind. 
Negativ finde ich dass die AI die Fallback-Option schon von vorherein hätte ergänzen können und nicht erst nach meiner Code Review Anfrage. Ich habe das Gefühl, dass Randfälle und Fehler-Logs nicht direkt berücksichtigt werden. 

ii. Eine konkrete Stelle, an der ihr einen AI-Vorschlag bewusst abgelehnt oder stark
verändert habt — was war der Auslöser?
Der Codeabschnitt war relativ kurz und überschaubar und hat mit dem vorhadenn Filtercode zusammen gepasst, deshalb habe ich da nichts verworfen. Da ich selber auf Anpassungen gestoßen bin und diese AI nicht mitgeteilt habe, kamen beim Review noch Vorschläge welche schon umgesetzt wurden. 

iii. Wo würdet ihr AI künftig bewusst nicht einsetzen — und warum nicht?
Ich würde nicht die gleiche AI zur Code-Generierung und zum Testen und Review nutzen. Ich würde jeweils ein anderes Model verwenden, da ich nicht sicherstellen kann, dass das gleiche Model alles erkennt.
Ich würde mit AI von Beginn an immer das gesamte Projekt vorstellen und nicht nur einzelne Features implemnetieren ohne zusätzlichen Context über den vorhanden Code. 

## Schlussbemerkung

### Steindl

Ich bin doch eher zwiegespalten was den AI Einsatz anbelangt. Ohne Frage resultieren daraus schnellere Implementierungen von Features und der Lerneffekt was neue Technologien anbelangt ist ebenfalls höher, zumindest bei mir. Jedoch ist mir die Technologie immer noch zu fehlerhaft, vor allem sobald es an das Visuelle geht. Ich selber finde Vibe-Coding besonders hilfreich, jedoch braucht es viele Einschränkungen und Regeln bevor es den Effekt hat, den ich mir wünsche.

### Mózes
Ich stimme Mario zu, dass es notwendige Einschränkungen und Regeln braucht. Oft sind die Antworten zu oberflächlich. Für Features, die schon getestet wurden, sehe ich AI für Vibe-Coding auch als sehr hilfreich an. Wenn man sich, wie ich, nicht so tief in der Materie auskennt, können sich hier zwar viele unbemerkte Fehler einschleichen, gleichzeitig lassen sich Fehler damit aber auch schneller finden.   


### Verifikation: Linter-Gate 
**Datum:** 13.12.2026
**Geprüft von:** Fanny 
**Testfall:** Absichtlichen Regelverstoß in `src/composables/useConferenceData.js` eingebaut mit Ziele `const testLinterFehler = 123` , mit `git add` gestaged und einen Commit (`git commit -m "test: linter gate verification"`) ausgelöst.
**Ergebnis:** Der `pre-commit`-Hook hat Biome ausgeführt, den Fehler gemeldet und den Commit zuverlässig blockiert. Anschließend wurde die Testzeile entfernt und mit `git status` ein sauberes Working Tree (`nothing to commit, working tree clean`) bestätigt. 

