
# 📄 Neue Seite erstellen – Frontendstruktur

Dieses Projekt verwendet ein komponentenbasiertes und modulares Seiten-Rendering mit EJS. Neue Seiten bestehen aus Templates, einem Stylesheet und einer zugehörigen Datenladefunktion (PageLoader).

---

## 🛠️ Grundstruktur einer Seite

Jede Seite besteht aus:

- `PageName.ejs` – Das Template der Seite
- `PageName.js` – Lädt Daten, die an das Template übergeben werden
- `PageName.css` – (Optional) Spezifisches CSS für die Seite

Optional können Komponenten aus dem `components/`-Ordner eingebunden werden (z. B. Buttons, Cards etc.).

---

## ➕ Neue Seite anlegen

### 1. `PageName.ejs` erstellen

Speichere das Template unter:

```
frontend/pages/PageName/PageName.ejs
```

Beispiel (`ContactPage.ejs`):

```ejs
<div id="contactPage-content">
    <h1><%= title %></h1>
    <p><%= message %></p>
</div>
```

---

### 2. `PageName.js` erstellen (PageLoader)

Erstelle die zugehörige Datenladefunktion:

```
frontend/pages/PageName/PageName.js
```

Beispiel (`ContactPage.js`):

```js
export default async function ContactPageLoader(req, res) {
    return {
        title: "Kontakt",
        message: "Nimm gerne Kontakt mit uns auf!",
    }
}
```

Diese Funktion kann später auch Datenbankaufrufe, Sessiondaten etc. enthalten.

---

### 3. `PageName.css`

Lege ein .css im selben Verzeichnis an:

```
frontend/pages/PageName/PageName.css
```
Es ist kein weiteres importieren der .css nötig. Sie wird automatisch importiert.

Beispiel (`ContactPage.css`):

```css
#contactPage-content {
    padding: 2rem;
    color: #333;
}
```

---

## 🔁 Route eintragen

In `frontend/index.js` fügst du die Route wie folgt hinzu:

```js
import ContactPageLoader from "./pages/contact/ContactPage.js"

router.get("/contact", async (req, res) => {
    const pageData = await ContactPageLoader(req, res)
    const pagePath = "pages/contact/ContactPage"

    renderPage(res, pagePath, pageData, {
        excludeNavbar: false,
        excludeFooter: false,
    })
})
```

---

## 🧠 Wiederverwendbare Komponenten

Im Ordner `frontend/components/` können kleinere UI-Bestandteile abgelegt werden, z. B.:

```
frontend/components/Button.ejs
frontend/components/ProductCard.ejs
```

Du kannst sie in einem Page-Template so einbinden:

```ejs
<%- include("../../components/Button", { label: "Jetzt kaufen" }) %>
```

---

## 🔧 renderPage() – Seiten-Renderer

Die Funktion `renderPage()` sorgt dafür, dass:

- Das Template der Seite geladen und mit Daten gerendert wird
- Das Layout (`index.ejs`) verwendet wird
- Optionales Seiten-CSS eingebunden wird (wenn vorhanden)

**Achte darauf**, dass die Datei `PageName.css` im gleichen Verzeichnis wie `.ejs` liegt und automatisch per `<link>` eingebunden wird.

---

## ✅ Zusammenfassung

| Datei           | Zweck                                                  |
|-----------------|--------------------------------------------------------|
| `PageName.ejs`  | Das HTML-Template für die Seite                        |
| `PageName.js`   | Lädt die Daten und gibt ein Objekt zurück              |
| `PageName.css`  | Optionales CSS nur für diese Seite                     |
| `components/`   | Wiederverwendbare Unterelemente (UI-Bausteine)         |
| `renderPage()`  | Rendert Seite + bindet Daten & CSS automatisch ein     |

---

## 📌 Hinweise

- Nutze `excludeNavbar` und `excludeFooter` im Route-Handler, wenn du z. B. bei Login/Register keine Layout-Elemente anzeigen möchtest.
- Alle Routen sind unter `frontend/index.js` eingetragen.
- Die globale Layout-Datei ist `frontend/index.ejs`.
