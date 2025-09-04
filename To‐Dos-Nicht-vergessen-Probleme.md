#  Fahrzeugpflege Projektübersicht

##  Aktuelle Probleme


- **Fahrzeug hinzufügen** Verbindung zwischen Kunde und Fahrzeug wird beim auswählen im Dialog nicht gesetzt  **solved** ✅  
-  **Cross-Origin Requests** werden auf der Account-Seite blockiert  **solved** ✅  
-  **`destroyMultiple()`** für Fahrzeuge funktioniert nicht korrekt  **solved** ✅  
-  **Seeder-Probleme**:
  - `OrderExtraChargeSeeder` und `OrderSeeder` aktuell **auskommentiert**, da Foreign-Key-Constraints das Löschen von Daten blockieren
  - Der Seeder sorgt dafür, dass **alle Fahrzeuge und Kunden Aufträge** haben → **gut für spätere Datenkonsistenz**
  - Ziel: Kunden/Fahrzeuge sollen **nicht löschbar** sein, wenn noch offene Aufträge existieren

## 🎯 To-Dos

###  Main-Quests
- [ ] Testen aller Features
- [ ] **automatischer Logout** wenn Situng abgelaufen ist
- [ ] **Neues Feature** Bilder die in einem Auftrag hochgeladen werden, sollen beim jeweiligen Fahrzeug mit angezeigt werden  
   -> mit Metadaten (Von wem hochgeladen, wann, welcher Auftrag)
- [ ] Testserver einrichten



### 🧩 Side-Quests

- [ ] **Löschfunktion** direkt von Fahrzeug-/Kundendetailseite aus
- [ ] **Alerts anpassen** Items mit Fahrzeuge/Kunden/Auftrag ersetzen
- [ ] **Frontend** zu Kunde hinzufügen/Fahrzeug hinzufügen anpassen  

## ✅ Bereits abgeschlossen
- [x] **Files is not iterable** Bug Fixen
- [x] **Destroy Multiple** 422 Error in Jobs
- [x] **Zeitzonen** im JobController richtig formatieren
- [x] **Fotos löschen** funktioniert nicht
- [x] **Abholtermine** Zeiten sind falsch
- [x] **Mitarbeiter hinzufügen** auf Auftragsdetailsseite funktioniert nicht (422)
- [x] **Auftrag hinzufügen** beim hinzufügen von Kunde und Fahrzeug soll die Beziehung gesetzt werden
- [x] **Factory und Seeder für Aufträge erstellen um Suche, Sortierung, und Seitenwechsel zu testen**
- [x] **Aufträge -> Speichern von Daten nach dem Bearbeiten fixen**
- [x] **Web Application Firewall (WAF)** (Evaluieren, ob notwendig)
- [x] **"Passwort vergessen" Funktion** im Login
- [x] **Detail-Komponenten refactoren** in kleinere wiederverwendbare Komponenten zur besseren Wartbarkeit
- [x] **Anzahl sichtbarer Einträge** in Tabellen dynamisch an Bildschirmgröße anpassen
- [x] **Dashboard anfangen**  
- [x] **VueCal konfigurieren**, Funktionalität erweitern
- [x] **Dashboard planen** (Layout, Funktionen, Rollen)
- [x] Passwort ändern unter "Einstellungen"
- 🔗 [Laravel: Sessions auf anderen Geräten invalidieren](https://laravel.com/docs/11.x/authentication#invalidating-sessions-on-other-devices)
- [x] **Aufträge** Kunden und Fahrzeugen zuweisen
- [x] **Rechteverwaltung für Mitarbeiter und Azubis**
- [x] **AddDialog für Customer und Cars**
- [x] **Suche auf der Auftragsseite testen und Fixen**
- [x] **Filter-Funktion** für Fahrzeuge und Kunden
- [x] **Loader für Tabellen anpassen**
- [x] **Suchfunktion** für Tabellen
- [x] **Foto-Upload** auf der Fahrzeug-Detailseite
- [x] **Verknüpfung** zwischen Kunden und Fahrzeug
- [x] **Daten bearbeiten und löschen** möglich
- [x] **VueCal implementiert**
- [x] **Validierung auf Deutsch** in `./fahrzeugpflege/lang/en`
- [x] **Datenbankdaten anzeigen**
- [x] **E-Mail-Duplikatsprüfung** bei Kunden
- [x] **Fahrzeug-Link klickbar**, zeigt Detailansicht mit Sonstigem, Bildern, Leistungen
- [x] Konzept: **Wie werden Kunden und Fahrzeuge verknüpft**

## 🧑‍💼 Anforderungen laut Gespräch mit Herrn Glumm

### Fahrzeuge & Kunden

- Fahrzeuge sollen **Kunden zugeordnet** werden ✅
- **Anzahl der Fahrzeuge + Modell** pro Kunde soll sichtbar sein ✅
- Fahrzeugdaten sollen **per Tablet aufgenommen** werden → **UI optimieren für Tablets**
- Fahrzeuge sollen in **Gruppen** (groß/klein) unterteilt werden → unterschiedliche Preislogik ✅

### Aufträge & Rechnungen

- **Rechnungen erstellen**, Preise **automatisch kalkuliert**, aber **manuell anpassbar**
- **Rechteverwaltung**:

#### Azubi

- sieht **nur eigene Aufträge**
- **Aufträge werden erst am Ausführungstag sichtbar**

#### Mitarbeiter

- darf **Preise verändern**
- sieht **alle Aufträge**
- kann **Aufträge zuweisen**
- darf **alle Daten bearbeiten**
- kann **Formulare & Rechnungen** erstellen (Kunde + Fahrzeug)