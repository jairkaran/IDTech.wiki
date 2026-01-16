# 🧩 Coding Standards

Deze pagina beschrijft de **coding standards en conventies** die worden gehanteerd binnen het project **Dino Compare**.

Het doel van deze afspraken is om:
- code leesbaar te houden  
- samenwerking en onderhoud te vereenvoudigen  
- bugs en onduidelijkheid te voorkomen  
- uitbreiding van het project makkelijker te maken  

De standaarden zijn afgestemd op **Svelte**, **JavaScript** en de schaal van dit project.

---

## 📁 Projectstructuur

De projectstructuur volgt een duidelijke scheiding van verantwoordelijkheden:

```
src/
├─ lib/
│  ├─ components/      # UI componenten
│  ├─ services/        # API calls en data-verwerking
│  ├─ stores/          # Svelte stores en state management
│  ├─ utils/           # Helpers en normalizers
│  └─ styles/          # Globale styles (optioneel)
├─ routes/             # Pagina’s en layouts
└─ app.html
```

Elke map heeft één duidelijke verantwoordelijkheid.  
Logica, data en presentatie worden nooit gemengd.

---

## 🧠 Algemene principes

Binnen Dino Compare gelden de volgende uitgangspunten:

- **Single Responsibility**  
  Elk bestand en elke functie heeft één duidelijke taak.

- **Separation of Concerns**  
  UI componenten bevatten geen API calls of data-normalisatie.

- **Leesbaarheid boven compactheid**  
  Duidelijke code is belangrijker dan zo min mogelijk regels.

- **Voorspelbare dataflow**  
  Data stroomt altijd via services → stores → componenten.

---

## 🧾 Naming conventions

### Bestanden

| Type | Conventie | Voorbeeld |
|-----|----------|-----------|
| Componenten | PascalCase | `DinoCard.svelte` |
| Stores | camelCase | `dinoStore.js` |
| Services | camelCase | `dinoAPI.js` |
| Helpers | camelCase | `normalizeDino.js` |

Bestandsnamen zijn beschrijvend en vermijden afkortingen.

---

### Variabelen en functies

- camelCase voor variabelen en functies  
- duidelijke, beschrijvende namen  
- geen afkortingen tenzij algemeen bekend  

**Goed**
```js
const selectedDinos = writable([]);
function loadAllDinos() {}
```

**Niet gewenst**
```js
const sd = writable([]);
function load() {}
```

---

## 🧩 Svelte componenten

### Structuur

Elke Svelte component volgt dezelfde volgorde:

```svelte
<script>
  // imports
  // props
  // stores
  // functies
</script>

<!-- markup -->

<style>
  /* component-specifieke styling */
</style>
```

### Richtlijnen

- componenten zijn klein en herbruikbaar  
- geen fetch-logica in componenten  
- componenten lezen data uit stores  
- events worden omhoog doorgegeven  

---

## 🔧 Services (API & data)

Service-bestanden:
- communiceren met externe APIs  
- bevatten geen UI-logica  
- normaliseren ruwe data  

Alle fetch-logica loopt via één centrale HTTP-helper.

### Foutafhandeling

- HTTP-statuscodes worden gecontroleerd  
- fouten worden gegooid richting de store  
- services tonen nooit UI-feedback  

---

## 🗃 Stores & state management

### Richtlijnen

- stores bevatten alle gedeelde state  
- componenten wijzigen state nooit direct  
- updates verlopen via expliciete functies  

### Voorbeeld

```js
export const selectedDinos = writable([]);

export async function loadSingleDino(name) {
  const dino = await fetchSingleDino(name);
  selectedDinos.update(list => [...list, dino]);
}
```

---

## ⚠️ Foutafhandeling

- fouten worden centraal opgeslagen in een `error` store  
- componenten tonen foutmeldingen, maar maken ze niet  
- console logs worden alleen gebruikt voor debugging  

---

## 🎨 Styling

- styling is component-specifiek waar mogelijk  
- globale styles alleen voor layout en resets  
- inline styles worden vermeden  

---

## 📏 Code formatting

- 2 spaties indentatie  
- dubbele quotes voor strings  
- puntkomma’s consistent gebruiken  
- logische witregels tussen codeblokken  
