## Specifications
Model used: Gemini

### Eintrag
- **Datum:** 
- **Tool:** 
- **Prompt:**
- **Zweck:** 
- **Antwort:**
- **Übernommen:**
- **Korrigiert/Abgelehnt:**
- **Prüfmethode:**

### Nicht mit AI umgesetzt: 
Filteroption nach "Room"

Selbst implementiert wurde die UI-Anbindung in BaseMenu.vue & ConferneceList.vue

BaseMenu.vue: rooms-Prop ergänzt und im selects-Array das Dropdown { key: 'room', label: 'Saal', all: 'Alle Säle', options: props.rooms } eingebunden.

ConferenceList.vue: roomOptions aus filterOptions.rooms auf { value: r.id, label: r.name } gemappt und per :rooms="roomOptions" an BaseMenu übergeben.

Ohne AI da beide Dateien schon eine klare Strukutr für die anderen Filteroptionen haben und die manuelle Übertragunf auf den Room-Filter einfach nachvollziehbar war.
