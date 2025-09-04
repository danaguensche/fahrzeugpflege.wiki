# Pagination.vue

## Zweck der Komponente

Diese Komponente dient der Steuerung der Seitennavigation in den Tabellen:

- Navigation zu erster, vorheriger, nächster und letzter Seite
- Direkte Seitenauswahl über ein Dropdown
- Auswahl der Anzahl an Einträgen pro Seite
- Anzeige des aktuell sichtbaren Eintragsbereichs (z.B. "21 - 40 von 100 Einträgen")

## Props – Eingabeparameter

| Prop | Typ | Erforderlich | Beschreibung |
|------|-----|--------------|--------------|
| `page` | Number | Ja | Aktuell ausgewählte Seite (1-basiert) |
| `itemsPerPage` | Number | Ja | Anzahl der Einträge pro Seite |
| `totalItems` | Number | Ja | Gesamtanzahl aller Einträge |
| `itemsPerPageOptions` | Array | Nein (Default: `[10, 20, 50, 100]`) | Auswahlmöglichkeiten für Einträge pro Seite |

## Computed Properties

### `totalPages()`
Berechnet die Gesamtanzahl der Seiten:
```js
return Math.ceil(this.totalItems / this.itemsPerPage);
```

### `pageItems()`
Erzeugt ein Array aller Seitenzahlen zur Auswahl:
```js
return Array.from({ length: this.totalPages }, (_, i) => i + 1);
```

## Emits

| Event | Beschreibung |
|-------|--------------|
| `update:page` | Wird ausgelöst bei Änderung der Seite |
| `update:itemsPerPage` | Wird ausgelöst bei Änderung der Einträge pro Seite |

## Template-Logik

### Eintragsbereich
```js
(page - 1) * itemsPerPage + 1
Math.min(page * itemsPerPage, totalItems)
```

Beispiel: Seite 2, 10 Einträge pro Seite, 27 Gesamt → „11 - 20 von 27 Einträgen“

### Navigationsbuttons

- Erste Seite: `@click="$emit('update:page', 1)"`
- Vorherige Seite: `@click="$emit('update:page', page - 1)"`
- Nächste Seite: `@click="$emit('update:page', page + 1)"`
- Letzte Seite: `@click="$emit('update:page', totalPages)"`

### Seitenauswahl (Dropdown)
```html
<v-select :model-value="page" :items="pageItems" @update:model-value="$emit('update:page', $event)" />
```

### Einträge pro Seite (Dropdown)
```html
<v-select :model-value="itemsPerPage" :items="itemsPerPageOptions" @update:model-value="$emit('update:itemsPerPage', $event)" />
```

## Beispiel-Nutzung

```vue
<Pagination
  :page="currentPage"
  :itemsPerPage="itemsPerPage"
  :totalItems="totalCount"
  :itemsPerPageOptions="[10, 25, 50]"
  @update:page="currentPage = $event"
  @update:itemsPerPage="itemsPerPage = $event"
/>
```

