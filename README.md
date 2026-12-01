# Hansen Façade Passport – demonstrator
Digital Façade Management & Golden Thread of Information
Digbeth – Building A, Birmingham · Contract DC0273 · Contractor Winvic · Architect Assael

> Every façade unit. Every fire safety element. Every piece of evidence. Connected.

This is a concept demonstrator for **one element** of a Golden Thread process. It is not a complete system for BSR compliance, and it does not show a Gateway 3 approval status.

---


## 0. What is new in v4
- **Sign-in with two views (demo, front-end only):**
  - **Hansen internal view** – all six display modes, editing of demo statuses and dates, schedule, logistics, production documentation links and settings.
  - **Client view** – *QA Evidence* and *Fire Strategy* modes only. Records are read-only: no lifecycle editing, no logistics, no internal eDoc links, and attachments cannot be added or removed.
- **Demo accounts** (also listed on the sign-in screen):

| User | Password | View |
|---|---|---|
| hansen.admin | Hansen2026 | Hansen – internal |
| hansen.qa | Hansen2026 | Hansen – internal |
| winvic.pm | Digbeth2026 | Client |
| client.demo | Digbeth2026 | Client |

  This is a demonstration only and gives no real protection. The accounts are defined in the page code, the session lives in the browser, and anyone who has the files can see all the data. A real deployment needs server-side authentication and data access control.
- **Multi-selection:** Ctrl + click (Cmd + click on Mac) in the model, the schedule or the fire-safety register adds or removes units and fire elements. The multi-selection card offers *Zoom to selection*, *Isolate selection* and *Clear*.
- **Evidence export (ZIP):** the *Export checklists & photos* button in the multi-selection card, or *Evidence ZIP* in a single unit or element card. Each unit gets its own folder containing:
  - an HTML evidence record: identification, QA status, NCRs, and the checklists of all its fire-safety elements;
  - the manufacturing and installation QA reports (PDF) and photographs;
  - the fire-element checklists and photographs.

  The archive also contains `00_INDEX.html` and `export_manifest.csv`. Evidence files are read from `blobs/`, so the export works offline from `file://`. Units in Design have no evidence.
- **Production documentation (eDoc):** one link per production stage. It appears in the unit card only in the Hansen view, and only for units that are not in Design. Stage 1 uses the supplied link (`http://10.111.40.189:8083/edoc/load_documentation_file/210531`); the other stages have example IDs (2105xx) that can be changed in ⋯ → *Production documentation links* and are saved in the browser. The link works only inside the Hansen network.
- **Branding:**
  - Hansen Group mark taken from the title block of the Hansen drawings.
  - Digbeth images from *Digbeth Scope Images* on the sign-in screen, in the header and in the help gallery.
  - Material colours from the Digbeth material palette: red/orange brick and olive PPC profiled aluminium panels.

## 1. How to run it (PL / EN)

**PL:** Rozpakuj ZIP do dowolnego folderu i otwórz dwuklikiem plik `index.html` w Google Chrome lub Microsoft Edge (aktualna wersja). Nie trzeba instalować ani uruchamiać serwera. Aplikacja działa offline. Model (dwa pliki IFC, 975 unitów) ładuje się w około 5–15 sekund.

**EN:** Unzip the package and double-click `index.html` in a current version of Chrome or Edge. You don't need a server or an installation, and it works offline. The model loads in about 5–15 s (two IFC models, 975 units).

- Navigation: left mouse orbits, right mouse pans, the wheel zooms, and a double-click zooms to the selection. Keys 1–6 switch the display modes. F fits the view, I isolates, H hides and Esc deselects.
- The **?** button in the top bar holds a step-by-step presentation script with direct links (corner panel, RH/RV/Magnelis records and so on).
- Demo edits (statuses, dates, deleted or added attachments, rules) are stored **only in this browser** (localStorage + IndexedDB). Use ⋯ → *Export demo changes* / *Import* to move them, and ⋯ → *Reset demo data* to go back to the delivered state.
- If you prefer a local server: `python -m http.server 8000` in this folder, then open http://localhost:8000.

## 2. Package contents
| Folder | Content |
|---|---|
| `index.html`, `lib/` | Application (Three.js r170 bundled; no external services) |
| `data/model.js` | Geometry from both IFC models (00001 = Level 01 A, 00002 = Levels 02–08 A): quantised, gzip-compressed, instanced per IFC representation map, with a light proxy level of detail |
| `data/data.js` | Operational data: panel register, fire-safety register, schedule, QA states and attachments, kept as separate structures |
| `docs/fire/` | 17 Fire Strategy sheets (one PDF per sheet, P01) |
| `docs/bay/` | Bay Study 05 drawings (C01) |
| `docs/qa/` | Ajour QA report split into 9 PDFs, one per QA note (Lancaster 1767). Content is unchanged; only image compression was applied |
| `docs/templates/` | EXAMPLE checklist templates (RH, RV, Magnelis, site). They contain no results or signatures |
| `img/` | Photographs extracted from the Ajour report (full size + thumbnails) |
| `blobs/` | The same evidence files (Ajour PDFs, photos, templates) as script files, so the ZIP export works offline from `file://` |
| `brand/` | Hansen mark and Digbeth project images |

## 3. Implemented functionality
- **3D model from the real IFC files** DC0273-HGL-AA-ZZ-M3-OD-00001.ifc (Level 01 A) and -00002.ifc (Levels 02–08 A). They share the same Revit project, the same shared coordinates and no duplicated GUIDs. Together: 975 unitised panels (126 per level on L01–L07, 93 on L08), 3,539 brackets, 1,605 cast-in channels, copings, start profiles and cills; 5.4 M unique / 43.7 M instanced triangles.
- **Automatic level of detail:** units and brackets near the camera, plus the selected, isolated or exploded unit, use the full IFC geometry. Everything further away uses light proxy boxes built from the IFC items (about 0.7 M triangles for the whole building). The *Display → Geometry detail* setting switches between Auto, Full (heavy) and Light. Each unit is one selectable object made of its IFC components. These components are split into layers: brick-slip, sawtooth cladding, mullions, transoms, other frame members, opening windows, glazing, back pans, vent plenum and pressings.
- **6 display modes:** Material, Lifecycle Status, Fire Strategy, QA Evidence (units or fire elements), Shipment Forecast and Installation Forecast. There is also an optional *Fire layer overlay* for the other modes.
- **Fire Strategy layer** for Levels 01–08, generated from the PDF elevations in the legend colours read from the PDF. Elements are assigned to units by their **brick-slip substructure**, which is hung down below the main frame (for example the L01 substructure is ≈118.60–121.95 m and the L02 substructure starts at ≈122.03 m):
  - 964 RH50-30/30 horizontal barriers – **exactly one per unit**, at the base of its substructure. Corner panels carry both arms in one record.
  - 133 RV 90/30 vertical barriers, placed only where they are drawn and cut per unit at the top of its substructure.
  - 5,352 Magnelis ZM430 closure sheets (vertical side closures and top closures). Each segment of the blue inverted-U outlines on the PDF is its own selectable record. They are grouped into substructure blocks of the parent unit. There is no rear sheet and no bottom sheet; the base is closed by the RH barrier.
  - Each element shows which unit it belongs to: a label in the model, the parent unit outlined with a dashed blue line, a “By parent unit” colouring in the legend, and a generated assignment diagram in the unit card.
  - The RH50 intumescent strips are part of the RH record and are not modelled as separate objects.
- **Unit passport:** identification (Panel ID, IFC GUID, Revit ID, type, elevation, level, stage, revision), design, manufacturing, fire safety (clickable list of linked barriers), logistics and installation.
- **Fire element passport:** ID, category, product, orientation, parent panel (two-way navigation), location, nominal dimensions, drawing and revision, responsibility, inspection status and date, checklist, evidence, NCRs and attachments.
- **Attachments per object:** thumbnails, lightbox with a filmstrip, PDF preview (built-in browser viewer), open full size, download, add your own photo, PDF or URL, and remove attachments.
- **Viewer tools:** orbit and pan, fit, isometric / top / N-E-S-W elevation views, search (Panel ID / element ID / GUID), filters (level, elevation, status, panel type), isolate unit or fire element, hide, show all, reset, layer toggles, cladding transparency, horizontal section, exploded view of a unit, and screenshot.
- **Dashboard:** status counts, manufacturing / fire / installation evidence completeness (counting only where evidence is already required), open NCRs, and shipments in the next 7 / 14 / 30 days. Clicking a KPI highlights the matching objects in the model.
- **Schedule:** sortable and editable statuses and dates. A row click selects the panel, and the panel card's *Schedule* button scrolls to its row. Colours and KPIs update immediately.
- **Lifecycle logic:** Design panels have no production evidence. Forecasts appear only where they match the current stage; the rules can be edited (⋯ → *Forecast & evidence rules*). The status of a panel does not imply that its barriers have been inspected.
- **Gateway 3 evidence overview:** completeness per elevation and category, plus a clickable gap list. It is explicitly labelled as evidence preparation, not approval.

## 4. Real data vs demonstration data
| Real (from inputs) | Generated / demonstration |
|---|---|
| IFC geometry, GUIDs, Revit element IDs, type names (UA51…CA28), storeys, materials/styles | Panel IDs `A-L01-<Elev><nn>` (the IFC holds no production mark) |
| Fire Strategy positions of RH/RV/Magnelis, legend colours, drawing numbers and revisions (P01) | 3D depth of the barriers in the cavity (from Bay Study notes and IFC layer positions: brick back ≈ −0.458 m, back pan ≈ −0.213 m local) |
| Bay Study 05 drawings, titles and revisions (C01), system description | Statuses, dates, stages, pallets/trucks, QA states and NCRs (sequence North → East → South → West) |
| Ajour QA checklists & photos (Lancaster 1767, labelled ILLUSTRATIVE) | Barrier / enclosure / site checklists (EXAMPLE templates), "OK (demo)" checklist states |

## 5. Discrepancies, simplifications and limitations
- **Extent:** IFC -00001 contains Level 01 A and IFC -00002 contains Levels 02–08 A. Level 08 has 93 units (partial floor / setbacks). The Fire Strategy also shows Levels 09–10, but the supplied IFC models contain no units there.
- **Sheets per level:** Levels 01–06 use the lower sheets. Level 07 uses the lower sheets for the base line plus the upper sheets. Level 08 uses the upper sheets and the West Terrace sheet. Each sheet and level is aligned automatically to the IFC unit joints of that level. 11 Level 08 units are not covered by a drawn RH line and have no RH record.
- **Revisions differ:** Fire Strategy P01 *For Approval* (13.07.26), Bay Study C01 *For Construction* (28.07.26), and the IFC is S1 *Suitable for Coordination* (exported 29.09.26).
- **Sheet → façade mapping** was inferred from window counts, unit rhythm, lengths and gridlines, then aligned automatically by matching the blue outline edges to IFC unit joints. The *Data sources & assumptions* tab lists the match quality. North Sheets 1 and 3 overlap by about 7.8 m, and the RV line found on both was used as a cross-check (see `screenshots/19_…`).
- Elevation names follow the drawing titles. The building is rotated about 37–53° from grid north.
- **South Sheet 2:** the RH line at 118.66 m runs below units UA71/UA72, whose substructure starts at about 120.04 m. Seven RH records are flagged "no IFC host – coordinate".
- **RV responsibility:** Bay Study 05 notes "vertical cavity barrier by others", so it is recorded as *by others* (to be confirmed for spandrel segments). RV segments and Magnelis blocks of the Level 02 substructure (from ≈122.03 m) are not generated.
- **Component split:** the IFC has only the styles Brick / Aluminium / Glass / Default / Steel, so the sub-layers are classified by geometry heuristics. The IFC contains no insulation, GRC or fire elements.
- **Magnelis sheets:** in 3D each sheet spans the full cavity depth of the substructure (≈220 mm). They are drawn 25 mm thick so they can be seen and selected. The real sheet is 0.8 mm.
- **Assignment rule:** elements are assigned to units by substructure (see above). The rule should be confirmed and stated on the Hansen design drawings; the unit card's assignment diagram is a proposal.
- Brackets and channels are real IFC objects but are not linked to individual panels.
- **No live integrations:** Revit, Logikal, CAMP, Ajour, Packing Matrix and Site QA are not connected. The data is organised around a stable Panel ID / IFC GUID so it can be integrated later.
- **Testing:** done in Chromium (headless and headed, SwiftShader software rendering). Model loading, picking, all modes, the cards, PDF preview, photo lightbox, editing, attachments, persistence after reload, filters, isolate/hide, section and exploded view were exercised. It has not been tested on the target office PCs or in Edge specifically, and real GPU performance was not measured (picking took about 2 s with software rendering; it is expected to be much faster on a GPU).
