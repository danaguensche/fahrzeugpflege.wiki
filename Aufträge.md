## Seitenaufbau

**Buttons**

- Auftrag hinzufügen
- Aktualisieren

**Filtern/Suchen**

- nach Auftrag Suchen
- nach Status filtern (erstellt, in Bearbeitung, abgeschlossen)

**Tabelle/Liste mit Aufträgen**

- Link mit Weiterleitung zur Detail-Seite (Auftrags-ID)
- Status: farbige Chips
- Aktionen:
    - Bearbeiten
    - Löschen

**Dialog zum Auftrag erstellen**
- **Neuer Auftrag**
    - Fahrzeug auswählen (Dropdown mit Suche)
    - Services auswählen (Checkboxen)
    - Abholtermin (Datepicker)
 
**Paginierung**
- Serverseitig wie in Cars und Customer

**Backend**
- JobController
- Tabelle mit ID, car_id, customer_id(?), scheduled_at, status, description
- services 
    -> many to many relation zu jobs 
    -> jobs_services Tabelle zur Verbindung von Auftrag und Leistungen

-> Refactoring der Car/Customer Tabelle um sie wiederverwenden zu können und für alle 3 Komponenten zu nutzen  
-> ähnlicher Aufbau wie Car und Customer   
-> später sollen die Aufträge bei dem zugewiesenen Mitarbeiter/Azubi im Kalender angezeigt werden (Abholdatum)  
