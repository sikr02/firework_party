# FIREWORK PARTY – GitHub Pages Edition 🎆

Eine browserbasierte Multiplayer-Feuerwerksparty:
- Gäste öffnen den Einladungslink auf dem Smartphone.
- Jede Person kann eine farbige Rakete zünden.
- Raketenstarts werden über Firebase Realtime Database in Echtzeit an alle verbundenen Geräte verteilt.
- Ein Browser wird als Beamer-Leinwand verwendet.

## Dateien
- `index.html` – Website und Feuerwerksanimation
- `firebase-config.js.example` – Vorlage für deine Firebase-Konfiguration
- `.github/workflows/deploy.yml` – veröffentlicht die Website automatisch über GitHub Pages

## A. Firebase einmalig einrichten

1. Öffne https://console.firebase.google.com/ und erstelle ein Firebase-Projekt.
2. Füge unter Projekteinstellungen → Allgemein → Deine Apps eine **Web-App** hinzu.
3. Kopiere die Konfigurationswerte der Web-App.
4. Öffne Authentication → Sign-in method und aktiviere **Anonymous**.
5. Erstelle unter Realtime Database eine Datenbank. Wähle möglichst eine europäische Region.
6. Kopiere die Datenbank-URL. Sie muss in `databaseURL` eingetragen werden.

### Datenbankregeln

Für den privaten Prototypen kannst du diese Regeln verwenden:

```json
{
  "rules": {
    "rooms": {
      "$room": {
        ".read": "auth != null",
        ".write": "auth != null"
      }
    }
  }
}
```

Diese Regeln verlangen eine anonyme Firebase-Anmeldung, bieten aber **keine echte Raum-isolierte Zugriffskontrolle**: angemeldete Nutzer könnten grundsätzlich auch andere Raumdaten lesen oder verändern. Verwende den Prototyp deshalb nur für eine private Veranstaltung und teile den Raumcode nicht öffentlich. Für einen öffentlichen Betrieb sollten Regeln, Validierung, Rate-Limits und Raumzugriffe serverseitig abgesichert werden.

## B. Firebase-Konfiguration hinterlegen

1. Kopiere `firebase-config.js.example`.
2. Benenne die Kopie in **`firebase-config.js`** um.
3. Ersetze die Platzhalter durch deine echten Firebase-Werte.

Beispiel:

```js
window.FIREBASE_CONFIG = {
  apiKey: "…",
  authDomain: "mein-projekt.firebaseapp.com",
  databaseURL: "https://mein-projekt-default-rtdb.europe-west1.firebasedatabase.app",
  projectId: "mein-projekt",
  appId: "…"
};
```

`firebase-config.js` muss im selben Verzeichnis wie `index.html` liegen. Die Firebase-Web-Konfiguration ist keine Server-Geheimdatei; die Sicherheit muss über Firebase Authentication und Datenbankregeln erfolgen. Niemals Service-Account-Schlüssel oder private Admin-Zugangsdaten in diese Website hochladen.

## C. Auf GitHub Pages veröffentlichen

1. Erstelle auf https://github.com/ ein neues Repository, z. B. `firework-party`.
2. Lade den gesamten Inhalt dieses Pakets in das Repository hoch – einschließlich des Ordners `.github`.
3. Achte darauf, dass `index.html` im Hauptverzeichnis liegt.
4. Öffne im Repository **Settings → Pages**.
5. Wähle bei **Build and deployment** die Option **GitHub Actions**.
6. Öffne den Tab **Actions**. Der Workflow „Deploy FIREWORK PARTY to GitHub Pages“ sollte automatisch starten.
7. Nach erfolgreichem Lauf zeigt GitHub die Website-Adresse an, typischerweise:
   `https://DEIN-NUTZERNAME.github.io/firework-party/`

Wenn du die Website-Adresse als autorisierte Domain in Firebase verwenden möchtest:
- Firebase Console → Authentication → Settings → Authorized domains
- Füge `DEIN-NUTZERNAME.github.io` hinzu.

## D. So läuft die Party

1. Öffne die GitHub-Pages-Adresse am Beamer.
2. Klicke auf **Neue Party erstellen**.
3. Teile den angezeigten Raumcode oder den Einladungslink mit deinen Freunden.
4. Gäste öffnen den Link auf ihren Handys und geben ihren Namen ein.
5. Auf dem Beamer **Beamer-Ansicht öffnen** auswählen und den Browser in den Vollbildmodus setzen.
6. Alle tippen auf **RAKETE ZÜNDEN**. Die Explosion erscheint auf der Leinwand.

Die Gäste benötigen Internetzugang. Sie müssen nicht zwingend im selben WLAN sein, solange sie die Website und Firebase erreichen.

## Hinweise zum aktuellen Prototyp

- Statische Website: kein eigener Server nötig.
- Echtzeit-Synchronisierung: Firebase Realtime Database.
- Anonyme Anmeldung: keine Registrierung für Gäste.
- Die Animation ist rein digital und erzeugt keine echten Pyroeffekte.
- Der Prototyp hat noch keine Moderation, Spam-Begrenzung, Passwortschutz oder automatische Löschung alter Räume.
- Der Einladungslink enthält den Raumcode. Wer ihn besitzt, kann versuchen beizutreten.
- Teste den Ablauf vor der Veranstaltung mit mindestens zwei Smartphones und einem Beamer-Browser.

## Fehlerbehebung

- **„Permission denied“:** Prüfe, ob Anonymous Authentication aktiviert und die Realtime-Database-Regeln veröffentlicht sind.
- **Verbindung fehlgeschlagen:** Prüfe `databaseURL`, `apiKey`, `projectId` und ob die Datenbank angelegt wurde.
- **Firebase auth/unauthorized-domain:** Füge deine `DEIN-NUTZERNAME.github.io`-Domain in Firebase Authentication → Authorized domains hinzu.
- **Einladungslink funktioniert nicht:** Prüfe, ob der Raum noch existiert und der Code korrekt ist.
