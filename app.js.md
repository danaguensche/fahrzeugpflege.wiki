# `app.js` – Haupt-Einstiegspunkt der Vue-Anwendung

## 🔗 Imports

```js
import "./bootstrap.js";
import { createApp } from 'vue';
import Router from './router.js';
import App from './components/App.vue';
import MainSidebar from "./components/sidebar/MainSidebar.vue";
import Login from "./components/Login/Login.vue";
import store from "./storage/index.js";
import axios from 'axios';
import vuetify from '../plugins/vuetify.js';
import "vuetify/styles";
import '@mdi/font/css/materialdesignicons.css';
```

## ⚙️ Axios Konfiguration

> Wichtig für CSRF-Schutz und JSON-Kommunikation.

```js
axios.defaults.withCredentials = true;
axios.defaults.headers.common['X-CSRF-TOKEN'] = document
  .querySelector('meta[name="csrf-token"]')
  .getAttribute('content');
axios.defaults.headers.common['Accept'] = 'application/json';
```

### Axios global verfügbar machen

```js
app.config.globalProperties.$http = axios;
```

> Damit steht Axios in jeder Komponente als `this.$http` zur Verfügung.

## 🚀 Anwendung initialisieren

```js
const app = createApp(App);
app.component('main-sidebar', MainSidebar);
app.component('login-component', Login);
app.use(Router);
app.use(store);
app.mount('#app');
```

---

## 📝 Aufgaben der `app.js`

- Zentraler Einstiegspunkt für die Anwendung
- Globale Konfigurationen wie Axios-Einstellungen
- Initialisiert und integriert den Vue Router (`router.js`)
- Bindet den globalen Store (Vuex) ein
- Mountet die Anwendung auf das DOM-Element `#app`

