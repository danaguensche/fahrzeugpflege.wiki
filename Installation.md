## 1. Voraussetzungen

- Node.js  
- Laravel  
- Vite  
- Vue  
- VueX  
- Axios  

## 2. Schritte

1. **MySQL-Server starten:**  
   - Starte den MySQL-Server in XAMPP.

2. **Datenbank migrieren:**  
   ```bash
   php artisan migrate
   ```

3. **Projekt klonen oder herunterladen:**  
   - Repository klonen:  
     ```bash
     git clone https://dac-gitea01.bbw-hof.de/dana.guensche/fahrzeugpflege-laravel-vue.git
     ```  
   - Oder Projekt als ZIP herunterladen und entpacken.

4. **Abhängigkeiten installieren:**  
   ```bash
   npm install
   ```
   
5.  **Create a symlink to storage** 
   ```bash
   php artisan storage:link
   ```
   
6. **Laravel-Server starten:**  
   ```bash
   php artisan serve
   ```

7. **Entwicklungsserver starten (Vite):**  
   ```bash
   npm run dev
   ```  
   _Hinweis: `npm run watch` macht aktuell noch Probleme._

8. **Axios installieren:**  
   ```bash
   npm install axios
   ```

9. **VueX installieren:**  
   ```bash
   npm install vuex@next --save
   ```
10. **Vuetify installieren:**  
   ```bash
   npm i vuetify
   ```
   
11. **Doctrine:**  
   ```bash
   composer require doctrine/dbal
   ```
   



---

## Laravel Sanctum

**Laravel Sanctum** ist bereits installiert – dient der vereinfachten Authentifizierung.

### Installation (falls erneut nötig):

```bash
composer require laravel/sanctum
php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
php artisan migrate
```

- Danach `config/sanctum.php` konfigurieren.

---

## Spatie PDF (Laravel PDF) – Installation

1. **Puppeteer installieren (Voraussetzung):**  
   ```bash
   npm install puppeteer
   ```

2. **Spatie Laravel PDF installieren:**  
   ```bash
   composer require spatie/laravel-pdf
   ```


## Activity Log Installation

**Dokumentation**  

https://spatie.be/docs/laravel-activitylog/v4/basic-usage/logging-activity

```bash
composer require spatie/laravel-activitylog
 ```
 
**Publish the migration**

```bash
php artisan vendor:publish --provider="Spatie\Activitylog\ActivitylogServiceProvider" --tag="activitylog-migrations"
 ```
 **Activity Log Tabelle erstellen**  
 
```bash
php artisan migrate
 ```
