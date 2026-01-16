# 🔍 Onderzoeksvraag & Aanpak

Deze pagina beschrijft het onderzoek dat is uitgevoerd binnen het project **Dino Compare**.  
Het onderzoek richt zich op het omgaan met externe databronnen en de invloed hiervan op visualisatie en vergelijking binnen een front-end applicatie.

---

## 🎯 Hoofdonderzoeksvraag

**Hoe kan inconsistente data uit een externe API worden genormaliseerd en gestructureerd om betrouwbare vergelijking en visualisatie in een front-end applicatie mogelijk te maken?**

Deze onderzoeksvraag vormt de inhoudelijke basis van het project en stuurt zowel de technische keuzes als het ontwerp van de gebruikersinterface.

---

## 🧩 Context van het onderzoek

Dino Compare maakt gebruik van een externe Dino API om informatie over dinosaurussen op te halen.  
Tijdens de verkenning van deze API kwamen meerdere uitdagingen naar voren:

- inconsistente veldnamen  
- ontbrekende waarden voor gewicht en lengte  
- geen aparte detail-endpoints per dinosaurus  
- variërende datakwaliteit per object  

Deze eigenschappen maken de data niet direct geschikt voor vergelijking of visualisatie.  
Het onderzoek richt zich daarom op het omzetten van ruwe data naar een betrouwbare en consistente dataset.

---

## 🔎 Deelvragen

- Welke inconsistenties en ontbrekende waarden komen voor in de gebruikte API-data?
- Welke normalisatiestappen zijn nodig om data onderling vergelijkbaar te maken?
- Hoe kunnen ontbrekende of onvolledige waarden veilig worden afgehandeld in de UI?
- Welke architectuur ondersteunt een duidelijke en onderhoudbare dataflow?
- Hoe beïnvloedt genormaliseerde data de betrouwbaarheid van visualisaties en vergelijkingen?

---

## 🧪 Onderzoeksaanpak

### 1. Analyse van ruwe API-data
De ruwe API-responsen zijn geanalyseerd om beschikbare velden, inconsistenties en ontbrekende waarden te identificeren.

### 2. Ontwerp van een intern datamodel
Op basis van de analyse is een intern datamodel opgesteld met vaste veldnamen, consistente eenheden en expliciete `null`-waarden.

### 3. Implementatie van normalisatie
Normalisatie is geïmplementeerd in de service layer zodat componenten en stores uitsluitend met genormaliseerde data werken.

### 4. Architectuur en dataflow
Er is gekozen voor een gelaagde architectuur met services, stores en UI componenten om een voorspelbare dataflow te garanderen.

### 5. Evaluatie via visualisatie
De effectiviteit van de normalisatie is geëvalueerd door het vergelijken van dinosaurussen en het renderen van visuele componenten.

---

## 📈 Resultaat

Het onderzoek toont aan dat centrale normalisatie noodzakelijk is om betrouwbare vergelijking en visualisatie mogelijk te maken in een front-end applicatie.

---

## 🧠 Conclusie

Door inconsistente data vroeg in het proces te normaliseren ontstaat een stabiele basis voor onderhoudbare code en betrouwbare visualisaties.

---

## 🔗 Relatie met andere documentatie

- Dataverwerking  
- Architecture & Data Flow  
- Coding Standards  
