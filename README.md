# kget → Excel · by SAANO

<a href="https://fkamanzi.github.io/kget2xlsx/"><img src="demo.svg" alt="kget to Excel walk-through: a kget dump is parsed in the browser into a workbook with one sheet per MO class, a Summary, Parameters and Checks" width="100%"></a>

<p align="center">
  <a href="https://fkamanzi.github.io/kget2xlsx/"><img src="https://img.shields.io/badge/Open%20kget%20%E2%86%92%20Excel-free%2C%20in%20your%20browser-107C41?style=for-the-badge&labelColor=11161C" alt="Open kget to Excel"></a>
  <a href="https://github.com/fkamanzi/SectorMap"><img src="https://img.shields.io/badge/Also%20free-SectorMap-1F7A4D?style=for-the-badge&labelColor=11161C" alt="SectorMap"></a>
  <a href="https://saano-io.pages.dev/"><img src="https://img.shields.io/badge/SAANO-more%20tools-F5A623?style=for-the-badge&labelColor=11161C" alt="SAANO"></a>
</p>

**Ericsson kget dump in, clean Excel workbook out: one sheet per MO class, and nothing dropped silently.** Every line the parser can't place lands on a Checks sheet with its line number. Checked against an independent parser, the Excel file standard and a live-node kget; a 75 MB file with 65,600 MOs ran end to end.

Turn an Ericsson kget dump into an Excel workbook, in your browser.

**Use it here: https://fkamanzi.github.io/kget2xlsx/**

Open the link in Chrome or Edge, drop your kget file, and click **Download Excel**. Nothing to install.

On a phone, open the link in Chrome or Safari. Browsers inside apps such as LinkedIn often can't pick or save files.

If the link doesn't load on your network, download the ZIP from https://github.com/fkamanzi/kget2xlsx/archive/refs/heads/main.zip, unzip it, and open `index.html` in Chrome or Edge. It works the same offline.

## What the workbook holds

| Sheet | Contents |
|---|---|
| Summary | The MO count checked against the file's own `Total: N MOs` line, and a link to every sheet |
| One sheet per MO class | One row per MO and one column per parameter, with the parent MOs as columns, so relation rows show their source cell. Struct members show as `struct.member`; array elements are joined with ` \| ` |
| Parameters | Every value on its own row, with the line it came from in the kget (optional) |
| Checks | Every line the parser could not place, every struct or array whose entry count does not match what it declares, and every change made to fit Excel |

Nothing is dropped silently: if a line cannot be placed, it is listed on the Checks sheet with its line number.

## Input

- kget text output, as saved from `lt all; kget`, in plain text, `.log`, `.txt` or `.gz`.
- UTF-8 or UTF-16 text. A `.zip` must be unzipped first.

## Privacy

The page reads your file in the browser. The kget is never uploaded and the page makes no network requests. To use it fully offline, save the page or download `index.html` and open it from your disk.

## Excel limits

Classes with more than 1,048,576 MOs and the Parameters sheet split across numbered sheets. Columns beyond Excel's 16,384 and text beyond 32,767 characters per cell are cut, and each cut is listed on the Checks sheet.

## Testing

Checked against an independent reference parser, the published Excel file schema (ISO/IEC 29500), a LibreOffice open-and-save round trip, and end-to-end runs in Chromium, including a 75 MB stress-test file (65,600 MOs). Confirmed on a live-node kget.

Node releases and MO models differ. If your file puts a line on the Checks sheet, open an issue with that line, with node names, addresses and anything else sensitive masked.

Independent tool; not affiliated with or endorsed by Ericsson.


## Built by SAANO

kget to Excel is made and maintained by **[SAANO AI Networks](https://saano-io.pages.dev/)** (SAANO AI NETWORKS LTD, Kigali), founded by Frutos Kamanzi after 18+ years in live operator networks. SAANO also runs [36 browser tools](https://saano-io.pages.dev/tools/) for telecom, banking, energy and public services, and delivers written root cause in 3 days at a [fixed price](https://saano-io.pages.dev/#prices).

| Need | Ask SAANO |
|---|---|
| This tool shaped to your own exports or naming | A version built for your data |
| A failure nobody has closed: attach, VoLTE, handover, session | Written root cause with fix, rollback and checks, **3 days** |
| A recurring analysis your team does by hand | A browser tool that keeps the data on your machine |

**Start:** [WhatsApp](https://wa.me/250788312423?text=Muraho%20Frutos.%20I%20use%20kget%20to%20Excel%20and%20would%20like%20to%20talk%20about%20my%20network.) · [Email](mailto:fkamanzi@gmail.com?subject=kget%20to%20Excel) · [LinkedIn](https://www.linkedin.com/company/saano-ai-networks/)

<sub>Version 1.1, 6 Oct 2026 · SAANO AI NETWORKS LTD</sub>
