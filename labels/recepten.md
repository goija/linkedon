Hieronder staan de uitbreidingen voor `recepten.ttl` waarmee je wijn- en bieradviezen als zelfstandige `schema:Product`-objecten toevoegt en via `schema:isRelatedTo` direct koppelt aan de recepten. Deze uitbreiding blijft volledig compatibel met `recepten-shapes.ttl`.

### 1. Koppeling toevoegen aan de bestaande recepten

Voeg aan elk gerecht in `recepten.ttl` de regel `schema:isRelatedTo` toe (vóór de afsluitende punt `.` van het recept):

* **In `<#recept-mosselen>`:**
```turtle
schema:isRelatedTo <#drank-muscadet>, <#drank-witbier> ;

```


* **In `<#recept-pompoensoep>`:**
```turtle
schema:isRelatedTo <#drank-pinot-gris>, <#drank-amber-ale> ;

```


* **In `<#recept-bolussen>`:**
```turtle
schema:isRelatedTo <#drank-tawny-port>, <#drank-quadrupel> ;

```



---

### 2. Nieuwe sectie voor `recepten.ttl`: Wijn- en bieradviezen

Plak onderstaand blok aan het einde van `recepten.ttl` (en voeg `<#collectie-drankadviezen>` desgewenst toe als losse verwijzing via `dcterms:relation` in de kop `<>`):

```turtle
# ==============================================================================
# Wijn- en Bieradviezen (Linked Data koppeling met recepten)
# ==============================================================================

<#collectie-drankadviezen> a schema:Collection ;
    dcterms:title "Wijn- en Bieradviezen"@nl ;
    dcterms:description "Gekoppelde drankadviezen bij de recepten in dit archief."@nl ;
    dcterms:hasPart
        <#drank-muscadet>,
        <#drank-witbier>,
        <#drank-pinot-gris>,
        <#drank-amber-ale>,
        <#drank-tawny-port>,
        <#drank-quadrupel> .

# --- Bij Klassieke gekookte mosselen ---

<#drank-muscadet> a schema:Product, schema:MenuItem ;
    dcterms:identifier "DRK-001" ;
    schema:name "Muscadet Sèvre et Maine Sur Lie"@nl ;
    schema:category "Witte wijn"@nl ;
    schema:description "Strakdroge, minerale witte wijn uit de Loire met frisse zuren en een lichte ziltigheid die naadloos aansluit op gekookte mosselen."@nl ;
    schema:additionalProperty [
        a schema:PropertyValue ;
        schema:name "Serveertemperatuur"@nl ;
        schema:value "8–10 °C"@nl
    ] ;
    schema:isRelatedTo <#recept-mosselen> .

<#drank-witbier> a schema:Product, schema:MenuItem ;
    dcterms:identifier "DRK-002" ;
    schema:name "Belgisch Witbier (bijv. met koriander en sinaasappelschil)"@nl ;
    schema:category "Bier"@nl ;
    schema:description "Licht, fris en licht kruidig tarwebier dat het ziltige karakter van de mosselen en groenten verfrist zonder te overheersen."@nl ;
    schema:additionalProperty [
        a schema:PropertyValue ;
        schema:name "Serveertemperatuur"@nl ;
        schema:value "5–7 °C"@nl
    ] ;
    schema:isRelatedTo <#recept-mosselen> .

# --- Bij Geroosterde pompoensoep ---

<#drank-pinot-gris> a schema:Product, schema:MenuItem ;
    dcterms:identifier "DRK-003" ;
    schema:name "Elzas Pinot Gris (droog tot licht filmend)"@nl ;
    schema:category "Witte wijn"@nl ;
    schema:description "Ronde, licht kruidige witte wijn met voldoende body om de geroosterde pompoen en verse gember in balans te houden."@nl ;
    schema:additionalProperty [
        a schema:PropertyValue ;
        schema:name "Serveertemperatuur"@nl ;
        schema:value "10–12 °C"@nl
    ] ;
    schema:isRelatedTo <#recept-pompoensoep> .

<#drank-amber-ale> a schema:Product, schema:MenuItem ;
    dcterms:identifier "DRK-004" ;
    schema:name "Amber Ale / Belgisch Dubbel"@nl ;
    schema:category "Bier"@nl ;
    schema:description "Moutig bier met zachte karameltonen die mooi aansluiten op de geroosterde, licht zoete smaak van flespompoen."@nl ;
    schema:additionalProperty [
        a schema:PropertyValue ;
        schema:name "Serveertemperatuur"@nl ;
        schema:value "8–10 °C"@nl
    ] ;
    schema:isRelatedTo <#recept-pompoensoep> .

# --- Bij Zeeuwse bolussen ---

<#drank-tawny-port> a schema:Product, schema:MenuItem ;
    dcterms:identifier "DRK-005" ;
    schema:name "10 Year Old Tawny Port"@nl ;
    schema:category "Dessertwijn / Versterkte wijn"@nl ;
    schema:description "Notige, karamelachtige versterkte wijn die perfect harmonieert met donkere basterdsuiker en kaneel."@nl ;
    schema:additionalProperty [
        a schema:PropertyValue ;
        schema:name "Serveertemperatuur"@nl ;
        schema:value "14–16 °C"@nl
    ] ;
    schema:isRelatedTo <#recept-bolussen> .

<#drank-quadrupel> a schema:Product, schema:MenuItem ;
    dcterms:identifier "DRK-006" ;
    schema:name "Trappisten Quadrupel"@nl ;
    schema:category "Bier"@nl ;
    schema:description "Donker, rijk speciaalbier met tonen van rozijnen, karamel en kruidigheid als krachtige tegenhanger voor het kleverige kaneelbroodje."@nl ;

    schema:additionalProperty [
        a schema:PropertyValue ;
        schema:name "Serveertemperatuur"@nl ;
        schema:value "10–12 °C"@nl
    ] ;
    schema:isRelatedTo <#recept-bolussen> .

```

### Waarom deze tweerichtingskoppeling handig is

Door `schema:isRelatedTo` zowel op het recept als op het drankadvies te zetten, kun je in een lokale viewer of via SPARQL in beide richtingen zoeken: vanuit een gerecht direct zien welke wijn of welk bier erbij past, of vanuit een fles in je eigen wijn- en bierdatabase opzoeken bij welk recept je die kunt serveren.

Voeg onderstaande uitbreiding toe aan `recepten-shapes.ttl`. De nieuwe shapes valideren alle wijn- en bieradviezen (`DRK-001` enz.), de optionele koppeling vanuit `schema:Recipe` via `schema:isRelatedTo`, en de geneste `schema:PropertyValue` voor de serveertemperatuur.

### 1. Optionele koppeling toevoegen binnen `ex:ReceptShape`

Voeg dit blok toe binnen `ex:ReceptShape` (vóór de afsluitende punt `.`) om te controleren dat elke drankkoppeling op een recept verwijst naar een geldig drankadvies:

```turtle
    sh:property [
        sh:path schema:isRelatedTo ;
        sh:node ex:DrankAdviesShape ;
        sh:message "Elke koppeling via schema:isRelatedTo op een recept moet verwijzen naar een geldig drankadvies (DrankAdviesShape)."@nl ;
    ] ;

```

---

### 2. Nieuwe shapes toevoegen aan het einde van `recepten-shapes.ttl`

```turtle
# ==============================================================================
# 4. Validatie van wijn- en bieradviezen (schema:Product / schema:MenuItem)
# ==============================================================================

ex:DrankAdviesShape a sh:NodeShape ;
    sh:targetClass schema:MenuItem ;
    sh:property [
        sh:path dcterms:identifier ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:datatype xsd:string ;
        sh:pattern "^DRK-[0-9]{3,}$" ;
        sh:message "dcterms:identifier op een drankadvies is verplicht en moet het formaat 'DRK-001' volgen."@nl ;
    ] ;
    sh:property [
        sh:path schema:name ;
        sh:minCount 1 ;
        sh:or ( [ sh:datatype rdf:langString ] [ sh:datatype xsd:string ] ) ;
        sh:message "Elk drankadvies moet een naam (schema:name) bevatten."@nl ;
    ] ;
    sh:property [
        sh:path schema:category ;
        sh:minCount 1 ;
        sh:or ( [ sh:datatype rdf:langString ] [ sh:datatype xsd:string ] ) ;
        sh:message "Elk drankadvies moet een categorie (bijv. Witte wijn of Bier) bevatten."@nl ;
    ] ;
    sh:property [
        sh:path schema:description ;
        sh:minCount 1 ;
        sh:or ( [ sh:datatype rdf:langString ] [ sh:datatype xsd:string ] ) ;
        sh:minLength 10 ;
        sh:message "Elk drankadvies moet een korte smaak- en combinatieomschrijving bevatten."@nl ;
    ] ;
    sh:property [
        sh:path schema:additionalProperty ;
        sh:minCount 1 ;
        sh:node ex:ServeertemperatuurShape ;
        sh:message "Elk drankadvies moet minimaal één geldige eigenschap (zoals Serveertemperatuur) bevatten."@nl ;
    ] ;
    sh:property [
        sh:path schema:isRelatedTo ;
        sh:minCount 1 ;
        sh:class schema:Recipe ;
        sh:message "Elk drankadvies moet via schema:isRelatedTo gekoppeld zijn aan minimaal één geldig schema:Recipe."@nl ;
    ] .

# ==============================================================================
# 5. Validatie van serveertemperatuur (schema:PropertyValue)
# ==============================================================================

ex:ServeertemperatuurShape a sh:NodeShape ;
    sh:targetClass schema:PropertyValue ;
    sh:property [
        sh:path schema:name ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:or ( [ sh:datatype rdf:langString ] [ sh:datatype xsd:string ] ) ;
        sh:message "schema:PropertyValue moet een naam (schema:name) hebben."@nl ;
    ] ;
    sh:property [
        sh:path schema:value ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:or ( [ sh:datatype rdf:langString ] [ sh:datatype xsd:string ] ) ;
        sh:message "schema:PropertyValue moet een waarde (schema:value) hebben."@nl ;
    ] .

```

**Direct lokaal testen:**

```bash
python3 valideer_bronnen.py --data recepten.ttl --shapes recepten-shapes.ttl --log recepten-audit.jsonl
Sla onderstaande code op als `recepten-viewer.html` en open het bestand lokaal in je browser. De viewer werkt volledig offline (zero-cloud, zonder externe bibliotheken, zonder `innerHTML` of `eval()`, RAM-only), berekent de SHA-256-hash van `recepten.ttl` en toont bij elk recept automatisch de gekoppelde wijn- en bieradviezen inclusief serveertemperatuur.

```html
<!DOCTYPE html>
<html lang="nl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Lokale RDF/Turtle Recepten- &amp; Drankviewer (Zero-Cloud)</title>
  <style>
    :root {
      --bg: #FFFFFF;
      --surface: #F7F7F7;
      --pairing-bg: #FCF6F6;
      --text: #111111;
      --muted: #3A3A3A;
      --accent: #A31C1C;
      --accent-dark: #7A1414;
      --border: #333333;
      --focus: #005FCC;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      padding: 1.5rem;
      background-color: var(--bg);
      color: var(--text);
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
      font-size: 19px;
      line-height: 1.6;
    }

    main {
      max-width: 60rem;
      margin: 0 auto;
    }

    header {
      border-bottom: 3px solid var(--accent);
      padding-bottom: 1rem;
      margin-bottom: 1.5rem;
    }

    h1 {
      margin: 0 0 0.4rem 0;
      font-size: 1.8rem;
      color: var(--accent);
    }

    p.lead {
      margin: 0;
      color: var(--muted);
    }

    .panel {
      background-color: var(--surface);
      border: 2px solid var(--border);
      padding: 1.25rem;
      margin-bottom: 1.5rem;
    }

    .controls {
      display: flex;
      flex-wrap: wrap;
      gap: 1rem;
      align-items: flex-end;
    }

    .actions {
      display: flex;
      flex-wrap: wrap;
      gap: 0.75rem;
      margin-top: 1rem;
    }

    .field {
      display: flex;
      flex-direction: column;
      flex: 1 1 16rem;
      gap: 0.35rem;
    }

    label {
      font-weight: 700;
    }

    input[type="file"],
    input[type="search"],
    select {
      font-family: inherit;
      font-size: 19px;
      padding: 0.55rem 0.7rem;
      border: 2px solid var(--border);
      background-color: var(--bg);
      color: var(--text);
    }

    button {
      font-family: inherit;
      font-size: 19px;
      font-weight: 700;
      padding: 0.6rem 1.1rem;
      border: 2px solid var(--accent);
      background-color: var(--accent);
      color: #FFFFFF;
      cursor: pointer;
    }

    button.secondary {
      background-color: var(--bg);
      color: var(--accent);
    }

    button.speak-btn {
      font-size: 17px;
      padding: 0.45rem 0.9rem;
    }

    button.speak-btn[aria-pressed="true"] {
      background-color: var(--text);
      border-color: var(--text);
      color: #FFFFFF;
    }

    button:hover:not(:disabled) {
      background-color: var(--accent-dark);
      border-color: var(--accent-dark);
      color: #FFFFFF;
    }

    button:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }

    button:focus-visible,
    input:focus-visible,
    select:focus-visible {
      outline: 3px solid var(--focus);
      outline-offset: 2px;
    }

    .meta-bar {
      margin-top: 1rem;
      padding-top: 0.75rem;
      border-top: 1px solid #999999;
      font-size: 0.9rem;
      word-break: break-all;
    }

    .status {
      font-weight: 700;
      margin: 0 0 1rem 0;
      color: var(--accent);
    }

    .recipe-list {
      list-style: none;
      padding: 0;
      margin: 0;
      display: flex;
      flex-direction: column;
      gap: 1.5rem;
    }

    .recipe-card {
      border: 2px solid var(--border);
      border-left: 6px solid var(--accent);
      padding: 1.25rem 1.4rem;
      background-color: var(--bg);
    }

    .recipe-meta {
      font-size: 0.95rem;
      font-weight: 700;
      color: var(--accent);
      margin-bottom: 0.3rem;
    }

    .recipe-title {
      margin: 0 0 0.4rem 0;
      font-size: 1.35rem;
    }

    .recipe-desc {
      margin: 0 0 0.85rem 0;
    }

    .recipe-facts {
      display: flex;
      flex-wrap: wrap;
      gap: 0.75rem 1.5rem;
      padding: 0.65rem 0.9rem;
      background-color: var(--surface);
      border: 1px solid #CCCCCC;
      margin-bottom: 1rem;
      font-size: 0.95rem;
    }

    .recipe-columns {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(17rem, 1fr));
      gap: 1.25rem;
      margin-bottom: 1rem;
    }

    .sub-heading {
      margin: 0 0 0.5rem 0;
      font-size: 1.05rem;
      color: var(--accent);
      border-bottom: 1px solid #CCCCCC;
      padding-bottom: 0.25rem;
    }

    .ingredient-list,
    .step-list {
      margin: 0;
      padding-left: 1.35rem;
    }

    .ingredient-list li,
    .step-list li {
      margin-bottom: 0.35rem;
    }

    .pairing-box {
      background-color: var(--pairing-bg);
      border: 2px solid var(--accent);
      padding: 0.9rem 1.1rem;
      margin-top: 1rem;
    }

    .pairing-list {
      list-style: none;
      padding: 0;
      margin: 0;
      display: flex;
      flex-direction: column;
      gap: 0.75rem;
    }

    .pairing-item {
      border-top: 1px solid #D9B3B3;
      padding-top: 0.6rem;
    }

    .pairing-item:first-child {
      border-top: none;
      padding-top: 0;
    }

    .pairing-title {
      font-weight: 700;
      margin: 0 0 0.2rem 0;
    }

    .pairing-desc {
      margin: 0;
      font-size: 0.95rem;
    }

    .card-footer {
      margin-top: 1rem;
      display: flex;
      flex-wrap: wrap;
      gap: 0.75rem;
      align-items: center;
    }
  </style>
</head>
<body>
  <main>
    <header>
      <h1>Lokale RDF/Turtle Recepten- &amp; Drankviewer</h1>
      <p class="lead">Zero-cloud client-side viewer voor <code>recepten.ttl</code> (WCAG 2.2 AAA, SHA-256, wijn-/bierkoppeling en lokale spraaksynthese).</p>
    </header>

    <section class="panel" aria-label="Bestand inladen en filteren">
      <div class="controls">
        <div class="field">
          <label for="ttlFile">Kies recepten.ttl</label>
          <input id="ttlFile" type="file" accept=".ttl,.txt">
        </div>

        <div class="field">
          <label for="searchInput">Zoek op gerecht, ingrediënt of drank</label>
          <input id="searchInput" type="search" placeholder="Bijv. mosselen, gember, Muscadet, bier..." disabled>
        </div>

        <div class="field">
          <label for="catSelect">Filter op categorie</label>
          <select id="catSelect" disabled>
            <option value="">Alle categorieën</option>
          </select>
        </div>
      </div>

      <div class="actions">
        <button id="resetBtn" type="button" class="secondary" disabled>Filters wissen</button>
        <button id="stopSpeechBtn" type="button" class="secondary" disabled>Stop voorlezen</button>
      </div>

      <div id="hashOutput" class="meta-bar" aria-live="polite">
        Nog geen bestand ingeladen.
      </div>
      <div id="speechStatus" class="meta-bar" aria-live="polite">
        Spraaksynthese: controleren...
      </div>
    </section>

    <section aria-label="Receptenoverzicht">
      <p id="statusLine" class="status" role="status" aria-live="polite"></p>
      <ul id="recipeList" class="recipe-list"></ul>
    </section>
  </main>

  <script>
    "use strict";

    const fileInput = document.getElementById("ttlFile");
    const searchInput = document.getElementById("searchInput");
    const catSelect = document.getElementById("catSelect");
    const resetBtn = document.getElementById("resetBtn");
    const stopSpeechBtn = document.getElementById("stopSpeechBtn");
    const hashOutput = document.getElementById("hashOutput");
    const speechStatus = document.getElementById("speechStatus");
    const statusLine = document.getElementById("statusLine");
    const recipeList = document.getElementById("recipeList");

    let allRecipes = [];

    const speechSupported =
      typeof window !== "undefined" &&
      "speechSynthesis" in window &&
      typeof window.SpeechSynthesisUtterance === "function";

    let selectedLocalVoice = null;
    let activeSpeakButton = null;

    function detectLocalVoice() {
      if (!speechSupported) {
        speechStatus.textContent = "Spraaksynthese: niet ondersteund door deze browser.";
        return;
      }
      const voices = window.speechSynthesis.getVoices();
      const localVoices = voices.filter((v) => v.localService === true);
      const localDutch = localVoices.find((v) => v.lang && v.lang.toLowerCase().startsWith("nl"));
      selectedLocalVoice = localDutch || localVoices[0] || null;

      if (selectedLocalVoice) {
        speechStatus.textContent = `Lokale spraaksynthese gereed: ${selectedLocalVoice.name} (${selectedLocalVoice.lang}, offline).`;
      } else if (voices.length > 0) {
        speechStatus.textContent = "Geen expliciet lokale stem gedetecteerd; voorlezen uitgeschakeld om cloud-verkeer te voorkomen.";
      } else {
        speechStatus.textContent = "Spraaksynthese: standaard systeemstem (lokaal) beschikbaar.";
      }
    }

    if (speechSupported) {
      detectLocalVoice();
      window.speechSynthesis.addEventListener("voiceschanged", detectLocalVoice);
    } else {
      detectLocalVoice();
    }

    function stopSpeech() {
      if (speechSupported) {
        window.speechSynthesis.cancel();
      }
      if (activeSpeakButton) {
        activeSpeakButton.setAttribute("aria-pressed", "false");
        activeSpeakButton.textContent = "Lees recept voor";
        activeSpeakButton = null;
      }
      stopSpeechBtn.disabled = true;
    }

    function speakRecipe(recipe, btn) {
      if (!speechSupported) return;

      const wasActive = activeSpeakButton === btn;
      stopSpeech();
      if (wasActive) return;

      const parts = [
        `${recipe.name}.`,
        `Categorie: ${recipe.category}.`,
        recipe.yield ? `Voor ${recipe.yield}.` : "",
        recipe.totalTime ? `Totale tijd: ${recipe.totalTime}.` : "",
        recipe.description,
        "Ingrediënten: " + recipe.ingredients.join(", ") + ".",
        "Bereiding: " + recipe.steps.map((s) => `Stap ${s.position}: ${s.text}`).join(" ")
      ];

      if (recipe.pairings.length > 0) {
        parts.push(
          "Wijn- en bieradvies: " +
          recipe.pairings.map((p) => `${p.name} (${p.category}): ${p.description}`).join(" ")
        );
      }

      const utterance = new SpeechSynthesisUtterance(parts.filter(Boolean).join(" "));
      utterance.lang = selectedLocalVoice ? selectedLocalVoice.lang : "nl-NL";
      if (selectedLocalVoice) {
        utterance.voice = selectedLocalVoice;
      }
      utterance.onend = () => { if (activeSpeakButton === btn) stopSpeech(); };
      utterance.onerror = () => { if (activeSpeakButton === btn) stopSpeech(); };

      activeSpeakButton = btn;
      btn.setAttribute("aria-pressed", "true");
      btn.textContent = "Stop voorlezen";
      stopSpeechBtn.disabled = false;

      window.speechSynthesis.speak(utterance);
    }

    async function computeSha256(arrayBuffer) {
      const hashBuffer = await crypto.subtle.digest("SHA-256", arrayBuffer);
      return Array.from(new Uint8Array(hashBuffer))
        .map((b) => b.toString(16).padStart(2, "0"))
        .join("");
    }

    function unescapeTurtleString(str) {
      return str.replace(/\\"/g, '"').replace(/\\\\/g, "\\");
    }

    function formatIsoDuration(iso) {
      if (!iso) return "";
      const m = iso.match(/^PT(?:(\d+)H)?(?:(\d+)M)?$/);
      if (!m) return iso;
      const hours = m[1] ? `${m[1]} uur` : "";
      const mins = m[2] ? `${m[2]} min` : "";
      return [hours, mins].filter(Boolean).join(" ");
    }

    function extractLiterals(block, predicate) {
      const regex = new RegExp(predicate + "\\s+([^;\\.\\]]+)", "g");
      const values = [];
      let match;
      while ((match = regex.exec(block)) !== null) {
        const litRegex = /"((?:\\.|[^"\\])*)"/g;
        let litMatch;
        while ((litMatch = litRegex.exec(match[1])) !== null) {
          values.push(unescapeTurtleString(litMatch[1]));
        }
      }
      return values;
    }

    function extractInteger(block, predicate) {
      const regex = new RegExp(predicate + "\\s+(\\d+)");
      const match = regex.exec(block);
      return match ? Number(match[1]) : 0;
    }

    function extractRefs(block, predicate) {
      const regex = new RegExp(predicate + "\\s+([^;\\.]+)", "g");
      const refs = [];
      let match;
      while ((match = regex.exec(block)) !== null) {
        const refRegex = /<(#[^>]+)>/g;
        let refMatch;
        while ((refMatch = refRegex.exec(match[1])) !== null) {
          refs.push(refMatch[1]);
        }
      }
      return refs;
    }

    function parseRecipesTurtle(text) {
      const cleaned = text.replace(/^\s*#.*$/gm, "");
      const blocks = cleaned.split(/\s+\.\s*(?=\n|$)/);

      const stepsMap = new Map();
      const drinksMap = new Map();
      const rawRecipes = [];

      for (const rawBlock of blocks) {
        const block = rawBlock.trim();
        if (!block.startsWith("<#")) continue;

        const subjMatch = block.match(/^<(#[^>]+)>/);
        if (!subjMatch) continue;
        const subject = subjMatch[1];

        if (/a\s+[^;]*schema:HowToStep/.test(block)) {
          stepsMap.set(subject, {
            position: extractInteger(block, "schema:position"),
            text: extractLiterals(block, "schema:text")[0] || ""
          });
        } else if (/a\s+[^;]*(schema:Product|schema:MenuItem)/.test(block)) {
          const tempMatch = block.match(/schema:value\s+"((?:\\.|[^"\\])*)"/);
          drinksMap.set(subject, {
            subject,
            id: extractLiterals(block, "dcterms:identifier")[0] || "",
            name: extractLiterals(block, "schema:name")[0] || subject,
            category: extractLiterals(block, "schema:category")[0] || "Drank",
            description: extractLiterals(block, "schema:description")[0] || "",
            temperature: tempMatch ? unescapeTurtleString(tempMatch[1]) : "",
            relatedRecipes: extractRefs(block, "schema:isRelatedTo")
          });
        } else if (/a\s+[^;]*schema:Recipe/.test(block)) {
          rawRecipes.push({
            subject,
            id: extractLiterals(block, "dcterms:identifier")[0] || "",
            name: extractLiterals(block, "schema:name")[0] || "(Zonder naam)",
            description: extractLiterals(block, "schema:description")[0] || "",
            category: extractLiterals(block, "schema:recipeCategory")[0] || "Overig",
            cuisine: extractLiterals(block, "schema:recipeCuisine")[0] || "",
            prepTime: formatIsoDuration(extractLiterals(block, "schema:prepTime")[0]),
            cookTime: formatIsoDuration(extractLiterals(block, "schema:cookTime")[0]),
            totalTime: formatIsoDuration(extractLiterals(block, "schema:totalTime")[0]),
            yield: extractLiterals(block, "schema:recipeYield")[0] || "",
            keywords: extractLiterals(block, "schema:keywords")[0] || "",
            ingredients: extractLiterals(block, "schema:recipeIngredient"),
            stepRefs: extractRefs(block, "schema:recipeInstructions"),
            relatedDrinkRefs: extractRefs(block, "schema:isRelatedTo")
          });
        }
      }

      return rawRecipes.map((rec) => {
        const steps = rec.stepRefs
          .map((ref) => stepsMap.get(ref))
          .filter(Boolean)
          .sort((a, b) => a.position - b.position);

        const pairingSet = new Map();
        for (const dRef of rec.relatedDrinkRefs) {
          const drink = drinksMap.get(dRef);
          if (drink) pairingSet.set(drink.subject, drink);
        }
        for (const drink of drinksMap.values()) {
          if (drink.relatedRecipes.includes(rec.subject)) {
            pairingSet.set(drink.subject, drink);
          }
        }

        return {
          ...rec,
          steps,
          pairings: Array.from(pairingSet.values())
        };
      });
    }

    function populateCategories(recipes) {
      catSelect.replaceChildren();
      const allOpt = document.createElement("option");
      allOpt.value = "";
      allOpt.textContent = "Alle categorieën";
      catSelect.appendChild(allOpt);

      const categories = Array.from(new Set(recipes.map((r) => r.category))).sort();
      for (const cat of categories) {
        const opt = document.createElement("option");
        opt.value = cat;
        opt.textContent = cat;
        catSelect.appendChild(opt);
      }
    }

    function renderRecipes() {
      stopSpeech();

      const query = searchInput.value.trim().toLowerCase();
      const selectedCat = catSelect.value;

      const filtered = allRecipes.filter((rec) => {
        if (selectedCat && rec.category !== selectedCat) return false;
        if (!query) return true;
        const haystack = [
          rec.id,
          rec.name,
          rec.description,
          rec.category,
          rec.cuisine,
          rec.keywords,
          rec.ingredients.join(" "),
          rec.pairings.map((p) => `${p.name} ${p.category} ${p.description}`).join(" ")
        ].join(" ").toLowerCase();
        return haystack.includes(query);
      });

      statusLine.textContent = `Getoond: ${filtered.length} van ${allRecipes.length} recepten`;
      recipeList.replaceChildren();

      const canSpeakLocally =
        speechSupported &&
        (selectedLocalVoice !== null || window.speechSynthesis.getVoices().length === 0);

      const fragment = document.createDocumentFragment();

      for (const rec of filtered) {
        const li = document.createElement("li");
        li.className = "recipe-card";

        const meta = document.createElement("div");
        meta.className = "recipe-meta";
        meta.textContent = `[${rec.id}] — ${rec.category}${rec.cuisine ? " — " + rec.cuisine : ""}`;

        const h2 = document.createElement("h2");
        h2.className = "recipe-title";
        h2.textContent = rec.name;

        const desc = document.createElement("p");
        desc.className = "recipe-desc";
        desc.textContent = rec.description;

        const facts = document.createElement("div");
        facts.className = "recipe-facts";
        const factItems = [
          rec.yield ? `Porties: ${rec.yield}` : "",
          rec.prepTime ? `Voorbereiding: ${rec.prepTime}` : "",
          rec.cookTime ? `Bereiding: ${rec.cookTime}` : "",
          rec.totalTime ? `Totaal: ${rec.totalTime}` : ""
        ].filter(Boolean);

        for (const text of factItems) {
          const span = document.createElement("span");
          span.textContent = text;
          facts.appendChild(span);
        }

        const cols = document.createElement("div");
        cols.className = "recipe-columns";

        const ingCol = document.createElement("div");
        const ingHeading = document.createElement("h3");
        ingHeading.className = "sub-heading";
        ingHeading.textContent = "Ingrediënten";
        const ingUl = document.createElement("ul");
        ingUl.className = "ingredient-list";
        for (const ing of rec.ingredients) {
          const item = document.createElement("li");
          item.textContent = ing;
          ingUl.appendChild(item);
        }
        ingCol.appendChild(ingHeading);
        ingCol.appendChild(ingUl);

        const stepCol = document.createElement("div");
        const stepHeading = document.createElement("h3");
        stepHeading.className = "sub-heading";
        stepHeading.textContent = "Bereidingsstappen";
        const stepOl = document.createElement("ol");
        stepOl.className = "step-list";
        for (const step of rec.steps) {
          const item = document.createElement("li");
          item.textContent = step.text;
          stepOl.appendChild(item);
        }
        stepCol.appendChild(stepHeading);
        stepCol.appendChild(stepOl);

        cols.appendChild(ingCol);
        cols.appendChild(stepCol);

        li.appendChild(meta);
        li.appendChild(h2);
        li.appendChild(desc);
        if (factItems.length > 0) li.appendChild(facts);
        li.appendChild(cols);

        if (rec.pairings.length > 0) {
          const pairingBox = document.createElement("div");
          pairingBox.className = "pairing-box";

          const pairingHeading = document.createElement("h3");
          pairingHeading.className = "sub-heading";
          pairingHeading.textContent = "Gekoppeld Wijn- & Bieradvies";
          pairingBox.appendChild(pairingHeading);

          const pUl = document.createElement("ul");
          pUl.className = "pairing-list";

          for (const p of rec.pairings) {
            const pLi = document.createElement("li");
            pLi.className = "pairing-item";

            const pTitle = document.createElement("p");
            pTitle.className = "pairing-title";
            const tempLabel = p.temperature ? ` | Serveertemperatuur: ${p.temperature}` : "";
            pTitle.textContent = `${p.name} (${p.category}${tempLabel})`;

            const pDesc = document.createElement("p");
            pDesc.className = "pairing-desc";
            pDesc.textContent = p.description;

            pLi.appendChild(pTitle);
            pLi.appendChild(pDesc);
            pUl.appendChild(pLi);
          }

          pairingBox.appendChild(pUl);
          li.appendChild(pairingBox);
        }

        if (canSpeakLocally) {
          const footer = document.createElement("div");
          footer.className = "card-footer";
          const speakBtn = document.createElement("button");
          speakBtn.type = "button";
          speakBtn.className = "secondary speak-btn";
          speakBtn.setAttribute("aria-pressed", "false");
          speakBtn.setAttribute("aria-label", `Lees recept voor: ${rec.name}`);
          speakBtn.textContent = "Lees recept voor";
          speakBtn.addEventListener("click", () => speakRecipe(rec, speakBtn));
          footer.appendChild(speakBtn);
          li.appendChild(footer);
        }

        fragment.appendChild(li);
      }

      recipeList.appendChild(fragment);
    }

    stopSpeechBtn.addEventListener("click", stopSpeech);

    fileInput.addEventListener("change", async (event) => {
      const file = event.target.files[0];
      if (!file) return;

      const buffer = await file.arrayBuffer();
      const sha256 = await computeSha256(buffer);
      const text = new TextDecoder("utf-8").decode(buffer);

      allRecipes = parseRecipesTurtle(text);
      hashOutput.textContent = `Bestand: ${file.name} (${file.size} bytes) | SHA-256: ${sha256}`;

      searchInput.disabled = false;
      catSelect.disabled = false;
      resetBtn.disabled = false;

      populateCategories(allRecipes);
      renderRecipes();
    });

    searchInput.addEventListener("input", renderRecipes);
    catSelect.addEventListener("change", renderRecipes);

    resetBtn.addEventListener("click", () => {
      searchInput.value = "";
      catSelect.value = "";
      renderRecipes();
      searchInput.focus();
    });

    window.addEventListener("beforeunload", stopSpeech);
  </script>
</body>
</html>

```
Hier zijn drie SPARQL 1.1-queries die direct aansluiten op het uitgebreide `recepten.ttl` (met zowel `schema:Recipe` als de gekoppelde wijn- en bieradviezen).

### 1. Recepten met gekoppelde wijn- en bieradviezen en serveertemperatuur

```sparql
PREFIX schema:  <https://schema.org/>
PREFIX dcterms: <http://purl.org/dc/terms/>

SELECT ?receptId ?receptNaam ?drankCategorie ?drankNaam ?temperatuur ?drankOmschrijving
WHERE {
  ?recept a schema:Recipe ;
          dcterms:identifier ?receptId ;
          schema:name ?receptNaam ;
          schema:isRelatedTo ?drank .
  ?drank a schema:MenuItem ;
         schema:name ?drankNaam ;
         schema:category ?drankCategorie ;
         schema:description ?drankOmschrijving .
  OPTIONAL {
    ?drank schema:additionalProperty ?prop .
    ?prop schema:name "Serveertemperatuur"@nl ;
          schema:value ?temperatuur .
  }
}
ORDER BY ?receptId ?drankCategorie ?drankNaam

```

---

### 2. Filteren op ingrediënt (case-insensitive, bijv. "gember") met bereidingstijd

```sparql
PREFIX schema:  <https://schema.org/>
PREFIX dcterms: <http://purl.org/dc/terms/>

SELECT DISTINCT ?receptId ?receptNaam ?categorie ?totaleTijd ?ingredient
WHERE {
  ?recept a schema:Recipe ;
          dcterms:identifier ?receptId ;
          schema:name ?receptNaam ;
          schema:recipeCategory ?categorie ;
          schema:totalTime ?totaleTijd ;
          schema:recipeIngredient ?ingredient .
  FILTER (CONTAINS(LCASE(STR(?ingredient)), "gember"))
}
ORDER BY ?totaleTijd ?receptNaam

```

---

### 3. Overzicht per recept: aantal ingrediënten, stappen en gekoppelde dranken

```sparql
PREFIX schema:  <https://schema.org/>
PREFIX dcterms: <http://purl.org/dc/terms/>

SELECT ?receptId ?receptNaam ?porties
       (COUNT(DISTINCT ?ing) AS ?aantalIngredienten)
       (COUNT(DISTINCT ?stap) AS ?aantalStappen)
       (COUNT(DISTINCT ?drank) AS ?aantalDrankadviezen)
WHERE {
  ?recept a schema:Recipe ;
          dcterms:identifier ?receptId ;
          schema:name ?receptNaam ;
          schema:recipeYield ?porties ;
          schema:recipeIngredient ?ing ;
          schema:recipeInstructions ?stap .
  OPTIONAL { ?recept schema:isRelatedTo ?drank . }
}
GROUP BY ?receptId ?receptNaam ?porties
ORDER BY ?receptId

```

---

**Lokaal uitvoeren met Python (`rdflib`):**

```python
from rdflib import Graph

g = Graph()
g.parse("recepten.ttl", format="turtle")

with open("query.rq", encoding="utf-8") as f:
    for rij in g.query(f.read()):
        print([str(v) if v is not None else "" for v in rij])

Hier is de uitgebreide `recepten-viewer.html`. Je kunt nu naast `recepten.ttl` ook je lokale fotomap (`./media/`) selecteren. De viewer koppelt elke `schema:image`-verwijzing (zoals `<./media/mosselen.jpg>`) op bestandsnaam aan de ingeladen foto's en toont ze direct in het geheugen (RAM-only via `URL.createObjectURL`, zonder upload of cloud).

```html
<!DOCTYPE html>
<html lang="nl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Lokale RDF/Turtle Recepten- &amp; Drankviewer (Zero-Cloud)</title>
  <style>
    :root {
      --bg: #FFFFFF;
      --surface: #F7F7F7;
      --pairing-bg: #FCF6F6;
      --text: #111111;
      --muted: #3A3A3A;
      --accent: #A31C1C;
      --accent-dark: #7A1414;
      --border: #333333;
      --focus: #005FCC;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      padding: 1.5rem;
      background-color: var(--bg);
      color: var(--text);
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
      font-size: 19px;
      line-height: 1.6;
    }

    main {
      max-width: 60rem;
      margin: 0 auto;
    }

    header {
      border-bottom: 3px solid var(--accent);
      padding-bottom: 1rem;
      margin-bottom: 1.5rem;
    }

    h1 {
      margin: 0 0 0.4rem 0;
      font-size: 1.8rem;
      color: var(--accent);
    }

    p.lead {
      margin: 0;
      color: var(--muted);
    }

    .panel {
      background-color: var(--surface);
      border: 2px solid var(--border);
      padding: 1.25rem;
      margin-bottom: 1.5rem;
    }

    .controls {
      display: flex;
      flex-wrap: wrap;
      gap: 1rem;
      align-items: flex-end;
    }

    .actions {
      display: flex;
      flex-wrap: wrap;
      gap: 0.75rem;
      margin-top: 1rem;
    }

    .field {
      display: flex;
      flex-direction: column;
      flex: 1 1 15rem;
      gap: 0.35rem;
    }

    label {
      font-weight: 700;
    }

    input[type="file"],
    input[type="search"],
    select {
      font-family: inherit;
      font-size: 19px;
      padding: 0.55rem 0.7rem;
      border: 2px solid var(--border);
      background-color: var(--bg);
      color: var(--text);
    }

    button {
      font-family: inherit;
      font-size: 19px;
      font-weight: 700;
      padding: 0.6rem 1.1rem;
      border: 2px solid var(--accent);
      background-color: var(--accent);
      color: #FFFFFF;
      cursor: pointer;
    }

    button.secondary {
      background-color: var(--bg);
      color: var(--accent);
    }

    button.speak-btn {
      font-size: 17px;
      padding: 0.45rem 0.9rem;
    }

    button.speak-btn[aria-pressed="true"] {
      background-color: var(--text);
      border-color: var(--text);
      color: #FFFFFF;
    }

    button:hover:not(:disabled) {
      background-color: var(--accent-dark);
      border-color: var(--accent-dark);
      color: #FFFFFF;
    }

    button:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }

    button:focus-visible,
    input:focus-visible,
    select:focus-visible {
      outline: 3px solid var(--focus);
      outline-offset: 2px;
    }

    .meta-bar {
      margin-top: 0.85rem;
      padding-top: 0.7rem;
      border-top: 1px solid #999999;
      font-size: 0.9rem;
      word-break: break-all;
    }

    .status {
      font-weight: 700;
      margin: 0 0 1rem 0;
      color: var(--accent);
    }

    .recipe-list {
      list-style: none;
      padding: 0;
      margin: 0;
      display: flex;
      flex-direction: column;
      gap: 1.5rem;
    }

    .recipe-card {
      border: 2px solid var(--border);
      border-left: 6px solid var(--accent);
      padding: 1.25rem 1.4rem;
      background-color: var(--bg);
    }

    .recipe-meta {
      font-size: 0.95rem;
      font-weight: 700;
      color: var(--accent);
      margin-bottom: 0.3rem;
    }

    .recipe-title {
      margin: 0 0 0.4rem 0;
      font-size: 1.35rem;
    }

    .recipe-desc {
      margin: 0 0 0.85rem 0;
    }

    .recipe-figure {
      margin: 0 0 1rem 0;
    }

    .recipe-image {
      display: block;
      max-width: 100%;
      max-height: 22rem;
      width: auto;
      height: auto;
      border: 2px solid var(--border);
      object-fit: cover;
    }

    .recipe-figcaption {
      font-size: 0.85rem;
      color: var(--muted);
      margin-top: 0.3rem;
    }

    .recipe-facts {
      display: flex;
      flex-wrap: wrap;
      gap: 0.75rem 1.5rem;
      padding: 0.65rem 0.9rem;
      background-color: var(--surface);
      border: 1px solid #CCCCCC;
      margin-bottom: 1rem;
      font-size: 0.95rem;
    }

    .recipe-columns {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(17rem, 1fr));
      gap: 1.25rem;
      margin-bottom: 1rem;
    }

    .sub-heading {
      margin: 0 0 0.5rem 0;
      font-size: 1.05rem;
      color: var(--accent);
      border-bottom: 1px solid #CCCCCC;
      padding-bottom: 0.25rem;
    }

    .ingredient-list,
    .step-list {
      margin: 0;
      padding-left: 1.35rem;
    }

    .ingredient-list li,
    .step-list li {
      margin-bottom: 0.35rem;
    }

    .pairing-box {
      background-color: var(--pairing-bg);
      border: 2px solid var(--accent);
      padding: 0.9rem 1.1rem;
      margin-top: 1rem;
    }

    .pairing-list {
      list-style: none;
      padding: 0;
      margin: 0;
      display: flex;
      flex-direction: column;
      gap: 0.75rem;
    }

    .pairing-item {
      border-top: 1px solid #D9B3B3;
      padding-top: 0.6rem;
    }

    .pairing-item:first-child {
      border-top: none;
      padding-top: 0;
    }

    .pairing-title {
      font-weight: 700;
      margin: 0 0 0.2rem 0;
    }

    .pairing-desc {
      margin: 0;
      font-size: 0.95rem;
    }

    .card-footer {
      margin-top: 1rem;
      display: flex;
      flex-wrap: wrap;
      gap: 0.75rem;
      align-items: center;
    }
  </style>
</head>
<body>
  <main>
    <header>
      <h1>Lokale RDF/Turtle Recepten- &amp; Drankviewer</h1>
      <p class="lead">Zero-cloud client-side viewer voor <code>recepten.ttl</code> en lokale <code>./media/</code>-foto's (WCAG 2.2 AAA, SHA-256, wijn-/bierkoppeling en lokale spraaksynthese).</p>
    </header>

    <section class="panel" aria-label="Bestanden inladen en filteren">
      <div class="controls">
        <div class="field">
          <label for="ttlFile">1. Kies recepten.ttl</label>
          <input id="ttlFile" type="file" accept=".ttl,.txt">
        </div>

        <div class="field">
          <label for="mediaFolder">2. Kies lokale fotomap (./media/)</label>
          <input id="mediaFolder" type="file" accept="image/*" webkitdirectory multiple>
        </div>

        <div class="field">
          <label for="searchInput">Zoek op gerecht, ingrediënt of drank</label>
          <input id="searchInput" type="search" placeholder="Bijv. mosselen, gember, Muscadet, bier..." disabled>
        </div>

        <div class="field">
          <label for="catSelect">Filter op categorie</label>
          <select id="catSelect" disabled>
            <option value="">Alle categorieën</option>
          </select>
        </div>
      </div>

      <div class="actions">
        <button id="resetBtn" type="button" class="secondary" disabled>Filters wissen</button>
        <button id="stopSpeechBtn" type="button" class="secondary" disabled>Stop voorlezen</button>
      </div>

      <div id="hashOutput" class="meta-bar" aria-live="polite">
        Nog geen recepten.ttl ingeladen.
      </div>
      <div id="mediaStatus" class="meta-bar" aria-live="polite">
        Lokale media: nog geen fotomap geselecteerd.
      </div>
      <div id="speechStatus" class="meta-bar" aria-live="polite">
        Spraaksynthese: controleren...
      </div>
    </section>

    <section aria-label="Receptenoverzicht">
      <p id="statusLine" class="status" role="status" aria-live="polite"></p>
      <ul id="recipeList" class="recipe-list"></ul>
    </section>
  </main>

  <script>
    "use strict";

    const fileInput = document.getElementById("ttlFile");
    const mediaFolderInput = document.getElementById("mediaFolder");
    const searchInput = document.getElementById("searchInput");
    const catSelect = document.getElementById("catSelect");
    const resetBtn = document.getElementById("resetBtn");
    const stopSpeechBtn = document.getElementById("stopSpeechBtn");
    const hashOutput = document.getElementById("hashOutput");
    const mediaStatus = document.getElementById("mediaStatus");
    const speechStatus = document.getElementById("speechStatus");
    const statusLine = document.getElementById("statusLine");
    const recipeList = document.getElementById("recipeList");

    let allRecipes = [];
    const mediaUrlMap = new Map();

    const speechSupported =
      typeof window !== "undefined" &&
      "speechSynthesis" in window &&
      typeof window.SpeechSynthesisUtterance === "function";

    let selectedLocalVoice = null;
    let activeSpeakButton = null;

    function clearMediaUrls() {
      for (const url of mediaUrlMap.values()) {
        URL.revokeObjectURL(url);
      }
      mediaUrlMap.clear();
    }

    function extractFileName(pathStr) {
      if (!pathStr) return "";
      const clean = pathStr.split("?")[0].split("#")[0];
      const parts = clean.split("/");
      return parts[parts.length - 1].toLowerCase();
    }

    function detectLocalVoice() {
      if (!speechSupported) {
        speechStatus.textContent = "Spraaksynthese: niet ondersteund door deze browser.";
        return;
      }
      const voices = window.speechSynthesis.getVoices();
      const localVoices = voices.filter((v) => v.localService === true);
      const localDutch = localVoices.find((v) => v.lang && v.lang.toLowerCase().startsWith("nl"));
      selectedLocalVoice = localDutch || localVoices[0] || null;

      if (selectedLocalVoice) {
        speechStatus.textContent = `Lokale spraaksynthese gereed: ${selectedLocalVoice.name} (${selectedLocalVoice.lang}, offline).`;
      } else if (voices.length > 0) {
        speechStatus.textContent = "Geen expliciet lokale stem gedetecteerd; voorlezen uitgeschakeld om cloud-verkeer te voorkomen.";
      } else {
        speechStatus.textContent = "Spraaksynthese: standaard systeemstem (lokaal) beschikbaar.";
      }
    }

    if (speechSupported) {
      detectLocalVoice();
      window.speechSynthesis.addEventListener("voiceschanged", detectLocalVoice);
    } else {
      detectLocalVoice();
    }

    function stopSpeech() {
      if (speechSupported) {
        window.speechSynthesis.cancel();
      }
      if (activeSpeakButton) {
        activeSpeakButton.setAttribute("aria-pressed", "false");
        activeSpeakButton.textContent = "Lees recept voor";
        activeSpeakButton = null;
      }
      stopSpeechBtn.disabled = true;
    }

    function speakRecipe(recipe, btn) {
      if (!speechSupported) return;

      const wasActive = activeSpeakButton === btn;
      stopSpeech();
      if (wasActive) return;

      const parts = [
        `${recipe.name}.`,
        `Categorie: ${recipe.category}.`,
        recipe.yield ? `Voor ${recipe.yield}.` : "",
        recipe.totalTime ? `Totale tijd: ${recipe.totalTime}.` : "",
        recipe.description,
        "Ingrediënten: " + recipe.ingredients.join(", ") + ".",
        "Bereiding: " + recipe.steps.map((s) => `Stap ${s.position}: ${s.text}`).join(" ")
      ];

      if (recipe.pairings.length > 0) {
        parts.push(
          "Wijn- en bieradvies: " +
          recipe.pairings.map((p) => `${p.name} (${p.category}): ${p.description}`).join(" ")
        );
      }

      const utterance = new SpeechSynthesisUtterance(parts.filter(Boolean).join(" "));
      utterance.lang = selectedLocalVoice ? selectedLocalVoice.lang : "nl-NL";
      if (selectedLocalVoice) {
        utterance.voice = selectedLocalVoice;
      }
      utterance.onend = () => { if (activeSpeakButton === btn) stopSpeech(); };
      utterance.onerror = () => { if (activeSpeakButton === btn) stopSpeech(); };

      activeSpeakButton = btn;
      btn.setAttribute("aria-pressed", "true");
      btn.textContent = "Stop voorlezen";
      stopSpeechBtn.disabled = false;

      window.speechSynthesis.speak(utterance);
    }

    async function computeSha256(arrayBuffer) {
      const hashBuffer = await crypto.subtle.digest("SHA-256", arrayBuffer);
      return Array.from(new Uint8Array(hashBuffer))
        .map((b) => b.toString(16).padStart(2, "0"))
        .join("");
    }

    function unescapeTurtleString(str) {
      return str.replace(/\\"/g, '"').replace(/\\\\/g, "\\");
    }

    function formatIsoDuration(iso) {
      if (!iso) return "";
      const m = iso.match(/^PT(?:(\d+)H)?(?:(\d+)M)?$/);
      if (!m) return iso;
      const hours = m[1] ? `${m[1]} uur` : "";
      const mins = m[2] ? `${m[2]} min` : "";
      return [hours, mins].filter(Boolean).join(" ");
    }

    function extractLiterals(block, predicate) {
      const regex = new RegExp(predicate + "\\s+([^;\\.\\]]+)", "g");
      const values = [];
      let match;
      while ((match = regex.exec(block)) !== null) {
        const litRegex = /"((?:\\.|[^"\\])*)"/g;
        let litMatch;
        while ((litMatch = litRegex.exec(match[1])) !== null) {
          values.push(unescapeTurtleString(litMatch[1]));
        }
      }
      return values;
    }

    function extractInteger(block, predicate) {
      const regex = new RegExp(predicate + "\\s+(\\d+)");
      const match = regex.exec(block);
      return match ? Number(match[1]) : 0;
    }

    function extractRefs(block, predicate) {
      const regex = new RegExp(predicate + "\\s+([^;\\.]+)", "g");
      const refs = [];
      let match;
      while ((match = regex.exec(block)) !== null) {
        const refRegex = /<(#[^>]+)>/g;
        let refMatch;
        while ((refMatch = refRegex.exec(match[1])) !== null) {
          refs.push(refMatch[1]);
        }
      }
      return refs;
    }

    function extractFirstIri(block, predicate) {
      const regex = new RegExp(predicate + "\\s+<([^>]+)>");
      const match = regex.exec(block);
      return match ? match[1] : "";
    }

    function parseRecipesTurtle(text) {
      const cleaned = text.replace(/^\s*#.*$/gm, "");
      const blocks = cleaned.split(/\s+\.\s*(?=\n|$)/);

      const stepsMap = new Map();
      const drinksMap = new Map();
      const rawRecipes = [];

      for (const rawBlock of blocks) {
        const block = rawBlock.trim();
        if (!block.startsWith("<#")) continue;

        const subjMatch = block.match(/^<(#[^>]+)>/);
        if (!subjMatch) continue;
        const subject = subjMatch[1];

        if (/a\s+[^;]*schema:HowToStep/.test(block)) {
          stepsMap.set(subject, {
            position: extractInteger(block, "schema:position"),
            text: extractLiterals(block, "schema:text")[0] || ""
          });
        } else if (/a\s+[^;]*(schema:Product|schema:MenuItem)/.test(block)) {
          const tempMatch = block.match(/schema:value\s+"((?:\\.|[^"\\])*)"/);
          drinksMap.set(subject, {
            subject,
            id: extractLiterals(block, "dcterms:identifier")[0] || "",
            name: extractLiterals(block, "schema:name")[0] || subject,
            category: extractLiterals(block, "schema:category")[0] || "Drank",
            description: extractLiterals(block, "schema:description")[0] || "",
            temperature: tempMatch ? unescapeTurtleString(tempMatch[1]) : "",
            relatedRecipes: extractRefs(block, "schema:isRelatedTo")
          });
        } else if (/a\s+[^;]*schema:Recipe/.test(block)) {
          rawRecipes.push({
            subject,
            id: extractLiterals(block, "dcterms:identifier")[0] || "",
            name: extractLiterals(block, "schema:name")[0] || "(Zonder naam)",
            description: extractLiterals(block, "schema:description")[0] || "",
            category: extractLiterals(block, "schema:recipeCategory")[0] || "Overig",
            cuisine: extractLiterals(block, "schema:recipeCuisine")[0] || "",
            prepTime: formatIsoDuration(extractLiterals(block, "schema:prepTime")[0]),
            cookTime: formatIsoDuration(extractLiterals(block, "schema:cookTime")[0]),
            totalTime: formatIsoDuration(extractLiterals(block, "schema:totalTime")[0]),
            yield: extractLiterals(block, "schema:recipeYield")[0] || "",
            imagePath: extractFirstIri(block, "schema:image"),
            keywords: extractLiterals(block, "schema:keywords")[0] || "",
            ingredients: extractLiterals(block, "schema:recipeIngredient"),
            stepRefs: extractRefs(block, "schema:recipeInstructions"),
            relatedDrinkRefs: extractRefs(block, "schema:isRelatedTo")
          });
        }
      }

      return rawRecipes.map((rec) => {
        const steps = rec.stepRefs
          .map((ref) => stepsMap.get(ref))
          .filter(Boolean)
          .sort((a, b) => a.position - b.position);

        const pairingSet = new Map();
        for (const dRef of rec.relatedDrinkRefs) {
          const drink = drinksMap.get(dRef);
          if (drink) pairingSet.set(drink.subject, drink);
        }
        for (const drink of drinksMap.values()) {
          if (drink.relatedRecipes.includes(rec.subject)) {
            pairingSet.set(drink.subject, drink);
          }
        }

        return {
          ...rec,
          steps,
          pairings: Array.from(pairingSet.values())
        };
      });
    }

    function populateCategories(recipes) {
      catSelect.replaceChildren();
      const allOpt = document.createElement("option");
      allOpt.value = "";
      allOpt.textContent = "Alle categorieën";
      catSelect.appendChild(allOpt);

      const categories = Array.from(new Set(recipes.map((r) => r.category))).sort();
      for (const cat of categories) {
        const opt = document.createElement("option");
        opt.value = cat;
        opt.textContent = cat;
        catSelect.appendChild(opt);
      }
    }

    function renderRecipes() {
      stopSpeech();

      if (allRecipes.length === 0) {
        statusLine.textContent = "";
        recipeList.replaceChildren();
        return;
      }

      const query = searchInput.value.trim().toLowerCase();
      const selectedCat = catSelect.value;

      const filtered = allRecipes.filter((rec) => {
        if (selectedCat && rec.category !== selectedCat) return false;
        if (!query) return true;
        const haystack = [
          rec.id,
          rec.name,
          rec.description,
          rec.category,
          rec.cuisine,
          rec.keywords,
          rec.ingredients.join(" "),
          rec.pairings.map((p) => `${p.name} ${p.category} ${p.description}`).join(" ")
        ].join(" ").toLowerCase();
        return haystack.includes(query);
      });

      statusLine.textContent = `Getoond: ${filtered.length} van ${allRecipes.length} recepten`;
      recipeList.replaceChildren();

      const canSpeakLocally =
        speechSupported &&
        (selectedLocalVoice !== null || window.speechSynthesis.getVoices().length === 0);

      const fragment = document.createDocumentFragment();

      for (const rec of filtered) {
        const li = document.createElement("li");
        li.className = "recipe-card";

        const meta = document.createElement("div");
        meta.className = "recipe-meta";
        meta.textContent = `[${rec.id}] — ${rec.category}${rec.cuisine ? " — " + rec.cuisine : ""}`;

        const h2 = document.createElement("h2");
        h2.className = "recipe-title";
        h2.textContent = rec.name;

        const desc = document.createElement("p");
        desc.className = "recipe-desc";
        desc.textContent = rec.description;

        li.appendChild(meta);
        li.appendChild(h2);
        li.appendChild(desc);

        if (rec.imagePath) {
          const fileName = extractFileName(rec.imagePath);
          const matchedUrl = mediaUrlMap.get(fileName);
          if (matchedUrl) {
            const figure = document.createElement("figure");
            figure.className = "recipe-figure";

            const img = document.createElement("img");
            img.className = "recipe-image";
            img.src = matchedUrl;
            img.alt = `Foto bij recept: ${rec.name}`;

            const caption = document.createElement("figcaption");
            caption.className = "recipe-figcaption";
            caption.textContent = `Lokale afbeelding: ${rec.imagePath}`;

            figure.appendChild(img);
            figure.appendChild(caption);
            li.appendChild(figure);
          }
        }

        const facts = document.createElement("div");
        facts.className = "recipe-facts";
        const factItems = [
          rec.yield ? `Porties: ${rec.yield}` : "",
          rec.prepTime ? `Voorbereiding: ${rec.prepTime}` : "",
          rec.cookTime ? `Bereiding: ${rec.cookTime}` : "",
          rec.totalTime ? `Totaal: ${rec.totalTime}` : ""
        ].filter(Boolean);

        for (const text of factItems) {
          const span = document.createElement("span");
          span.textContent = text;
          facts.appendChild(span);
        }

        const cols = document.createElement("div");
        cols.className = "recipe-columns";

        const ingCol = document.createElement("div");
        const ingHeading = document.createElement("h3");
        ingHeading.className = "sub-heading";
        ingHeading.textContent = "Ingrediënten";
        const ingUl = document.createElement("ul");
        ingUl.className = "ingredient-list";
        for (const ing of rec.ingredients) {
          const item = document.createElement("li");
          item.textContent = ing;
          ingUl.appendChild(item);
        }
        ingCol.appendChild(ingHeading);
        ingCol.appendChild(ingUl);

        const stepCol = document.createElement("div");
        const stepHeading = document.createElement("h3");
        stepHeading.className = "sub-heading";
        stepHeading.textContent = "Bereidingsstappen";
        const stepOl = document.createElement("ol");
        stepOl.className = "step-list";
        for (const step of rec.steps) {
          const item = document.createElement("li");
          item.textContent = step.text;
          stepOl.appendChild(item);
        }
        stepCol.appendChild(stepHeading);
        stepCol.appendChild(stepOl);

        cols.appendChild(ingCol);
        cols.appendChild(stepCol);

        if (factItems.length > 0) li.appendChild(facts);
        li.appendChild(cols);

        if (rec.pairings.length > 0) {
          const pairingBox = document.createElement("div");
          pairingBox.className = "pairing-box";

          const pairingHeading = document.createElement("h3");
          pairingHeading.className = "sub-heading";
          pairingHeading.textContent = "Gekoppeld Wijn- & Bieradvies";
          pairingBox.appendChild(pairingHeading);

          const pUl = document.createElement("ul");
          pUl.className = "pairing-list";

          for (const p of rec.pairings) {
            const pLi = document.createElement("li");
            pLi.className = "pairing-item";

            const pTitle = document.createElement("p");
            pTitle.className = "pairing-title";
            const tempLabel = p.temperature ? ` | Serveertemperatuur: ${p.temperature}` : "";
            pTitle.textContent = `${p.name} (${p.category}${tempLabel})`;

            const pDesc = document.createElement("p");
            pDesc.className = "pairing-desc";
            pDesc.textContent = p.description;

            pLi.appendChild(pTitle);
            pLi.appendChild(pDesc);
            pUl.appendChild(pLi);
          }

          pairingBox.appendChild(pUl);
          li.appendChild(pairingBox);
        }

        if (canSpeakLocally) {
          const footer = document.createElement("div");
          footer.className = "card-footer";
          const speakBtn = document.createElement("button");
          speakBtn.type = "button";
          speakBtn.className = "secondary speak-btn";
          speakBtn.setAttribute("aria-pressed", "false");
          speakBtn.setAttribute("aria-label", `Lees recept voor: ${rec.name}`);
          speakBtn.textContent = "Lees recept voor";
          speakBtn.addEventListener("click", () => speakRecipe(rec, speakBtn));
          footer.appendChild(speakBtn);
          li.appendChild(footer);
        }

        fragment.appendChild(li);
      }

      recipeList.appendChild(fragment);
    }

    stopSpeechBtn.addEventListener("click", stopSpeech);

    mediaFolderInput.addEventListener("change", (event) => {
      clearMediaUrls();
      const files = Array.from(event.target.files || []);
      let imageCount = 0;

      for (const file of files) {
        if (!file.type.startsWith("image/")) continue;
        const key = file.name.toLowerCase();
        mediaUrlMap.set(key, URL.createObjectURL(file));
        imageCount += 1;
      }

      mediaStatus.textContent = `Lokale media: ${imageCount} afbeelding(en) gekoppeld in RAM.`;
      renderRecipes();
    });

    fileInput.addEventListener("change", async (event) => {
      const file = event.target.files[0];
      if (!file) return;

      const buffer = await file.arrayBuffer();
      const sha256 = await computeSha256(buffer);
      const text = new TextDecoder("utf-8").decode(buffer);

      allRecipes = parseRecipesTurtle(text);
      hashOutput.textContent = `Bestand: ${file.name} (${file.size} bytes) | SHA-256: ${sha256}`;

      searchInput.disabled = false;
      catSelect.disabled = false;
      resetBtn.disabled = false;

      populateCategories(allRecipes);
      renderRecipes();
    });

    searchInput.addEventListener("input", renderRecipes);
    catSelect.addEventListener("change", renderRecipes);

    resetBtn.addEventListener("click", () => {
      searchInput.value = "";
      catSelect.value = "";
      renderRecipes();
      searchInput.focus();
    });

    window.addEventListener("beforeunload", () => {
      stopSpeech();
      clearMediaUrls();
    });
  </script>
</body>
</html>

```

```
Sla dit bestand op als `.acl` in de hoofdmap van je receptenarchief (bijvoorbeeld `/recepten/.acl`) op je Solid Pod. Door `acl:default <./>` gelden de rechten automatisch voor `recepten.ttl`, `recepten-shapes.ttl` én de submap `./media/` met je foto's.

```turtle
@prefix acl:  <http://www.w3.org/ns/auth/acl#> .
@prefix foaf: <http://xmlns.com/foaf/0.1/> .

# 1. Eigenaar: volledige rechten op de map en alle onderliggende bestanden en foto's
<#owner>
    a acl:Authorization ;
    acl:agent <https://jouw-pod.example/profile/card#me> ;
    acl:accessTo <./> ;
    acl:default <./> ;
    acl:mode acl:Read, acl:Write, acl:Control .

# 2. Geselecteerde lezers: alleen-lezen toegang voor specifieke WebID's
<#family-and-friends>
    a acl:Authorization ;
    acl:agent
        <https://lezer1.example/profile/card#me>,
        <https://lezer2.example/profile/card#me> ;
    acl:accessTo <./> ;
    acl:default <./> ;
    acl:mode acl:Read .

# 3. Optioneel: publieke alleen-lezen toegang (standaard uitgeschakeld)
# Verwijder de '#' als je de hele recepten- en mediamap openbaar wilt maken.
# <#public>
#     a acl:Authorization ;
#     acl:agentClass foaf:Agent ;
#     acl:accessTo <./> ;
#     acl:default <./> ;
#     acl:mode acl:Read .

```

**Aanpassen vóór upload:**

* Vervang `[https://jouw-pod.example/profile/card#me](https://jouw-pod.example/profile/card#me)` door je eigen Solid WebID.
* Vervang de voorbeeld-WebID's onder `<#family-and-friends>` door de echte WebID's van de personen met wie je de recepten wilt delen (of verwijder het blok als je de map eerst strikt privé wilt houden).
* Zorg dat de submap `./media/` geen eigen afwijkend `.acl`-bestand bevat; dan erft deze automatisch dezelfde leesrechten over.

* 


```
Hier is het volledige, samengevoegde `recepten-shapes.ttl`-bestand met alle vijf SHACL-shapes (collectie, recept, bereidingsstap, drankadvies en serveertemperatuur).

```turtle
@prefix sh:      <http://www.w3.org/ns/shacl#> .
@prefix schema:  <https://schema.org/> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix rdf:     <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix xsd:     <http://www.w3.org/2001/XMLSchema#> .
@prefix ex:      <https://example.org/shapes/recepten#> .

# ==============================================================================
# 1. Validatie van de hoofdcollectie (Dataset / Collection)
# ==============================================================================

ex:ReceptenCollectieShape a sh:NodeShape ;
    sh:targetClass schema:Dataset ;
    sh:property [
        sh:path dcterms:title ;
        sh:minCount 1 ;
        sh:datatype rdf:langString ;
        sh:message "De receptencollectie moet minimaal één titel met taaltag (bijv. @nl) bevatten."@nl ;
    ] ;
    sh:property [
        sh:path dcterms:created ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:datatype xsd:date ;
        sh:message "dcterms:created is verplicht en moet een geldige xsd:date zijn (YYYY-MM-DD)."@nl ;
    ] ;
    sh:property [
        sh:path schema:numberOfItems ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:datatype xsd:integer ;
        sh:minInclusive 1 ;
        sh:message "schema:numberOfItems is verplicht en moet een positief geheel getal zijn."@nl ;
    ] ;
    sh:property [
        sh:path dcterms:hasPart ;
        sh:minCount 1 ;
        sh:node ex:ReceptShape ;
        sh:message "De collectie moet minimaal één geldig recept via dcterms:hasPart bevatten."@nl ;
    ] .

# ==============================================================================
# 2. Validatie van individuele recepten (schema:Recipe)
# ==============================================================================

ex:ReceptShape a sh:NodeShape ;
    sh:targetClass schema:Recipe ;
    sh:property [
        sh:path dcterms:identifier ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:datatype xsd:string ;
        sh:pattern "^REC-[0-9]{3,}$" ;
        sh:message "dcterms:identifier is verplicht en moet het formaat 'REC-001' volgen."@nl ;
    ] ;
    sh:property [
        sh:path schema:name ;
        sh:minCount 1 ;
        sh:or ( [ sh:datatype rdf:langString ] [ sh:datatype xsd:string ] ) ;
        sh:message "Elk recept moet een naam (schema:name) bevatten."@nl ;
    ] ;
    sh:property [
        sh:path schema:description ;
        sh:minCount 1 ;
        sh:or ( [ sh:datatype rdf:langString ] [ sh:datatype xsd:string ] ) ;
        sh:message "Elk recept moet een korte omschrijving (schema:description) bevatten."@nl ;
    ] ;
    sh:property [
        sh:path schema:recipeCategory ;
        sh:minCount 1 ;
        sh:or ( [ sh:datatype rdf:langString ] [ sh:datatype xsd:string ] ) ;
        sh:message "Elk recept moet een categorie (schema:recipeCategory) bevatten."@nl ;
    ] ;
    sh:property [
        sh:path schema:recipeYield ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:or ( [ sh:datatype rdf:langString ] [ sh:datatype xsd:string ] ) ;
        sh:message "Elk recept moet één opbrengst/portieaanduiding (schema:recipeYield) bevatten."@nl ;
    ] ;
    sh:property [
        sh:path schema:prepTime ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:datatype xsd:duration ;
        sh:pattern "^P(?:[0-9]+D)?(?:T(?:[0-9]+H)?(?:[0-9]+M)?(?:[0-9]+S)?)?$" ;
        sh:message "schema:prepTime is verplicht als geldige ISO-8601 xsd:duration (bijv. PT15M)."@nl ;
    ] ;
    sh:property [
        sh:path schema:cookTime ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:datatype xsd:duration ;
        sh:pattern "^P(?:[0-9]+D)?(?:T(?:[0-9]+H)?(?:[0-9]+M)?(?:[0-9]+S)?)?$" ;
        sh:message "schema:cookTime is verplicht als geldige ISO-8601 xsd:duration (bijv. PT10M)."@nl ;
    ] ;
    sh:property [
        sh:path schema:totalTime ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:datatype xsd:duration ;
        sh:pattern "^P(?:[0-9]+D)?(?:T(?:[0-9]+H)?(?:[0-9]+M)?(?:[0-9]+S)?)?$" ;
        sh:message "schema:totalTime is verplicht als geldige ISO-8601 xsd:duration (bijv. PT25M)."@nl ;
    ] ;
    sh:property [
        sh:path schema:image ;
        sh:maxCount 1 ;
        sh:nodeKind sh:IRI ;
        sh:message "schema:image moet (indien aanwezig) een geldige IRI of relatief pad zijn (bijv. <./media/foto.jpg>)."@nl ;
    ] ;
    sh:property [
        sh:path schema:recipeIngredient ;
        sh:minCount 1 ;
        sh:or ( [ sh:datatype rdf:langString ] [ sh:datatype xsd:string ] ) ;
        sh:message "Elk recept moet minimaal één ingrediënt (schema:recipeIngredient) bevatten."@nl ;
    ] ;
    sh:property [
        sh:path schema:recipeInstructions ;
        sh:minCount 1 ;
        sh:node ex:BereidingsStapShape ;
        sh:message "Elk recept moet minimaal één geldige bereidingsstap (schema:HowToStep) bevatten."@nl ;
    ] ;
    sh:property [
        sh:path schema:isRelatedTo ;
        sh:node ex:DrankAdviesShape ;
        sh:message "Elke koppeling via schema:isRelatedTo op een recept moet verwijzen naar een geldig drankadvies (DrankAdviesShape)."@nl ;
    ] .

# ==============================================================================
# 3. Validatie van genummerde bereidingsstappen (schema:HowToStep)
# ==============================================================================

ex:BereidingsStapShape a sh:NodeShape ;
    sh:targetClass schema:HowToStep ;
    sh:property [
        sh:path schema:position ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:datatype xsd:integer ;
        sh:minInclusive 1 ;
        sh:message "Elke bereidingsstap moet exact één positief stapnummer (schema:position >= 1) hebben."@nl ;
    ] ;
    sh:property [
        sh:path schema:text ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:or ( [ sh:datatype rdf:langString ] [ sh:datatype xsd:string ] ) ;
        sh:minLength 5 ;
        sh:message "Elke bereidingsstap moet een duidelijke instructietekst (schema:text) van minimaal 5 tekens bevatten."@nl ;
    ] .

# ==============================================================================
# 4. Validatie van wijn- en bieradviezen (schema:Product / schema:MenuItem)
# ==============================================================================

ex:DrankAdviesShape a sh:NodeShape ;
    sh:targetClass schema:MenuItem ;
    sh:property [
        sh:path dcterms:identifier ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:datatype xsd:string ;
        sh:pattern "^DRK-[0-9]{3,}$" ;
        sh:message "dcterms:identifier op een drankadvies is verplicht en moet het formaat 'DRK-001' volgen."@nl ;
    ] ;
    sh:property [
        sh:path schema:name ;
        sh:minCount 1 ;
        sh:or ( [ sh:datatype rdf:langString ] [ sh:datatype xsd:string ] ) ;
        sh:message "Elk drankadvies moet een naam (schema:name) bevatten."@nl ;
    ] ;
    sh:property [
        sh:path schema:category ;
        sh:minCount 1 ;
        sh:or ( [ sh:datatype rdf:langString ] [ sh:datatype xsd:string ] ) ;
        sh:message "Elk drankadvies moet een categorie (bijv. Witte wijn of Bier) bevatten."@nl ;
    ] ;
    sh:property [
        sh:path schema:description ;
        sh:minCount 1 ;
        sh:or ( [ sh:datatype rdf:langString ] [ sh:datatype xsd:string ] ) ;
        sh:minLength 10 ;
        sh:message "Elk drankadvies moet een korte smaak- en combinatieomschrijving bevatten."@nl ;
    ] ;
    sh:property [
        sh:path schema:additionalProperty ;
        sh:minCount 1 ;
        sh:node ex:ServeertemperatuurShape ;
        sh:message "Elk drankadvies moet minimaal één geldige eigenschap (zoals Serveertemperatuur) bevatten."@nl ;
    ] ;
    sh:property [
        sh:path schema:isRelatedTo ;
        sh:minCount 1 ;
        sh:class schema:Recipe ;
        sh:message "Elk drankadvies moet via schema:isRelatedTo gekoppeld zijn aan minimaal één geldig schema:Recipe."@nl ;
    ] .

# ==============================================================================
# 5. Validatie van serveertemperatuur (schema:PropertyValue)
# ==============================================================================

ex:ServeertemperatuurShape a sh:NodeShape ;
    sh:targetClass schema:PropertyValue ;
    sh:property [
        sh:path schema:name ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:or ( [ sh:datatype rdf:langString ] [ sh:datatype xsd:string ] ) ;
        sh:message "schema:PropertyValue moet een naam (schema:name) hebben."@nl ;
    ] ;
    sh:property [
        sh:path schema:value ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:or ( [ sh:datatype rdf:langString ] [ sh:datatype xsd:string ] ) ;
        sh:message "schema:PropertyValue moet een waarde (schema:value) hebben."@nl ;
    ] .

```

**Lokaal valideren met SHA-256 audit-log:**

```bash
python3 valideer_bronnen.py --data recepten.ttl --shapes recepten-shapes.ttl --log recepten-audit.jsonl

```
Sla dit script op als `export_recepten_csv.py` in dezelfde map als `recepten.ttl`. Het leest het Turtle-bestand lokaal in met `rdflib` en genereert twee UTF-8 (met BOM) CSV-bestanden: `recepten.csv` en `drankadviezen.csv`.

```python
#!/usr/bin/env python3
"""
Exporteert recepten.ttl (Schema.org + Linked Data drankadviezen) naar twee
schone CSV-bestanden: recepten.csv en drankadviezen.csv.
Zero-cloud: draait volledig lokaal met rdflib.
"""

import argparse
import csv
import sys
from pathlib import Path
from rdflib import Graph, Namespace, RDF

SCHEMA = Namespace("https://schema.org/")
DCTERMS = Namespace("http://purl.org/dc/terms/")


def eerste_waarde(g: Graph, subject, predicate) -> str:
    val = g.value(subject, predicate)
    return str(val).strip() if val is not None else ""


def exporteer_recepten(g: Graph, uitvoer_pad: Path) -> int:
    rijen = []
    for recept in g.subjects(RDF.type, SCHEMA.Recipe):
        rec_id = eerste_waarde(g, recept, DCTERMS.identifier)
        naam = eerste_waarde(g, recept, SCHEMA.name)
        categorie = eerste_waarde(g, recept, SCHEMA.recipeCategory)
        keuken = eerste_waarde(g, recept, SCHEMA.recipeCuisine)
        porties = eerste_waarde(g, recept, SCHEMA.recipeYield)
        voorbereiding = eerste_waarde(g, recept, SCHEMA.prepTime)
        bereiding = eerste_waarde(g, recept, SCHEMA.cookTime)
        totaal = eerste_waarde(g, recept, SCHEMA.totalTime)
        afbeelding = eerste_waarde(g, recept, SCHEMA.image)
        trefwoorden = eerste_waarde(g, recept, SCHEMA.keywords)
        omschrijving = eerste_waarde(g, recept, SCHEMA.description)

        ingredienten = [
            str(o).strip() for o in g.objects(recept, SCHEMA.recipeIngredient)
        ]

        stappen = []
        for stap_node in g.objects(recept, SCHEMA.recipeInstructions):
            pos_str = eerste_waarde(g, stap_node, SCHEMA.position)
            pos = int(pos_str) if pos_str.isdigit() else 999
            tekst = eerste_waarde(g, stap_node, SCHEMA.text)
            stappen.append((pos, tekst))
        stappen.sort(key=lambda x: x[0])
        stappen_tekst = " | ".join(f"{pos}. {txt}" for pos, txt in stappen)

        drank_ids = sorted(
            {
                eerste_waarde(g, drank, DCTERMS.identifier)
                for drank in g.objects(recept, SCHEMA.isRelatedTo)
                if eerste_waarde(g, drank, DCTERMS.identifier)
            }
        )

        rijen.append(
            {
                "id": rec_id,
                "naam": naam,
                "categorie": categorie,
                "keuken": keuken,
                "porties": porties,
                "voorbereidingstijd": voorbereiding,
                "bereidingstijd": bereiding,
                "totale_tijd": totaal,
                "afbeelding": afbeelding,
                "trefwoorden": trefwoorden,
                "omschrijving": omschrijving,
                "ingredienten": " ; ".join(ingredienten),
                "bereidingsstappen": stappen_tekst,
                "gekoppelde_dranken": ", ".join(drank_ids),
            }
        )

    rijen.sort(key=lambda r: r["id"])
    veldnamen = [
        "id",
        "naam",
        "categorie",
        "keuken",
        "porties",
        "voorbereidingstijd",
        "bereidingstijd",
        "totale_tijd",
        "afbeelding",
        "trefwoorden",
        "omschrijving",
        "ingredienten",
        "bereidingsstappen",
        "gekoppelde_dranken",
    ]

    with uitvoer_pad.open("w", encoding="utf-8-sig", newline="") as f:
        writer = csv.DictWriter(f, fieldnames=veldnamen)
        writer.writeheader()
        writer.writerows(rijen)

    return len(rijen)


def exporteer_drankadviezen(g: Graph, uitvoer_pad: Path) -> int:
    rijen = []
    for drank in g.subjects(RDF.type, SCHEMA.MenuItem):
        drk_id = eerste_waarde(g, drank, DCTERMS.identifier)
        naam = eerste_waarde(g, drank, SCHEMA.name)
        categorie = eerste_waarde(g, drank, SCHEMA.category)
        omschrijving = eerste_waarde(g, drank, SCHEMA.description)

        temperatuur = ""
        for prop in g.objects(drank, SCHEMA.additionalProperty):
            if eerste_waarde(g, prop, SCHEMA.name).lower() == "serveertemperatuur":
                temperatuur = eerste_waarde(g, prop, SCHEMA.value)
                break

        recept_ids = sorted(
            {
                eerste_waarde(g, rec, DCTERMS.identifier)
                for rec in g.objects(drank, SCHEMA.isRelatedTo)
                if eerste_waarde(g, rec, DCTERMS.identifier)
            }
        )

        rijen.append(
            {
                "id": drk_id,
                "naam": naam,
                "categorie": categorie,
                "serveertemperatuur": temperatuur,
                "omschrijving": omschrijving,
                "gekoppelde_recepten": ", ".join(recept_ids),
            }
        )

    rijen.sort(key=lambda r: r["id"])
    veldnamen = [
        "id",
        "naam",
        "categorie",
        "serveertemperatuur",
        "omschrijving",
        "gekoppelde_recepten",
    ]

    with uitvoer_pad.open("w", encoding="utf-8-sig", newline="") as f:
        writer = csv.DictWriter(f, fieldnames=veldnamen)
        writer.writeheader()
        writer.writerows(rijen)

    return len(rijen)


def main() -> int:
    parser = argparse.ArgumentParser(
        description="Exporteer recepten.ttl naar recepten.csv en drankadviezen.csv."
    )
    parser.add_argument(
        "--input",
        type=Path,
        default=Path("recepten.ttl"),
        help="Pad naar het Turtle-bestand (standaard: recepten.ttl)",
    )
    parser.add_argument(
        "--out-dir",
        type=Path,
        default=Path("."),
        help="Doelmap voor de CSV-bestanden (standaard: huidige map)",
    )
    args = parser.parse_args()

    if not args.input.is_file():
        print(f"Fout: bestand niet gevonden: {args.input}", file=sys.stderr)
        return 2

    args.out_dir.mkdir(parents=True, exist_ok=True)

    g = Graph()
    g.parse(str(args.input), format="turtle")

    recepten_pad = args.out_dir / "recepten.csv"
    dranken_pad = args.out_dir / "drankadviezen.csv"

    n_rec = exporteer_recepten(g, recepten_pad)
    n_drk = exporteer_drankadviezen(g, dranken_pad)

    print(f"Geëxporteerd: {n_rec} recepten -> {recepten_pad}")
    print(f"Geëxporteerd: {n_drk} drankadviezen -> {dranken_pad}")
    return 0


if __name__ == "__main__":
    sys.exit(main())

```

**Gebruik (Linux / Python):**

```bash
pip install rdflib
python3 export_recepten_csv.py

```

Met een aparte uitvoermap:

```bash
python3 export_recepten_csv.py --input recepten.ttl --out-dir ./exports

```

```markdown
# Persoonlijk Recepten- & Drankarchief (Linked Data / Solid POD)

Zelfstandig, zero-cloud recepten- en media-archief opgebouwd volgens W3C RDF/Turtle- en Schema.org-standaarden. Alle bestanden draaien volledig lokaal (offline) en zijn direct geschikt voor plaatsing en selectief delen via een W3C Solid POD.

## Mappenstructuur

```text
.
├── README.md                # Dit overzicht
├── recepten.ttl             # Recepten (schema:Recipe) en gekoppelde wijn-/bieradviezen
├── recepten-shapes.ttl      # W3C SHACL-shapes voor formele validatie
├── .acl                     # W3C Solid Web Access Control voor map en media
├── media/                   # Lokale receptfoto's (bijv. mosselen.jpg, bolussen.jpg)
├── valideer_bronnen.py      # Lokaal Python-script: SHACL-validatie + SHA-256 audit-log
├── recepten-audit.jsonl     # Automatisch gegenereerd validatie- en hashlogboek
├── export_recepten_csv.py   # Exporteert recepten en drankadviezen naar CSV (rdflib)
└── recepten-viewer.html     # Zero-cloud HTML5-viewer (WCAG 2.2 AAA, foto's, spraak)

```

## Bestanden in het kort

* **`recepten.ttl`**: Gestructureerde Linked Data-verzameling met recepten (`REC-001` e.v.), ISO-8601 bereidingstijden, genummerde stappen (`schema:HowToStep`) en tweerichtingskoppelingen (`schema:isRelatedTo`) met wijn- en bieradviezen (`DRK-001` e.v.).
* **`recepten-shapes.ttl`**: Vijf W3C SHACL-shapes die collectie, recepten, stappen, drankadviezen en serveertemperaturen automatisch valideren.
* **`.acl`**: Toegangsbeheer voor een Solid POD-container (`acl:default <./>`). Geeft de eigenaar volledige rechten en optioneel alleen-lezen toegang aan geselecteerde WebID's voor zowel de `.ttl`-bestanden als de map `media/`.
* **`media/`**: Lokale map voor afbeeldingen waarnaar via `schema:image <./media/...>` wordt verwezen.
* **`recepten-viewer.html`**: Zelfstandige client-side viewer zonder externe dependencies (`0 iframes`, `0 eval()`, `0 innerHTML`, RAM-only). Ondersteunt lokaal inladen van `recepten.ttl` en de map `media/`, filteren op categorie of ingrediënt, SHA-256-verificatie en lokale Web Speech API-spraaksynthese.
* **`export_recepten_csv.py`**: Python-script op basis van `rdflib` dat `recepten.ttl` omzet naar twee UTF-8 CSV-bestanden (`recepten.csv` en `drankadviezen.csv`).

## Lokaal gebruik

### 1. Recepten en foto's bekijken (browser)

1. Open `recepten-viewer.html` direct in een lokale browser.
2. Selecteer eerst `recepten.ttl` en daarna desgewenst de map `media/` om de foto's direct in het geheugen te koppelen.

### 2. SHACL-validatie en SHA-256 audit-log (Linux / Python)

```bash
pip install pyshacl
python3 valideer_bronnen.py --data recepten.ttl --shapes recepten-shapes.ttl --log recepten-audit.jsonl

```

### 3. Exporteren naar CSV (Linux / Python)

```bash
pip install rdflib
python3 export_recepten_csv.py --input recepten.ttl --out-dir ./exports

```

### 4. Plaatsing in een Solid POD

1. Vervang in `.acl` de placeholder `<https://jouw-pod.example/profile/card#me>` door je eigen Solid WebID en pas de WebID's onder `<#family-and-friends>` aan.
2. Upload de mapinhoud inclusief `.acl` en de submap `media/` naar de gewenste container op je Solid POD.

## Gebruiksvoorwaarden

Uitsluitend bestemd voor persoonlijk gebruik. Bedrijven en overheidsinstanties hebben geen toestemming tot gebruik of reproductie van de code en scripts in deze map.

```

<FollowUp label="Zal ik recepten.ttl en alle wijn- en bieradviezen met de schema:isRelatedTo koppelingen samenvoegen tot één compleet bestand?" query="Voeg recepten.ttl en alle wijn- en bieradviezen met de schema:isRelatedTo koppelingen samen tot één compleet recepten.ttl bestand."/>

<ElicitationsGroup message="Laatste bouwstenen voor je receptenarchief:">
  <Elicitation label="Voeg JSON- en CSV-exportknoppen toe aan recepten-viewer.html" query="Voeg aan recepten-viewer.html exportknoppen toe om de gefilterde recepten inclusief gekoppelde drankadviezen direct als JSON of CSV te downloaden."/>
  <Elicitation label="Schrijf een compacte Makefile voor validatie en CSV-export" query="Schrijf een compacte Makefile waarmee ik met één commando zowel de SHACL-validatie als de CSV-export van recepten.ttl lokaal kan uitvoeren."/>
  <Elicitation label="Voeg een leeg recept- en dranksjabloon toe in Turtle" query="Schrijf een kort, herbruikbaar RDF/Turtle-sjabloon voor het snel toevoegen van een nieuw recept en een nieuw wijn- of bieradvies aan recepten.ttl."/>
</ElicitationsGroup>

```

