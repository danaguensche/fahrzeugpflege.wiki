# Suchleiste (Searchbar)

## Quellcode der Searchbar-Komponente

```
<template>
  <input 
    v-model="localSearchString" 
    class="searchbar forms-field forms-field-input" 
    type="search" 
    :placeholder="context"
    @input="handleInput"
  >
</template>

<script>
export default {
  name: "Searchbar",
  props: {
    context: {
      type: String,
      default: ""
    },
    searchText: {
      type: String,
      default: ""
    }
  },
  emits: ['update:searchString', 'clearSearch'],
  data() {
    return {
      localSearchString: this.searchText
    }
  },
  watch: {
    searchText(newValue) {
      this.localSearchString = newValue;
    }
  },
  methods: {
    handleInput() {
      this.$emit('update:searchString', this.localSearchString);
    },
    clearSearch() {
      this.localSearchString = "";
      this.$emit('update:searchString', "");
      this.$emit('clearSearch');
    }
  }
}
</script>
```

## Erklärung der Funktion

### Watcher

- Wenn sich `searchText` (vom Parent) ändert, wird `localSearchString` automatisch aktualisiert.
- Dadurch bleibt der Wert synchron – auch wenn er von außen verändert wird (z. B. beim Löschen).

### Methoden

- `handleInput()`  
  Wird bei jeder Eingabe aufgerufen und gibt den aktuellen Wert nach außen weiter.

- `clearSearch()`  
  Setzt den Such-String zurück und feuert ein eigenes `clearSearch`-Event.

## Events

In der Komponente wird das Event `clearSearch` definiert und mit `$emit` ausgelöst:

```
emits: ['clearSearch'],

methods: {
  clearSearch() {
    this.localSearchString = "";
    this.$emit('update:searchString', "");
    this.$emit('clearSearch');
  }
}
```

**Erklärung:**  
- `searchString` wird auf einen leeren String gesetzt.  
- Das `clearSearch`-Event wird ausgelöst und kann vom Parent abgefangen werden.

## Zusammenspiel mit der Parent-Komponente

- Nutzer tippt etwas → `update:searchString` wird ausgelöst → Parent speichert den neuen Wert.
- Parent kann `searchText` zurücksetzen → Suchfeld leert sich automatisch durch Watcher.

## Beispiel-Nutzung in Customer.vue

```
<Search 
  :context="context" 
  searchText="searchString" 
  @update:searchString="$event"
  @keyup.enter="searchCustomers"
  @clearSearch="clearSearch"
/>
```

## Props (Eigenschaften)

- `:context="context"`  
  → Übergibt einen Beschreibungstext wie z. B. „Suchen Sie nach einem Fahrzeug…“.

- `:searchText="searchText"`  
  → Bindet die aktuelle Suchanfrage (aus dem Parent) an das Eingabefeld.

- `@update:searchText="$event"`  
  → Wird beim Tippen ausgelöst und aktualisiert den Wert im Parent.

- `@clearSearch="clearSearch"`  
  → Wird ausgelöst, wenn das X in der Suchleiste gedrückt wird.  
  → Parent entfernt den Filter und zeigt wieder alle Daten an.
