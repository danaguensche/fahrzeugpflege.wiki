# Projektstruktur Übersicht

## 1. resources

CSS
- Beinhaltet alle Stylesheets der Anwendung

IMG
- Hier liegen alle Bilddateien

JS
- Beinhaltet sämtliche JavaScript- und Vue.js-Dateien

#### router.js
- Definiert die Vue-Routen
- Verknüpft Vue-Komponenten mit den jeweiligen Views

#### app.js
- Stellt die Haupt-App-Komponente bereit
- Bindet Router, Store und globale Konfigurationen ein

#### bootstrap.js
- Standardmäßig von Laravel enthalten
- Initialisiert eventuell notwendige JS-Abhängigkeiten (z.B. Axios, Popper etc.)
- Wird aktuell noch nicht konkret verwendet

#### components
- Enthält alle Vue-Komponenten
    - Login
    - Sidebar
    - Pages
- Jede Komponente enthält ihre eigene HTML-Struktur, Styles und JS-Logik

---

## 2. views

- Beinhaltet die Blade-Dateien, welche die gerenderten Seiten darstellen
- App.vue wird hier eingebunden und mit Daten versorgt

### auth
- Login-/Registrierungsansicht
- Verbindet Authentifizierungslogik (Laravel) mit dem Vue-Frontend

### layouts
- Wiederverwendbare Layouts
- Einbindung über z.B. `@extends('layouts.default')`

---

## 3. routes

### web.php
- Definiert die Web-Routen für die Anwendung
- Verweist auf Controller, in denen die Logik hinterlegt wird

> Neue Controller mit `php artisan make:controller "CONTROLLER-NAME"` erstellen
> → Wird in `app/Http/Controllers` abgelegt

---

### Komplette Projektstruktur Übersicht (Laravel)  

```
app/  
├── Console/ – benutzerdefinierte Artisan-Befehle  
├── Exceptions/ – globale Ausnahmebehandlungen werden definiert  
├── HTTP/ – Controller, Middleware und Requests  
│   ├── Controllers/ – Controller für HTTP-Anfragen  
│   ├── Middleware/ – Filter, die HTTP-Anfragen abfangen  
│   └── Requests/ – Form-Request für Validierungen  
├── Models/ – Eloquent-Modelle, die die Datenbanktabellen abbilden  
└── Providers/ – Service-Provider, die zur Initialisierung der Anwendung benötigt werden  

bootstrap/  
└── app.php – initialisiert die Anwendung und stellt sicher, dass alle notwendigen Dienste geladen werden  

config/ – enthält die Konfigurationsdateien wie `app.php`, `database.php`, `queue.php` etc.  

database/  
├── migrations/ – Enthält die Migrations (Baupläne) für die Datenbankstruktur  
├── factories/ – Fabriken für Testdaten und Seed-Daten  
└── seeders/ – Seed-Dateien, um Daten in die Datenbank zu laden  

public/ – Webroot der Anwendung. Enthält die `index.php` und öffentlich zugängliche Dateien (z.B. CSS, JS, Bilder)  

resources/  
├── views/ – Blade-Templates für die Darstellung der Inhalte  
├── lang/ – Sprachdateien  
└── js/ – Frontend  

routes/  
├── web.php – Routen für Webanfragen  
├── api.php – API-Routen  
├── console.php – definiert Artisan-Befehlsrouten  
└── channels.php – Routen für Broadcast-Channels  

storage/  
├── logs/ – Log-Dateien der Anwendung  
├── framework/ – Caches, Sitzungen, Views  
└── app/ – gespeicherte Dateien, die von der Anwendung generiert werden  

tests/  
├── Feature/ – Feature-Tests, die die Funktionalität höherer Ebenen testen  
└── Unit/ – Unit-Tests für kleinere isolierte Code-Teile  

vendor/ – von Composer installierte Abhängigkeiten (nicht manuell bearbeiten)  
```

