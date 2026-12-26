<p align="center">
  <a href="https://rich-netlist.github.io/rnl/en/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://rich-netlist.github.io/rnl/en/assets/brand/rnl-wordmark-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://rich-netlist.github.io/rnl/en/assets/brand/rnl-wordmark.svg">
      <img alt="Rich Netlist (RNL)" src="https://rich-netlist.github.io/rnl/en/assets/brand/rnl-wordmark.svg" width="360">
    </picture>
  </a>
</p>

<p align="center">
  <strong>The circuit source file for the AI era.</strong><br>
  Circuit structures, design intent, and schematic drawing written inside SPICE and Spectre netlist comments.
</p>

<p align="center">
  <a href="https://rich-netlist.github.io/rnl/en/">Website</a> ·
  <a href="https://rich-netlist.github.io/rnl/en/language.html">Language Tour</a> ·
  <a href="https://rich-netlist.github.io/rnl/en/spec/0.4/">Standard 0.4</a> ·
  <a href="https://rich-netlist.github.io/rnl/en/spec/0.4/guide/">Short Guide</a> ·
  <a href="https://rich-netlist.github.io/rnl/en/packages.html">Standard Packages</a> ·
  <a href="https://rich-netlist.github.io/rnl/en/gallery.html">Gallery</a> ·
  <a href="https://rich-netlist.github.io/rnl/viewer/">Web Viewer</a> ·
  <a href="https://rich-netlist.github.io/rnl/en/tools.html">Tools &amp; Releases</a> ·
  <a href="https://rich-netlist.github.io/rnl/en/agents.html">For AI Agents</a>
</p>

---

**Rich Netlist (RNL)** writes how a circuit is structured and drawn directly into `@RNL` comment records of a standard SPICE or Spectre netlist. The netlist alone defines the circuit and simulates unchanged, while the same plain-text file carries the semantics and schematic drawing that engineers, version control, tools, and AI agents can read, check, solve, and render.

The [project website](https://rich-netlist.github.io/rnl/en/) is published in English and translated into several languages, with the normative [language standard 0.4](https://rich-netlist.github.io/rnl/en/spec/0.4/), its [short guide](https://rich-netlist.github.io/rnl/en/spec/0.4/guide/), the [standard packages](https://rich-netlist.github.io/rnl/en/packages.html), curated [gallery examples](https://rich-netlist.github.io/rnl/en/gallery.html), [downloadable viewers and CLI](https://rich-netlist.github.io/rnl/en/tools.html), and [documentation for AI agents](https://rich-netlist.github.io/rnl/en/agents.html).

## At a glance

```spice
* Five-transistor OTA, input stage
* @RNL(type="header") { @VERSION("0.4"); @USE-PACKAGE(name="rnl-std-all", version="0.4")}
.model nch nmos level=1
.subckt ota5t inp inn out vdd vss vbias
M1 x    inp   tail vss nch W=2u L=0.5u
M2 out  inn   tail vss nch W=2u L=0.5u
M5 tail vbias vss  vss nch W=4u L=1u
* @RNL {
*   %dp1 = #M1(left), #M2(right) and #M5(tail) treated @AS $DIFFERENTIAL_PAIR_N;
*   {#M1 #M2} @ALIGN("y"), i.e., same y;
*   #M5 is at @PLACE(20, 6) => it @ORIENT("R0");
*   %g0 = $GROUND is @ATTACH to &vss;
*   net &vss, through {#M5:3 %g0::pin}, has a @WIRE
* }
.ends ota5t
.end
```

The netlist simulates unchanged. The header record declares version `0.4` and imports the standard package; the subcircuit record identifies `M1`, `M2`, and `M5` as an N-type differential pair, aligns `M1` and `M2`, places `M5`, attaches a ground symbol to `vss`, and routes the wire. Words between tokens (such as `and`, `treated`, `is at`) are free text that make statements read like sentences without changing meaning (see [Section 1.3 of the standard](https://rich-netlist.github.io/rnl/en/spec/0.4/#1.3)).

[Open the five-transistor OTA in the Web Viewer →](https://rich-netlist.github.io/rnl/viewer/?url=samples/cases/03-five-transistor-ota.sp)

## Current Releases & Toolkit

| Line | Current Release | Highlights |
| --- | --- | --- |
| **Language Standard** | [`spec-0.4-r4`](https://github.com/rich-netlist/rnl/releases/tag/spec-0.4-r4) (`0.4`, rev. 4) | Normative [web specification](https://rich-netlist.github.io/rnl/en/spec/0.4/) and [short guide](https://rich-netlist.github.io/rnl/en/spec/0.4/guide/), with PDF, single-file HTML, Markdown, and chapter archives. |
| **Core CLI & Runtime** | [`core-v0.7.0`](https://github.com/rich-netlist/rnl/releases/tag/core-v0.7.0) · [`@rich-netlist/runtime@0.7.0`](https://www.npmjs.com/package/@rich-netlist/runtime/v/0.7.0) | `rnl` CLI archives (Windows x64, Linux x86_64, macOS Apple Silicon/Intel) and the portable WebAssembly runtime & solver (`npm i @rich-netlist/runtime`, npm `latest`). |
| **RNL Viewer** | [`viewer-v0.7.1`](https://github.com/rich-netlist/rnl/releases/tag/viewer-v0.7.1) · [Universal VSIX](https://github.com/rich-netlist/rnl/releases/download/viewer-v0.7.1/RNL-Viewer-0.7.1-vscode.vsix) | Desktop viewer installers (Windows, Linux, macOS), static local server for older enterprise Linux, and the VS Code extension. |

See [Tools & Releases](https://rich-netlist.github.io/rnl/en/tools.html) and [GitHub Releases](https://github.com/rich-netlist/rnl/releases) for downloads and checksums (`SHA256SUMS.txt`). The [Web Viewer](https://rich-netlist.github.io/rnl/viewer/) runs directly in the browser; an interactive drag-and-drop schematic editor is not built yet.

## Public Repositories

| Repository | Description |
| --- | --- |
| [`rnl`](https://github.com/rich-netlist/rnl) | RNL 0.4 language standard, portable Rust/WASM runtime and solver, `rnl` CLI, Desktop/Web/Local/VS Code viewers, standard symbol packages, project website, and AI agent skill package. |
| [`rnl-packages`](https://github.com/rich-netlist/rnl-packages) | Optional public extension and PDK packages (`analog-canvas-extensions`, `eda-symbol`, `eda-style`, `pdk-sky130`), served through a SHA-256-verified catalog. |
| [`rnl-gallery`](https://github.com/rich-netlist/rnl-gallery) | Curated index of public RNL circuit examples displayed on the project gallery page, alongside repository-hosted examples. |
| [`rnl-virtuoso`](https://github.com/rich-netlist/rnl-virtuoso) | Cadence Virtuoso schematic exporter (`SKILL` front end + Go back end) writing RNL 0.4 netlists with hierarchy, custom symbols, wires, buses, and whole-library export. |
| [`rnl-benchmark`](https://github.com/rich-netlist/rnl-benchmark) | Frozen round-trip benchmark suites (SPICE+RNL and Spectre+RNL) and the tool-neutral conformance suite. |
| [`rnl-promo-public`](https://github.com/rich-netlist/rnl-promo-public) | Public web copies and offline packages of talks about Rich Netlist. |

## Open Licenses

- **Code, configuration, and top-level files:** [MIT](https://github.com/rich-netlist/rnl/blob/main/LICENSE)
- **Specification text and project documentation:** [CC-BY-4.0](https://github.com/rich-netlist/rnl/blob/main/LICENSES/CC-BY-4.0.txt)
- **Standard libraries and test corpora:** [CC0-1.0](https://github.com/rich-netlist/rnl/blob/main/LICENSES/CC0-1.0.txt)
- **Shipped font metrics and subsets (Noto Sans SC):** [OFL-1.1](https://github.com/rich-netlist/rnl/blob/main/LICENSES/OFL-1.1.txt)
