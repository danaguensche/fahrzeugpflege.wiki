# Benutzerrollen und Berechtigungen

## Azubi

- Kann **eigene Aufträge** sehen  
- Kann **Fotos zu Aufträgen** hochladen  
  - Diese Fotos werden dem entsprechenden **Fahrzeug** zugeordnet  
  - Es werden folgende Zusatzinfos gespeichert:  
    - **Datum/Uhrzeit** des Uploads  
    - **Benutzername**, der das Foto hochgeladen hat  
- Kann **Fahrzeuge und Kunden einsehen**, aber **nicht bearbeiten oder anlegen**  
  - **Bearbeitung** nur im Rahmen eines eigenen Auftrags möglich (z.B. Notizen hinzufügen, Fortschritt markieren)  
- Kann Status des Auftrags ändern (z.B. "In Bearbeitung", "Abgeschlossen")  
- Kann Kommentare zum Auftrag hinterlassen  

## Admin

- Hat **volle Rechte**  
- Kann **alle Aufträge**, Fahrzeuge und Kunden sehen und bearbeiten  
- Kann **Azubis verwalten** (anlegen, bearbeiten, deaktivieren)  
- Kann **Aufträge Azubis zuweisen**  
- Kann hochgeladene Fotos verwalten und ggf. löschen  
- Kann Kunden- und Fahrzeugdaten komplett verwalten  


---

# User Roles and Permissions

## Trainee

- Can view **own assigned jobs**  
- Can upload **photos to jobs**  
  - These photos are automatically linked to the corresponding **car**  
  - Metadata is saved:  
    - **Timestamp** of upload  
    - **Username** of the uploader  
- Can **view cars and customers**, but **cannot create or edit** them  
  - **Edit access** only within the scope of their assigned job (e.g. notes, progress)  
- Can change job status (e.g. “In Progress”, “Completed”)  
- Can leave comments on the job  

## Admin

- Has **full access**  
- Can view and edit **all jobs**, cars, and customers  
- Can **manage trainees** (create, edit, deactivate)  
- Can **assign jobs to trainees**  
- Can manage and delete uploaded photos  
- Can fully manage customer and car data  



# 📸 Fragen zur Integration und Verbesserung der Foto-Funktionalität

## 1. Anzeigeort der Bilder
**Frage:**  
Wo sollen die Fotos angezeigt werden, die im Zusammenhang mit einer Aufgabe hochgeladen werden?

**Antwort:**  
-> direkt in der Aufgabenansicht + in der Fahrzeugdetailansicht

**Ziel:**  
Klare Definition des Anzeigeortes:  
- Direkt in der Aufgabenübersicht  
- In der Fahrzeugdetailansicht  
- In einem separaten Modul für Bildverwaltung

---

## 2. Zuordnung der Fotos  
**Frage:**  
Sollen die Fotos direkt der Aufgabe zugeordnet werden oder lieber dem jeweiligen Fahrzeug?

**Antwort:**  
-> im Auftrag sollen die Fotos angezeigt werden, die während eines Auftrags entstanden sind  
-> in der Fahrzeugdetailansicht sollen alle Fotos die zum Fahrzeug gehören mit zugehörigen  
      Metadaten angezeigt werden  

**Mögliche Varianten:**  
- Aufgabe → Bild (Aufgabenspezifische Dokumentation)  
- Fahrzeug → Bild (Allgemeine Fahrzeughistorie)  
- Beides (wenn technisch sinnvoll und gewünscht)

---

## 3. Metadaten beim Upload  
**Frage:**  
Welche Metadaten sollen beim Hochladen eines Fotos gespeichert werden?  
Reicht folgendes Schema aus?

- `Trainee_ID` -> ich würde die user_id anzeigen (als Vorname und Nachname) um zu dokumentieren wer das Foto aufgenommen hat  
- `Trainer_ID` -> nein  
- `Image_ID` -> nein (außer Sie haben einen bestimmten Gedanken dahinter?)  
- `Upload-Datum` -> Ja

**Erweiterung möglich:**  
- `Job_ID`  -> Nein, da es ja sowieso nur im jeweiligen Auftrag angezeigt wird  
- `Fahrzeug_ID`  -> Nein, da es ja sowieso nur im jeweiligen Fahrzeug angezeigt wird  
- Beschreibung / Kommentar zum Bild -> Ja

---

## 4. Eindeutige Verknüpfung  
**Frage:**  
Muss jedes Bild eindeutig einer bestimmten Aufgabe und einem bestimmten Fahrzeug zugewiesen sein?

**Antwort:**  
Es muss eindeutig einem Fahrzeug zugewiesen sein, aber einem Auftrag nur wenn es in einem Auftrag zugewiesen wurde (Auftragsdetailansicht)  

**Optionen zur Diskussion:**  
- Pflichtfeld für Aufgabe und Fahrzeug beim Upload  -> Nein, Fotos sind immer optional  
- Freie Wahl durch Benutzer  
- Automatische Zuordnung bei Aufgabe mit Fahrzeugbezug -> Ja

---

## 5. Zugriff durch Trainer  
**Frage:**  
Wie sollen die Trainer die hochgeladenen Fotos überprüfen können?  
Direkt in der Aufgabenansicht oder über ein separates Fotomodul?

**Vorschläge:**  
- Bildergalerie je Aufgabe  -> Ja  
- Filterbare Ansicht für alle Bilder eines Trainees oder Fahrzeugs  -> Nicht notwendig  
- Download-Option für Dokumentation -> Nicht notwendig

---

## 6. Nachträgliche Verfügbarkeit  
**Frage:**  
Sollen die Bilder auch im Rückblick oder im Reporting (z. B. für Auswertungen oder Dokumentationen) verfügbar sein?  

**Antwort:**  
Erstmal nicht, vielleicht in der Zukunft irgendwann   

**Beispielhafte Anwendungsfälle:**  
- Verlauf der Fahrzeugpflege  
- Entwicklung des Trainees dokumentieren  
- Arbeitsnachweis gegenüber Kunden

---

## 7. Technische Anforderungen an die Bilder  
**Frage:**   
Müssen die Bilder in einer bestimmten Auflösung oder einem bestimmten Format gespeichert werden?  

**Antwort:**  
Ich würde es sehr offen halten, da die Bilder ja auf dem Server abgelegt werden und dort genügend Speicher für diesen Zweck vorhanden ist  

**Diskussion:**  
- Mindestgröße für Qualitätssicherung?  
- Komprimierung zur Speicherplatzreduktion?  
- Nur `.jpg` / `.png` erlauben?

---
