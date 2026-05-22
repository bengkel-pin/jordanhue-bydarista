# Web App — Pure HTML + Tailwind CSS + File-Based Routing + Vercel

## Konsep

**File-based Routing** adalah pendekatan di mana struktur folder secara langsung menentukan struktur URL. Tidak perlu konfigurasi routing tambahan.

| Folder/File | URL |
|---|---|
| `index.html` | `/` |
| `products/index.html` | `/products` |
| `gallery/index.html` | `/gallery` |
| `model/index.html` | `/model` |

Vercel secara otomatis mengenali pola ini tanpa konfigurasi tambahan.

---

## Contoh Struktur Proyek

```
my-web-app/
│
├── index.html               → /
├── products/
│   └── index.html           → /products
├── gallery/
│   └── index.html           → /gallery
├── model/
│   └── index.html           → /model
├── about/
│   └── index.html           → /about
│
├── assets/
│   ├── js/
│   │   └── main.js          → shared scripts
│   └── img/
│       └── logo.png         → images
│
└── vercel.json              → (opsional) konfigurasi Vercel
```
