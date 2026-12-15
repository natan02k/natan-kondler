# Natan Kondler — Portfolio

Single-File-Portfolio für **Natan Kondler** (*B.Sc. Informatik an der THM, Abschlussphase, Schwerpunkt Data Engineering & Business Intelligence*).

Konzipiert nach dem Leitmotiv **„Software als Kunst“**: echtes OLED-Schwarz, Mattgold-Akzente in OKLCH, konzentrische Radien, physische federbasierte Interaktionen und null externe Bilddateien — vollständig umgesetzt in einer einzigen `index.html`.

---

## Inhalt & Struktur

- **Hero (`100dvh`)**: Editoriale Typografie, Verfügbarkeitsstatus, Kernprofil und direkte Handlungsaufrufe.
- **Über mich**: Einordnung der Verbindung aus Data Engineering, 3NF-Datenmodellierung, Geoinformatik und minimalistischer Softwaregestaltung.
- **Praxisphase als Case Study (Regierungspräsidium Gießen)**:
  - Kennzahlen im Tabular-Format (`14` GeoPackages, `3NF`-PostGIS-Schema, `4` ETL-Kernmodule, Fachabteilungs-Workflow).
  - Interaktives Architektur-Diagramm (SVG) vom Quell-GeoPackage über das modulare Python-ETL-Framework (Logging, Metadaten-Tracking, Qualitätssicherung) bis zur zentralen PostGIS-Datenbank, QGIS-Views/Formularen und bereinigtem GeoPackage-Export.
- **Projekte & Minimalist Spaces**:
  - **Minimalist Spaces & Animations-Labor** (mit interaktiver Live-Federphysik-Demo, 3D-Faltanimation für den Buch-Reader sowie Vorschauen für Quran-Reader und Journal).
  - **RL-Breakout** (Python, Reinforcement Learning)
  - **SONA Boutique** (TypeScript, Luxury-2nd-Hand-Shop)
  - **CatchMyCursor** (JavaScript — direkt als interaktive Mini-Arena integriert)
  - **Culinary Archive** (Java)
- **Skills**: Nach Domänen geordnete Kompetenzmatrix ohne willkürliche Prozentbalken (Data Engineering & GIS, BI & Enterprise mit Power BI / SAP S/4HANA & ABAP, Software & Web, Git / CI/CD / Scrum).
- **Studium & Vertiefung**: B.Sc. Informatik (THM, vorauss. März 2027) sowie Vergleichsmatrix der geplanten Bachelorarbeit (*GeoPackage/SQLite vs. 3NF-PostGIS*: Performance, Locking vs. MVCC, Integrität).
- **Kontakt**: Direktlinks zu [LinkedIn](https://www.linkedin.com/in/natan-kondler/) und [GitHub](https://github.com/natan02k) sowie 1-Klick-Funktion zum Kopieren eines Recruiter-Kurzprofils.

---

## Design- & Architekturprinzipien

- **Farbsystem**: OLED-Schwarz (`oklch(0% 0 0)`) und Mattgold (`oklch(75.5% 0.092 80)`) mit Hex-/RGBA-Fallbacks und halbtransparenten Hairline-Rahmen.
- **Geometrie**: Konzentrische Radien (`--r-shell: 28px`, `--r-card: 20px`, `--r-inner: 14px`) und `tabular-nums` für Kennzahlen.
- **Bewegung & Physik**: Gedämpfter harmonischer Oszillator (`Spring2D`) für magnetische Buttons, die interaktive Feder-Demo im Animations-Labor und das CatchMyCursor-Widget; respektiert `prefers-reduced-motion: reduce`.
- **Mobile-First & iPhone-Optimierung**: `100dvh` / `100svh`, `env(safe-area-inset-*)`, Touch-Ziele ≥ 44 px, kein horizontaler Überlauf.
- **Zero External Images**: Sämtliche Grafiken, Icons, Diagramme und der dezente Hintergrund-Mesh bestehen aus CSS, inline SVG und HTML5 Canvas.

---

## Lokale Vorschau & Deployment

Keine Build-Tools oder Abhängigkeiten erforderlich.

```bash
# Direkt lokal starten (z. B. mit Python)
python3 -m http.server 8080
```

Anschließend `http://localhost:8080` im Browser öffnen — oder die `index.html` direkt über **GitHub Pages**, **Cloudflare Pages**, **Netlify** oder **Vercel** veröffentlichen.

---

## Syntax-Prüfung (JavaScript)

Das eingebettete Skript lässt sich direkt mit Node.js prüfen:

```bash
node -e 'const fs=require("fs"); const s=fs.readFileSync("index.html","utf8").match(/<script>([\s\S]*?)<\/script>/)[1]; fs.writeFileSync("/tmp/portfolio_check.js", s);' && node --check /tmp/portfolio_check.js
```
