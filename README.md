# OpenTax 1040 Web GUI

A zero-dependency local web application wrapping the [`opentax`](https://github.com/filedcom/opentax) CLI for the full IRS Form 1040 workflow.

Your tax return data stays completely local on your machine under `.state/returns/`.

## Features

- **Returns Dashboard**: Create, open, and delete 2025/2024 Form 1040 (or Form 4868) returns.
- **Step 1 — Filing & Profile (`general`)**: Filing status (`single`, `mfj`, `mfs`, `hoh`, `qss`), taxpayer & spouse details, mailing address, digital assets & signature PIN, dependents manager, and direct deposit bank details.
- **Step 2 — Income**: Curated IRS-box editors for W-2 (including Box 12 & Box 14), 1099-INT, 1099-DIV, 1099-NEC, 1099-B, 1099-R, 1099-G, 1099-K, 1099-MISC, SSA-1099, W-2G, and Schedule C.
- **Step 3 — Deductions, Credits & All OpenTax Forms**: Curated editors for Schedule A, 1098, 1098-E, Form 8863, 1095-A, Form 2441, Form 8889 (HSA), IRA Deduction, Form 1040-ES, Educator Expenses, Form 5695, and Form 8936 — plus a searchable schema-driven form builder (`Guided Fields`, `All Schema Fields`, `Raw JSON`) generated dynamically from `opentax node inspect` and `opentax node template` for all `start` and keyed input nodes.
- **Step 4 — Live Form 1040 Review**: Persistent summary sidebar and full line-by-line Form 1040 breakdown (`lines`, active `forms`, `warnings`, `carryforwards`).
- **Step 5 — Validate, Attach & Export**: MeF business rule validation (`return validate`), supporting PDF attachment uploads (`return attach`), inline Form 1040 PDF preview & download (draft/final), MeF XML, and MeF submission ZIP exports.

## Prerequisites

1. **Node.js >= 20** (no `npm install` required — uses built-in Node modules only).
2. **OpenTax CLI** installed either:
   - System-wide on `PATH`:
     ```sh
     curl -fsSL https://raw.githubusercontent.com/filedcom/opentax/main/install.sh | sh
     ```
   - Or placed locally at `./bin/opentax` inside this project directory (or pointed to via `OPENTAX_BIN=/path/to/opentax`).

## Quick Start

```sh
git clone https://github.com/onlinegill/opentax-gui.git
cd opentax-gui
npm start
```

Then open **http://127.0.0.1:3456** in your browser.

### Environment Variables

| Variable | Default | Description |
| --- | --- | --- |
| `PORT` | `3456` | HTTP port to listen on |
| `HOST` | `127.0.0.1` | Host interface to bind |
| `OPENTAX_BIN` | Auto-detected | Explicit path to the `opentax` binary (`./bin/opentax` or `opentax` on `PATH`) |
| `OPENTAX_CWD` | Project root | Working directory passed to `opentax` (where `.state/returns/` is stored) |

## Powered By

Built as a standalone local GUI wrapper on top of [`filedcom/opentax`](https://github.com/filedcom/opentax).
