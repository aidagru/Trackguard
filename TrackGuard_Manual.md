# TrackGuard: Music Publishing Metadata Database, Platform Mapper & Post-Export Validator
**Course Submission Package: User Manual, AI Development Report & Verification Guide**  
**Submission Artifact:** `TrackGuard.html` (Zero-Dependency Single-File Web Application)

---

## Executive Summary & Industry Problem Solved
Mismatched composition and sound recording metadata is the primary driver of unclaimed "black-box" royalties at **The MLC**, **ASCAP**, **BMI**, and **YouTube Content ID**. When songwriters and independent publishers register works across separate spreadsheets—each demanding different column layouts, identifier prefixes, and paired conditional fields—minor formatting discrepancies (such as 9-digit vs. 11-digit IPIs, unhyphenated ISRCs, missing paired AKA title codes, or imbalanced split percentages) cause ingestion rejections or duplicate work conflicts in **Songview** and **The MLC**.

**TrackGuard** solves this problem preventatively through a three-stage database-to-export pipeline:
1. **Tab 01 — Catalog & Entity Database (Hot Pink):** Stores your personal Writer, Original Publisher, and Co-Publisher/Administrator credentials once, manages a multi-work bulk catalog, and enforces 100.00% split totals.
2. **Tab 02 — Multi-Platform Export Mapper (Rose):** Automatically maps canonical catalog records into exact bulk registration CSV templates for **MusicMark / ASCAP & BMI Electronic Batch Registration (EBR)**, **The MLC Bulk Work (V1.1)**, and **YouTube Audio Composition**.
3. **Tab 03 — Post-Export Validator & Registry Auditor (Magenta / Deep Pink):** Audits the actual serialized export rows across all three platforms for common-field parity, template-specific rules, and **Songview / ASCAP / BMI / The MLC** duplicate conflicts—with one-click automated repairs and collaborator outreach drafting.

---

## Part I: Zero-Dependency Installation Instructions (All Devices)

**TrackGuard** is engineered as a self-contained single HTML5/CSS3/JS file (`TrackGuard.html`) with **zero external CDN links, zero third-party script libraries, and zero relative file dependencies**. It works identically online or completely offline across any operating system.

### 1. Windows & macOS Desktop Computers
1. Download or save `TrackGuard.html` to your Desktop, Documents folder, or USB drive.
2. Double-click `TrackGuard.html` (or right-click $\rightarrow$ **Open With** $\rightarrow$ **Google Chrome**, **Apple Safari**, **Microsoft Edge**, or **Mozilla Firefox**).
3. No terminal commands, local web servers, Node.js, or Python packages are required. All profile and catalog entries persist automatically in your browser's `localStorage` and can be backed up anytime via **Export DB JSON**.

### 2. iPhone & iPad (iOS / iPadOS)
1. Save `TrackGuard.html` to your iCloud Drive or **On My iPhone / iPad** inside the built-in Apple **Files** app.
2. Tap `TrackGuard.html` in the **Files** app to launch the full interactive interface in Safari.

### 3. Android & Chromebook
1. Save `TrackGuard.html` to your **Downloads** folder.
2. Open the **Files** app and tap `TrackGuard.html` to open it in Google Chrome.

---

## Part II: Full Operation & Functionality Manual

### Stage 01: Catalog & Entity Database (`Tab 01`)
* **My Entity Profile:** Enter your legal Writer First/Last Name, 9–11 digit Writer IPI/CAE number, PRO Affiliation (choose from all 129 active CISAC societies, plus `GMR` and `NS`), Original Publisher Name & IPI, and optional Co-Publisher/Administrator details (`AM` or `SE`). Set a **Default Territory** from 21 options (`WW` Worldwide by default, plus the US, Canada, UK, Japan, South Korea, and 15 more); the territory flows into your exports (YouTube takes the code, MusicMark EBR takes the territory name). Clicking any input opens an inline format guide with one-click suggestion chips. Click **Apply My Profile to Active Work** to populate your controlled writer/publisher row automatically.
* **Appearance & Help:** The app opens in dark mode (click **Light Mode** in the top bar to switch). The TrackGuard mascot, a USB flash drive in the bottom-right corner, keeps a live summary of your catalog (active work, queued count, split totals, parity score, audit gate). Every action button in this tab carries a tappable **?** that explains what it is best for; the bubbles work on touch screens, where hover tooltips do not appear.
* **Bulk Catalog Works Manager:** Use **+ Add New Work**, **Duplicate Active Work**, or **Load Sample Demo** to manage multiple songs simultaneously. **Load Sample Demo** loads the 3-work example catalog (Charlotte Aitchison, "Midnight Neon Drive"). Check the box next to each work you want included in your bulk registration export. Back up or restore the whole database with **Export DB JSON** / **Import DB JSON**, or move the catalog through a spreadsheet with **Export Catalog CSV** / **Import Catalog CSV** (one row per split, IPIs and durations kept as text so leading zeros survive).
* **Active Work Editor & Split Table:**
  * Enter canonical **Primary Title**, **Submitter Work ID** (alphanumeric, max 14 characters for EBR), **ISWC** (`T-000.000.000-0`), **ISRC** (`CC-XXX-YY-NNNNN`), **Duration** (`HHMMSS`), **Alternate Title** + **AKA Type Code** (`AT`, `FT`, `OT`, `TE`, `ET`), **Recording Artist**, **Label**, **Release Date**, and **UPC**.
  * Add all co-writers and publishers in the **Writers, Original Publishers & Co-Publishers Split Table**. Live totals verify that **Writer Share %**, **Original Pub Ownership %**, and **Collection Share %** each equal **100.00%** (or click **Normalize Shares to 100%**).
  * For **Recording Label**, search YouTube for `[artist name] "provided to YouTube by"`; the auto-generated video description names the label.

### Stage 02: Multi-Platform Export Mapper (`Tab 02`)
Switch to **02 / Multi-Platform Export Mapper** to inspect live previews of your queued works mapped to three official industry schemas:
* **MusicMark / ASCAP & BMI (EBR):** Maps Work, Artist, Writer `1..10`, Original Publisher `1..10`, and `1st AM/Sub Pub 1..10` columns with numeric `0–100` shares (no `%` symbol) and an optional **Full 648-Column Header Compliance** toggle.
* **The MLC Bulk Work (V1.1):** Maps to all 21 official columns (`PRIMARY TITLE *`, `MLC SONG CODE`, `MEMBERS SONG ID`, `ISWC`, `AKA TITLE †`, `AKA TITLE TYPE CODE †`, `WRITER LAST NAME *`, `WRITER FIRST NAME`, `WRITER IPI NUMBER`, `WRITER ROLE CODE *`, `MLC PUBLISHER NUMBER`, `PUBLISHER NAME *`, `PUBLISHER IPI NUMBER *`, `ADMINISTRATOR MLC PUBLISHER NUMBER`, `ADMINISTRATOR NAME †`, `ADMINISTRATOR IPI NUMBER †`, `COLLECTION SHARE *`, `RECORDING TITLE †`, `RECORDING ARTIST NAME †`, `RECORDING ISRC`, `RECORDING LABEL`), placing work-level fields on row 1 and additional co-writers/publishers on continuation rows.
* **YouTube Audio Composition:** Maps to all 26 official YouTube CMS columns with pipe-delimited `writers` and `writers_isni_ipi` prefixed with `IPI::`, `Monetize in all countries` match policy, and Sync/Mechanical/Performance/Lyric ownership shares (territory from your profile, `include` restriction).
* **Cross-Platform Common Field Matrix:** Displays a side-by-side comparison verifying that Title, Submitter ID, ISWC, ISRC, and Writer IPIs match across all three exports.
* **Download Buttons & Help:** Each platform download button carries a tappable **?** explaining what that file is best for (MusicMark EBR for batch-registering with ASCAP, BMI, and SOCAN at once through MusicMark; The MLC for bulk-registering US digital audio mechanicals; YouTube for claiming compositions through Content Manager). **Download All 3 Platform CSVs** grabs all three files at once.

### Stage 03: Post-Export Validator & Registry Auditor (`Tab 03`)
Switch to **03 / Post-Export Validator & Registry Auditor** before downloading CSVs:
1. **Common-Field Parity Checks:** Verifies that Title, ISWC, ISRC, and Writer IPI lists are identical across the serialized EBR, MLC, and YouTube rows.
2. **Platform Schema & Syntax Rules:** Flags EBR Submitter Work IDs exceeding 14 characters, unpadded 9-digit IPIs, unhyphenated ISRCs/ISWCs, split imbalances, and **The MLC V1.1 paired conditional (`†`) violations** (such as providing an `AKA TITLE` without an `AKA TITLE TYPE CODE`, or an `ADMINISTRATOR NAME` without an `ADMINISTRATOR IPI NUMBER`).
3. **Songview / ASCAP / BMI / The MLC Duplicate Scanner:** Cross-checks your works against an embedded registry index to catch existing ISWCs, unlisted co-writers, or split mismatches—and provides clipboard-assisted deep links to **The MLC Public Search**, **ASCAP Repertory**, **SoundExchange ISRC Search**, **ISRC Finder**, and **Spotify**.
4. **One-Click Auto-Fix & Collaborator Outreach:** Click **Auto-Fix All Export Issues** to repair formatting and split math across all selected works, or use the **Collaborator Outreach & Missing Info Drafter** to generate a tailored clearance email or Instagram DM requesting missing IPIs or split confirmations.

---

## Part III: AI Development Report & Problem-Solving Log

| Phase | Development Milestone | Technical Problem Encountered | How We Solved It |
| :--- | :--- | :--- | :--- |
| **1** | **Zero-Dependency Architecture** | External CSS frameworks (Tailwind CDN) and spreadsheet parsers (SheetJS CDN) fail offline, break in strict sandboxed viewers, and violate the assignment's zero-relative-file/cross-device portability rule. | Built the entire UI with native CSS3 custom properties and wrote pure ES6 JavaScript RFC-4180 CSV serializers, `Blob` download triggers, and `localStorage` persistence inside a single `.html` file. |
| **2** | **Multi-Template Schema Alignment** | MusicMark EBR (648 horizontal columns), The MLC V1.1 (21 columns with multi-row continuation blocks), and YouTube CMS (26 columns with pipe-delimited `IPI::` strings) structure multi-writer works differently. | Designed a normalized canonical work-and-split data model in Tab 01 paired with three dedicated serializer engines in Tab 02 that dynamically expand splits into each template's exact column structure. |
| **3** | **Post-Export Parity & Paired-Field Validation** | Real-world rejections occur when paired fields (like MLC `AKA TITLE †` + `AKA TITLE TYPE CODE †` or `ADMINISTRATOR NAME †` + `ADMINISTRATOR IPI †`) are half-filled or when EBR `Submitter Work ID` exceeds 14 characters. | Implemented a post-export validator in Tab 03 that inspects the actual generated export arrays, flags paired-field and length violations, and provides one-click automated repairs. |
| **4** | **Guided Empty-State UX & Visual Hierarchy** | Starting with a blank database can intimidate new users unfamiliar with PRO/MLC formatting codes (`HHMMSS`, `CA`/`C`/`A`, `AT`/`FT`), while dense tables obscure workflow stages. | Added contextual click/focus suggestion popovers with one-click fill chips under every field, color-coded the three pipeline tabs, and retained a **Load Sample Demo** preset for testing. |
| **5** | **December 1 Interface, Data & Help Update** | The original Indigo/Teal/Amber palette, four-PRO dropdown, and WW/US/CA-only territory list did not match the app's publishing scope; title tooltips were invisible on touch devices; and the EBR export silently mapped any unlisted territory to "US". | Dark mode by default with a Light Mode toggle; black-and-pink (#CE2E94) recolor with Flash-era gel styling; embedded fonts (SaH1Outline headers, Dominik body, Link Magic data readouts; SF Digital Readout was the original body font and Technology and Space Future were each tried for body copy Dec 1 before Dominik replaced them the same evening); all 129 active CISAC societies in the PRO dropdowns; 21 territories with a fixed EBR name mapping; tappable "?" help bubbles on all 20 action buttons; CSV import/export alongside JSON; example catalog updated to Charlotte Aitchison / SONY/ATV TUNES LLC. Platform and registry logos (MusicMark, ASCAP, BMI, The MLC, YouTube, SoundExchange) recolored to the site pinks and placed in the export tab buttons, the auditor's live portal buttons, and the playbook comparison table headers, with a spinning CD next to the title. |

---

## Part IV: Final Submission & Screenshot Checklist for Your Professor

To assemble your final submission package before the **December 4** deadline:
1. **Application File:** Include `TrackGuard.html` (and optionally your exported `TrackGuard_Catalog_DB.json` + the 3 generated platform CSV files).
2. **Screenshots to Capture for Your `.pdf` Manual:**
   * **Screenshot 1 (Tab 01 — Empty State with Field Suggestions):** Capture `01 / Catalog & Entity Database` showing *My Entity Profile* and a field focus suggestion popover active.
   * **Screenshot 2 (Tab 01 — Populated Bulk Catalog & 100% Split Table):** Click **Load Sample Demo** and capture the 3-work catalog selector alongside the balanced `100.00%` Writer/Publisher split table. The app opens in dark mode, and the mascot with its live summary bubble appears in the bottom-right corner.
   * **Screenshot 3 (Tab 02 — Multi-Platform Export Mapper):** Capture the live mapped preview tables across **MusicMark EBR**, **The MLC Bulk V1.1**, **YouTube Audio Composition**, and the **Cross-Platform Common Field Matrix**.
   * **Screenshot 4 (Tab 03 — Post-Export Validator Before & After Auto-Fix):** Capture the **Summary Scorecard Bar** and the categorized parity/schema/Songview conflict findings (the sample catalog currently shows `9 Err · 5 Warn`), then a second screenshot after clicking **Auto-Fix All Export Issues** (the sample catalog drops to `4 Err · 1 Warn`; the remaining items are missing IPIs and registry overclaim flags that need manual follow-up through the Collaborator Outreach Drafter, not an auto-fix).
   * **Screenshot 5 (Tab 03 — Collaborator Outreach Drafter):** Capture the generated clearance email / Instagram DM for missing co-writer metadata.
3. **Exporting This Document to `.pdf`:**
   * Open this document or click **Manual & AI Dev Report** $\rightarrow$ **Print / Save Manual as PDF** inside `TrackGuard.html`, select **Save as PDF** as the printer destination, and attach your captured interface screenshots.