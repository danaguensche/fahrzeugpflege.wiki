## JSON Response von Controller sehen

```bash
php artisan tinker  

$response = app(\App\Http\Controllers\CustomerDetailsController::class)->details(5);

$json = $response->getContent();

echo json_encode(json_decode($json), JSON_PRETTY_PRINT);


```

Tinker Konsole öffnen -> Controller aufrufen -> Methode angeben -> JSON Pretty Print

---

Axios -> JS Bibilothek für HTTP-Anfragen  
Promise-basierter HTTP-CLient zum einfachen HTTP-Anfragen versenden und verarbeiten  
-> kann automatisch JSON Dateien verarbeiten  
-> Abfangen und modifizieren von Anfragen und Antworten  
Axios installieren: `npm install axios `  

Axios Dokumentation:  
https://axios-http.com/docs/intro  


### Seeders  

`php artisan make:seeder UserSeeder`

der Befehl kann genutzt werden, um ein Seeder-Model zu erstellen,  
mit diesem Modell können Testdaten erzeugt werden um die Datenbank und die Validierungsregeln zu testen.
  
https://laravel.com/docs/11.x/seeding  

Auch interessant:  

https://laravel.com/docs/11.x/eloquent-factories