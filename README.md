# 🍺 Dammann JGA – Was soll Dammann als Nächstes tun?

Eine Progressive Web App (PWA) für den Junggesellenabschied.

## 🚀 Deployment auf GitHub Pages

1. Neues Repository auf GitHub erstellen (z.B. `dammann-jga`)
2. Alle Dateien in das Repository hochladen
3. In den Repository-Einstellungen: **Settings → Pages → Source: Deploy from branch → main → / (root)**
4. Nach ca. 1 Minute ist die App erreichbar unter:  
   `https://DEIN-USERNAME.github.io/dammann-jga/`

## 📱 Als App installieren

**iPhone/iPad:** Safari → Teilen-Button → „Zum Home-Bildschirm" → App erscheint mit Icon  
**Android:** Chrome → Menü → „App installieren" oder „Zum Startbildschirm hinzufügen"  
**Desktop:** Chrome/Edge → Adressleiste → Installations-Symbol rechts

## Dateien

```
dammann-jga/
├── index.html       ← Haupt-App
├── manifest.json    ← PWA-Manifest
├── sw.js            ← Service Worker (Offline-Support)
├── favicon.ico      ← Browser-Tab-Icon
├── README.md        ← Diese Datei
└── icons/           ← App-Icons für alle Geräte
    ├── icon-57.png  … icon-512.png
```
