Ich habe dieses Video verwendet:
https://www.youtube.com/watch?v=VkRwx8y3bPI

Um das Formular abzuschicken verwende ich diese Funkion:

Axios muss in die Datei importiert werden!

import axios from 'axios';

        async submitForm() {
            try {
                const response = await axios.post('/fahrzeuge', this.formData);
                console.log('Fahrzeug erfolgreich gespeichert:', response.data);
            } catch (error) {
                console.error('Fehler beim Speichern des Fahrzeugs:', error);
            }
        }
