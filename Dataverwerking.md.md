# 🧩 Dataverwerking
In dit project wordt data opgehaald uit de **Bruno Dino API**. Omdat deze API geen volledig consistente structuur heeft, is een dataverwerkingslaag nodig om de informatie bruikbaar en uniform te maken in de applicatie.

---

## 📥 API → Normalizer → Svelte Stores

De dataverwerking bestaat uit drie stappen:

### **1. Data ophalen via de HTTP-laag**
De app gebruikt een eigen `getJSON()` helper die zorgt voor:
- een standaard `fetch`-request  
- timeout & abort controller  
- foutafhandeling met duidelijke console-meldingen  

(zie: `src/lib/services/http.js`)

### **2. Normaliseren van ruwe API-data**
De Bruno API bevat waarden met verschillende namen zoals `weight`, `weight_kg`, `length`, `size`, `image_url`, etc.

Om dit op te lossen wordt elke dino door een **normalizer** gestuurd:

```js
function normalizeBruno(dino) {
  return {
    id: dino.id ?? slugify(dino.name),
    name: dino.name ?? "Unknown",
    description: dino.description ?? null,
    image: dino.image_url ?? null,
    length_m: dino.length ?? null,
    weight_kg: dino.weight ?? null,
    diet: dino.diet ?? null,
    period: dino.time_period ?? null,
    source: "bruno"
  };
}
```

Hiermee worden alle onvoorspelbare veldnamen omgezet naar:
- `id`
- `name`
- `description`
- `image`
- `length_m`
- `weight_kg`
- `diet`
- `period`

Dit maakt alle data **uniform**, ongeacht de bron.

### **3. Opslaan in Svelte stores**
De genormaliseerde dinos worden opgeslagen in:
- `allDinos`  
- `dinoNames`  
- `selectedDinos`  

Deze stores maken de data reactief en toegankelijk voor componenten zoals:
- `DinoCard.svelte`  
- `WeightChart.svelte`  
- `FilterBar.svelte`  

---

## 🏷 Waarom normaliseren?

De API levert soms:
- ontbrekende waarden  
- andere naamgevingen  
- inconsistenties in type (string vs number)

Normalisatie zorgt ervoor dat:
- alle componenten dezelfde veldnamen gebruiken  
- grafieken geen crashes geven  
- filters één vaste datastructuur krijgen  
- fouten vroeg worden opgevangen  

---

## 📊 Voorbeeld van ruwe API-data

```json
{
  "name": "acrocantosaurus",
  "length": 12,
  "weight": "4400–6600 kg",
  "time_period": "early Cretaceous",
  "image_url": "https://bruno..."
}
```

## 📊 Na normalisatie

```json
{
  "id": "acrocantosaurus",
  "name": "acrocantosaurus",
  "length_m": 12,
  "weight_kg": "4400–6600",
  "diet": "Carnivore",
  "period": "Cretaceous",
  "image": "https://bruno...",
  "source": "bruno"
}
```

---

## ✔ Resultaat

De data is:

- betrouwbaar  
- uniform  
- klaar om te gebruiken in visualisaties  
- makkelijk uitbreidbaar als later extra API’s worden toegevoegd  

Dit vormt de basis voor alle visualisaties in Dino Compare.

---
