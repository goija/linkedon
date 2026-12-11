<!DOCTYPE html>
<html lang="nl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="Content-Security-Policy" content="default-src 'self'; connect-src https://linkedon-sigma.vercel.app https:; style-src 'unsafe-inline'; script-src 'unsafe-inline';">
  <title>Solid card.md Reader</title>
  <style>
    :root {
      --bg: #FAFAFA;
      --surface: #FFFFFF;
      --ink: #141414;
      --accent: #A31C1C;
      --accent-dark: #7A1212;
      --border: #2B2B2B;
      --focus: #005FCC;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      padding: 1.5rem;
      background: var(--bg);
      color: var(--ink);
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
      font-size: 19px;
      line-height: 1.65;
    }

    main {
      max-width: 52rem;
      margin: 0 auto;
    }

    header {
      border-bottom: 3px solid var(--accent);
      padding-bottom: 1rem;
      margin-bottom: 1.5rem;
    }

    h1, h2, h3 {
      color: var(--accent);
      line-height: 1.3;
      margin-top: 1.5rem;
    }

    h1 { margin-top: 0; font-size: 1.9rem; }

    .controls {
      background: var(--surface);
      border: 2px solid var(--border);
      padding: 1rem;
      margin-bottom: 1.5rem;
      display: grid;
      gap: 0.75rem;
    }

    label {
      font-weight: 700;
      display: block;
    }

    input[type="url"], textarea {
      width: 100%;
      font-size: 19px;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      padding: 0.6rem;
      border: 2px solid var(--border);
      background: var(--surface);
      color: var(--ink);
    }

    .btn-row {
      display: flex;
      flex-wrap: wrap;
      gap: 0.6rem;
    }

    button, .file-label {
      background: var(--accent);
      color: #FFFFFF;
      border: 2px solid var(--accent-dark);
      padding: 0.6rem 1rem;
      font-size: 19px;
      font-weight: 700;
      cursor: pointer;
      display: inline-block;
    }

    button:hover, .file-label:hover {
      background: var(--accent-dark);
    }

    button.secondary {
      background: var(--surface);
      color: var(--ink);
      border: 2px solid var(--border);
    }

    button.secondary:hover {
      background: #ECECEC;
    }

    :focus-visible {
      outline: 4px solid var(--focus);
      outline-offset: 2px;
    }

    .status {
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 0.9rem;
      padding: 0.75rem;
      background: #F2F2F2;
      border-left: 5px solid var(--accent);
      word-break: break-all;
    }

    article {
      background: var(--surface);
      border: 2px solid var(--border);
      padding: 1.5rem;
      margin-bottom: 1.5rem;
    }

    article blockquote {
      border-left: 4px solid var(--accent);
      margin: 1rem 0;
      padding: 0.25rem 1rem;
      background: #F7F7F7;
    }

    article pre {
      background: #1E1E1E;
      color: #FAFAFA;
      padding: 1rem;
      overflow-x: auto;
      font-size: 0.95rem;
    }

    article a {
      color: var(--accent-dark);
      font-weight: 700;
      text-decoration: underline;
    }

    details {
      background: var(--surface);
      border: 2px solid var(--border);
      padding: 1rem;
      margin-bottom: 1rem;
    }

    summary {
      font-weight: 700;
      cursor: pointer;
      color: var(--accent);
    }

    pre.solid-out {
      background: #F4F4F4;
      color: var(--ink);
      border: 1px solid var(--border);
      padding: 1rem;
      overflow-x: auto;
      font-size: 0.9rem;
    }

    .sr-only {
      position: absolute;
      width: 1px;
      height: 1px;
      overflow: hidden;
      clip: rect(0, 0, 0, 0);
    }
  </style>
</head>
<body>
  <main>
    <header>
      <h1>Solid <code>card.md</code> Reader</h1>
      <p>Leest Markdown rechtstreeks vanaf een URL of lokaal bestand en vertaalt de bron naar Solid RDF/Turtle (<code>card.ttl</code>) en Web Access Control (<code>.acl</code>).</p>
    </header>

    <section class="controls" aria-label="Bron laden">
      <label for="sourceUrl">Bron-URL van <code>card.md</code></label>
      <input id="sourceUrl" type="url" value="https://linkedon-sigma.vercel.app/card.md" autocomplete="off">

      <div class="btn-row">
        <button id="btnFetch" type="button">Laad URL</button>
        <label class="file-label" for="fileInput">Open lokaal .md bestand</label>
        <input id="fileInput" class="sr-only" type="file" accept=".md,.txt,.ttl">
        <button id="btnSpeak" type="button" class="secondary">Voorlezen (Spraak)</button>
        <button id="btnStop" type="button" class="secondary">Stop spraak</button>
      </div>

      <div id="statusBox" class="status" role="status" aria-live="polite">
        Klaar om te laden...
      </div>
    </section>

    <article id="readerOutput" aria-label="Inhoud van card.md">
      <p>De inhoud van <code>card.md</code> verschijnt hier.</p>
    </article>

    <details open>
      <summary>Solid <code>card.ttl</code> (RDF/Turtle voor je POD)</summary>
      <div class="btn-row" style="margin-top:0.75rem;">
        <button id="btnDownloadTtl" type="button" class="secondary">Download card.ttl</button>
        <button id="btnDownloadAcl" type="button" class="secondary">Download card.md.acl</button>
      </div>
      <pre id="ttlOutput" class="solid-out"></pre>
    </details>

    <details>
      <summary>Handmatige invoer / CORS-fallback</summary>
      <p>Blokkeert de server CORS? Plak de ruwe inhoud van <code>card.md</code> hieronder en klik op verwerken.</p>
      <label for="manualMd" class="sr-only">Plak Markdown</label>
      <textarea id="manualMd" rows="8" placeholder="# Titel&#10;&#10;Plak hier de inhoud van card.md..."></textarea>
      <div class="btn-row" style="margin-top:0.6rem;">
        <button id="btnParseManual" type="button">Verwerk geplakte tekst</button>
      </div>
    </details>
  </main>

  <script>
    (function () {
      const sourceInput = document.getElementById("sourceUrl");
      const statusBox = document.getElementById("statusBox");
      const readerOutput = document.getElementById("readerOutput");
      const ttlOutput = document.getElementById("ttlOutput");
      const manualMd = document.getElementById("manualMd");

      let currentMarkdown = "";
      let currentTtl = "";
      let currentAcl = "";

      function setStatus(msg) {
        statusBox.textContent = msg;
      }

      async function sha256Hex(text) {
        const data = new TextEncoder().encode(text);
        const hashBuffer = await crypto.subtle.digest("SHA-256", data);
        return Array.from(new Uint8Array(hashBuffer))
          .map(b => b.toString(16).padStart(2, "0"))
          .join("");
      }

      function clearNode(node) {
        while (node.firstChild) {
          node.removeChild(node.firstChild);
        }
      }

      function appendInline(parent, text) {
        const tokenRegex = /(\*\*[^*]+\*\*|`[^`]+`|\[[^\]]+\]\(https?:\/\/[^\s)]+\))/g;
        let lastIndex = 0;
        let match;

        while ((match = tokenRegex.exec(text)) !== null) {
          if (match.index > lastIndex) {
            parent.appendChild(document.createTextNode(text.slice(lastIndex, match.index)));
          }
          const token = match[0];
          if (token.startsWith("**") && token.endsWith("**")) {
            const strong = document.createElement("strong");
            strong.textContent = token.slice(2, -2);
            parent.appendChild(strong);
          } else if (token.startsWith("`") && token.endsWith("`")) {
            const code = document.createElement("code");
            code.textContent = token.slice(1, -1);
            parent.appendChild(code);
          } else if (token.startsWith("[")) {
            const m = /^\[([^\]]+)\]\((https?:\/\/[^\s)]+)\)$/.exec(token);
            if (m) {
              const a = document.createElement("a");
              a.textContent = m[1];
              a.href = m[2];
              a.rel = "noopener noreferrer";
              a.target = "_blank";
              parent.appendChild(a);
            }
          }
          lastIndex = tokenRegex.lastIndex;
        }

        if (lastIndex < text.length) {
          parent.appendChild(document.createTextNode(text.slice(lastIndex)));
        }
      }

      function renderMarkdownSafe(md) {
        clearNode(readerOutput);
        const lines = md.replace(/\r\n/g, "\n").split("\n");
        let inCode = false;
        let codeBuffer = [];
        let listEl = null;

        function closeList() {
          if (listEl) {
            readerOutput.appendChild(listEl);
            listEl = null;
          }
        }

        for (const line of lines) {
          if (line.trim().startsWith("```")) {
            closeList();
            if (!inCode) {
              inCode = true;
              codeBuffer = [];
            } else {
              const pre = document.createElement("pre");
              const code = document.createElement("code");
              code.textContent = codeBuffer.join("\n");
              pre.appendChild(code);
              readerOutput.appendChild(pre);
              inCode = false;
            }
            continue;
          }

          if (inCode) {
            codeBuffer.push(line);
            continue;
          }

          if (/^\s*[-*]\s+/.test(line)) {
            if (!listEl) listEl = document.createElement("ul");
            const li = document.createElement("li");
            appendInline(li, line.replace(/^\s*[-*]\s+/, ""));
            listEl.appendChild(li);
            continue;
          } else {
            closeList();
          }

          const hMatch = /^(#{1,3})\s+(.*)$/.exec(line);
          if (hMatch) {
            const level = hMatch[1].length;
            const h = document.createElement("h" + Math.min(level + 1, 4));
            appendInline(h, hMatch[2]);
            readerOutput.appendChild(h);
          } else if (line.trim().startsWith(">")) {
            const bq = document.createElement("blockquote");
            appendInline(bq, line.replace(/^\s*>\s?/, ""));
            readerOutput.appendChild(bq);
          } else if (line.trim() === "---") {
            readerOutput.appendChild(document.createElement("hr"));
          } else if (line.trim().length > 0) {
            const p = document.createElement("p");
            appendInline(p, line);
            readerOutput.appendChild(p);
          }
        }
        closeList();
      }

      function buildSolidFiles(url, md, hash) {
        const firstHeading = (md.match(/^#\s+(.+)$/m) || [])[1] || "Solid Card";
        const safeTitle = firstHeading.replace(/"/g, '\\"');
        const isoDate = new Date().toISOString();

        currentTtl = [
          "@prefix solid: [http://www.w3.org/ns/solid/terms#](http://www.w3.org/ns/solid/terms#).",
          "@prefix foaf: [http://xmlns.com/foaf/0.1/](http://xmlns.com/foaf/0.1/).",
          "@prefix dct: [http://purl.org/dc/terms/](http://purl.org/dc/terms/).",
          "@prefix schema: [https://schema.org/](https://schema.org/).",
          "",
          "<>",
          "    a foaf:PersonalProfileDocument ;",
          `    dct:title "${safeTitle}"@nl ;`,
          `    dct:modified "${isoDate}"^^[http://www.w3.org/2001/XMLSchema#dateTime](http://www.w3.org/2001/XMLSchema#dateTime) ;`,
          "    foaf:maker <#me> ;",
          "    foaf:primaryTopic <#me> .",
          "",
          "<#me>",
          "    a schema:Person, foaf:Person ;",
          `    schema:mainEntityOfPage <${url}> ;`,
          "    schema:encodingFormat \"text/markdown\" ;",
          `    dct:identifier "sha256:${hash}" .`
        ].join("\n");

        currentAcl = [
          "@prefix acl: [http://www.w3.org/ns/auth/acl#](http://www.w3.org/ns/auth/acl#).",
          "@prefix foaf: [http://xmlns.com/foaf/0.1/](http://xmlns.com/foaf/0.1/).",
          "",
          "<#public>",
          "    a acl:Authorization ;",
          "    acl:agentClass foaf:Agent ;",
          "    acl:accessTo <./card.md>, <./card.ttl> ;",
          "    acl:mode acl:Read .",
          "",
          "<#owner>",
          "    a acl:Authorization ;",
          "    acl:agent <./card.ttl#me> ;",
          "    acl:accessTo <./card.md>, <./card.ttl> ;",
          "    acl:mode acl:Read, acl:Write, acl:Control ."
        ].join("\n");

        ttlOutput.textContent = currentTtl;
      }

      async function processMarkdown(md, sourceLabel) {
        currentMarkdown = md;
        renderMarkdownSafe(md);
        const hash = await sha256Hex(md);
        buildSolidFiles(sourceLabel, md, hash);
        setStatus(`Geladen: ${sourceLabel} | SHA-256: ${hash}`);
      }

      async function loadFromUrl() {
        const url = sourceInput.value.trim();
        if (!url) return;
        setStatus(`Ophalen van ${url}...`);
        try {
          const res = await fetch(url, { mode: "cors", cache: "no-store" });
          if (!res.ok) throw new Error(`HTTP ${res.status}`);
          const text = await res.text();
          await processMarkdown(text, url);
        } catch (err) {
          setStatus(`Kon URL niet direct laden (${err.message}). Gebruik lokaal bestand of plak de tekst bij 'Handmatige invoer'.`);
        }
      }

      function downloadText(filename, content, mime) {
        const blob = new Blob([content], { type: mime });
        const a = document.createElement("a");
        a.href = URL.createObjectURL(blob);
        a.download = filename;
        a.click();
        URL.revokeObjectURL(a.href);
      }

      document.getElementById("btnFetch").addEventListener("click", loadFromUrl);

      document.getElementById("fileInput").addEventListener("change", async (e) => {
        const file = e.target.files[0];
        if (!file) return;
        const text = await file.text();
        await processMarkdown(text, file.name);
      });

      document.getElementById("btnParseManual").addEventListener("click", () => {
        if (manualMd.value.trim()) {
          processMarkdown(manualMd.value, sourceInput.value.trim() || "lokaal");
        }
      });

      document.getElementById("btnDownloadTtl").addEventListener("click", () => {
        if (currentTtl) downloadText("card.ttl", currentTtl, "text/turtle");
      });

      document.getElementById("btnDownloadAcl").addEventListener("click", () => {
        if (currentAcl) downloadText("card.md.acl", currentAcl, "text/turtle");
      });

      document.getElementById("btnSpeak").addEventListener("click", () => {
        if (!("speechSynthesis" in window)) return;
        window.speechSynthesis.cancel();
        const utter = new SpeechSynthesisUtterance(readerOutput.textContent);
        utter.lang = "nl-NL";
        window.speechSynthesis.speak(utter);
      });

      document.getElementById("btnStop").addEventListener("click", () => {
        if ("speechSynthesis" in window) window.speechSynthesis.cancel();
      });

      loadFromUrl();
    })();
  </script>
</body>
</html>
