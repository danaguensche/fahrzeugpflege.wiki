# 🗓️ Projekt-Timeline – Fahrzeugpflege

---

## 15.04.2025 – Bildspeicherung im Storage

- Bilder werden im `storage`-Ordner gespeichert
- Ordner ist durch Middleware geschützt
- Nur eingeloggte Benutzer können im Browser auf Bilder zugreifen
- Bildpfad wird in der Datenbank gespeichert und dem `Car`-Objekt zugeordnet
- Bildpfad wird bei einem Request mitgeliefert → Anzeige im Frontend funktioniert
- [Laravel Filesystem Doku](https://laravel.com/docs/12.x/filesystem)

## 15.04.2025 – Cross-Origin Request Probleme

- Probleme mit **CORS-Anfragen** auf dem Webserver
- Lösungsversuch über `cors.php`, aber bisher **kein Erfolg**

---

## 24.01.2025 – Vuetify installiert

---

## 23.01.2025 – Webserver

- IP: `172.17.100.242`

---

## 25.11.2024 – Datenbankbereinigung & Events-Tabelle

- Alle Tabellen gelöscht, die nicht von Laravel kamen
- Neue Tabelle `events` angelegt zum Erfassen & Auslesen von Kalendereinträgen

---

## 18.11.2024 – Wechsel zu VueCal

- Entscheidung gegen FullCalendar, stattdessen Nutzung von **VueCal**
- Vorteil: **alle Features kostenlos nutzbar**
- [VueCal Dokumentation](https://antoniandre.github.io/vue-cal/?ref=madewithvuejs.com)

---

## 12.11.2024 – FullCalendar installiert (wurde später verworfen)

```bash
npm install --save @fullcalendar/vue3 @fullcalendar/core @fullcalendar/daygrid @fullcalendar/timegrid @fullcalendar/interaction
```

---

## 05.11.2024 – Authentifizierung

- Login/Registrierungs-Frontend gefixt
- Registrierung und Login funktioniert
- Zugriffskontrolle über Middleware
- Problem: Registrierung erlaubt aktuell **jedem** Zugriff auf die Seite
  - Idee: Mitarbeiter können Konten mit zufälligem Passwort erstellen, das beim ersten Login geändert wird

---

## 04.11.2024 – VueX installiert

```bash
npm install vuex@next --save
```

- **VueX** = zentrale Lösung für State-Management
- Speichert reaktive Daten in `storage/index.js`

---

## 30.09.2024 – Login & Registrierung

- Beginn der Implementierung von Login-/Registrierungslogik
- erstes Design für Login-Seite erstellt
