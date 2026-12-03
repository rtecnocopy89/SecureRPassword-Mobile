# SecureR per Android

App in sola lettura di **SecureRPassword**: porta sul telefono le cartelle e le password che vedi sul PC,
senza rete. Questo repository contiene solo le versioni firmate dell'app (APK) e le note di rilascio.

## Installare

1. Sul PC apri **SecureR › Impostazioni › Telefono** e inquadra con la fotocamera il QR **«Scarica l'app»**,
   oppure apri dal telefono
   <https://github.com/rtecnocopy89/SecureRPassword-Mobile/releases/latest/download/SecureR.apk>.
2. Apri il file scaricato. La prima volta Android chiede di consentire l'installazione dal browser.

Serve **Android 10** o successivo. L'app non ha il permesso Internet: i dati arrivano solo dal PC,
con il QR animato o con il pacchetto USB.

## Aggiornare

- **Automatico, con [Obtainium](https://github.com/ImranR98/Obtainium)**: «Aggiungi app» con l'indirizzo
  `https://github.com/rtecnocopy89/SecureRPassword-Mobile`. Obtainium avvisa quando esce una versione nuova
  e la installa con un tocco.
- **A mano**: riscarica l'APK dal QR del PC e aprilo. I dati sul telefono restano.

Se l'app è troppo vecchia per i dati del PC, rifiuta l'aggiornamento e chiede di installare l'ultima versione.

## Firma

Android installa un aggiornamento solo se ha la stessa firma. Impronta SHA-256 del certificato:

```
9F:69:96:CA:51:FB:E5:8F:4F:8C:3B:2D:88:96:15:20:3E:40:6A:A5:9B:3D:18:FA:08:26:F3:2D:7A:E1:84:92
```
