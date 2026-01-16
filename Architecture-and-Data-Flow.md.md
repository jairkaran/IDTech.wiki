# 🏗 Architecture & Data Flow

Deze pagina beschrijft hoe **Dino Compare** technisch is opgebouwd en hoe data door de applicatie stroomt.
De architectuur is opgezet met een duidelijke scheiding tussen:
- data ophalen en verwerken  
- state management  
- presentatie en interactie  

Dit maakt het project overzichtelijk, onderhoudbaar en uitbreidbaar.

---

## 🧱 Architectuuroverzicht

Dino Compare volgt een **layered front-end architecture**, bestaande uit vier hoofdlagen:

1. Externe databron  
2. Service layer (API & normalisatie)  
3. State management (Svelte stores)  
4. UI componenten  

Elke laag heeft een eigen verantwoordelijkheid en communiceert alleen met aangrenzende lagen.

---

## 🌐 1. Externe databron

De applicatie maakt gebruik van de **Bruno Dino API**, een publieke API die informatie bevat over een beperkte set dinosaurussen.

Kenmerken van deze API:
- geen detail-endpoints per dinosaurus  
- inconsistente veldnamen  
- ontbrekende waarden voor sommige eigenschappen  

Hierdoor is extra verwerking nodig voordat de data geschikt is voor gebruik in de UI.

---

## 🔧 2. Service layer (API & normalisatie)

De service layer is verantwoordelijk voor:
- het ophalen van data via `fetch`  
- foutafhandeling en timeouts  
- het normaliseren van ruwe API-data  

### API service

Alle netwerkverzoeken lopen via een centrale HTTP-helper.  
Deze helper:
- voegt een timeout toe  
- controleert HTTP-statuscodes  
- gooit duidelijke fouten bij mislukte requests  

Hierdoor wordt fetch-logica niet herhaald in componenten of stores.

### Normalisatie

De ruwe API-data wordt omgezet naar een **intern dataformaat** met consistente velden, zoals:

- `id`  
- `name`  
- `image`  
- `length_m`  
- `weight_kg`  
- `diet`  
- `period`  

Ontbrekende waarden worden expliciet als `null` opgeslagen, zodat componenten hier gecontroleerd mee kunnen omgaan.

De UI werkt **nooit direct met ruwe API-data**, maar uitsluitend met genormaliseerde objecten.

---

## 🗃 3. State management (Svelte stores)

Svelte stores vormen het centrale knooppunt van de dataflow binnen Dino Compare.  
Alle data die door meerdere componenten wordt gebruikt of aangepast, wordt beheerd via stores.

Door state centraal op te slaan:
- blijft data consistent in de hele applicatie  
- reageren componenten automatisch op veranderingen  
- wordt fetch- en verwerkingslogica gescheiden van de UI  

De stores fungeren als de **single source of truth** voor dinosaurusdata en applicatiestatus.

---

### Overzicht van gebruikte stores

#### **dinoNames**
Bevat een gesorteerde lijst met alle beschikbare dinosaurusnamen.

Deze store wordt gebruikt voor:
- dropdowns  
- zoek- en selectiemechanismen  

Door alleen namen op te slaan blijft deze store lichtgewicht en snel te laden.

---

#### **allDinos**
Bevat de volledige lijst met genormaliseerde dinosaurusobjecten.

Deze store:
- wordt gevuld bij het laden van de overzichtsweergave  
- dient als basis voor filtering en visualisaties  
- bevat altijd de volledige dataset  

De UI werkt nooit direct met ruwe API-data, maar uitsluitend met deze store.

---

#### **filteredDinos**
Bevat een subset van `allDinos` op basis van actieve filters.

Deze scheiding maakt het mogelijk om:
- originele data intact te houden  
- filters toe te passen zonder data te muteren  
- eenvoudig filters te resetten  

Componenten die gefilterde resultaten tonen, lezen uitsluitend uit deze store.

---

#### **selectedDinos**
Bevat de dinosaurusobjecten die door de gebruiker zijn geselecteerd voor vergelijking.

Deze store:
- wordt gebruikt door vergelijkingscomponenten  
- kan meerdere dinosaurusobjecten tegelijk bevatten  
- groeit dynamisch op basis van gebruikersinteractie  

Elke toevoeging gebeurt gecontroleerd via een store-functie.

---

#### **loading**
Boolean store die aangeeft of er op dat moment data wordt geladen.

Deze store:
- voorkomt dubbele requests  
- maakt het mogelijk om loading states te tonen in de UI  
- zorgt voor duidelijke feedback richting de gebruiker  

---

#### **error**
Bevat foutmeldingen die ontstaan tijdens het ophalen van data.

In plaats van errors te loggen in componenten:
- worden fouten hier centraal afgehandeld  
- kan de UI consistente foutmeldingen tonen  
- blijft foutafhandeling overzichtelijk  

---

### Store-functies en dataflow

De stores bevatten niet alleen state, maar ook **gecontroleerde functies** om data te laden en bij te werken.

#### Laden van dinosaurusnamen

De functie `loadDinoNames()`:
1. zet `loading` op `true`  
2. haalt namen op via de service layer  
3. slaat het resultaat op in `dinoNames`  
4. vangt fouten af via `error`  

Componenten hoeven hierdoor geen fetch-logica te bevatten.

---

#### Laden van alle dinosaurussen

De functie `loadAllDinos()`:
- haalt de volledige dinosauruslijst op  
- slaat deze op in `allDinos`  
- laat `filteredDinos` leeg totdat filters worden toegepast  

Dit maakt filtering volledig los van het ophalen van data.

---

#### Selecteren van een dinosaurus

De functie `loadSingleDino(name)`:
- haalt één dinosaurusobject op  
- voegt deze toe aan `selectedDinos`  
- triggert automatisch her-rendering van vergelijkingscomponenten  

De UI stuurt alleen de naam door en heeft geen kennis van de data-ophaalstrategie.

---

### Waarom deze store-structuur?

Deze opzet is bewust gekozen om:
- componenten zo simpel mogelijk te houden  
- data-logica te centraliseren  
- hergebruik en uitbreiding makkelijker te maken  

---

## 🧩 4. UI componenten

De UI bestaat uit herbruikbare Svelte componenten die zich uitsluitend richten op:
- presentatie  
- gebruikersinteractie  

Componenten:
- lezen data uit stores  
- reageren op veranderingen  
- sturen gebruikersacties terug naar de stores  

Componenten bevatten **geen API-calls** en **geen normalisatie-logica**.

Voorbeelden van componentrollen:
- selectie van dinosaurussen  
- weergave van kaarten  
- grafische vergelijking van gewicht en lengte  

---

## 🔄 Data Flow stap voor stap

Onderstaande stappen beschrijven de volledige dataflow:

1. De gebruiker opent de applicatie  
2. Een store-functie vraagt de lijst met dinosaurusnamen op  
3. De service layer haalt data op uit de externe API  
4. De ruwe data wordt genormaliseerd  
5. De genormaliseerde data wordt opgeslagen in Svelte stores  
6. UI componenten reageren automatisch op store-updates  
7. De gebruiker selecteert één of meerdere dinosaurussen  
8. Geselecteerde dinosaurusobjecten worden toegevoegd aan `selectedDinos`  
9. Vergelijkingscomponenten renderen de nieuwe situatie  

Deze unidirectionele dataflow voorkomt verborgen afhankelijkheden en maakt debugging eenvoudiger.

---

## 📐 Ontwerpkeuzes

De gekozen architectuur is bewust eenvoudig gehouden:

- geen directe API-calls in componenten  
- één centrale plek voor data-normalisatie  
- duidelijke scheiding tussen logica en presentatie  
- schaalbaar naar meerdere databronnen in de toekomst  

Hierdoor kan het project relatief eenvoudig worden uitgebreid met:
- extra APIs  
- nieuwe visualisaties  
- complexere filters  

