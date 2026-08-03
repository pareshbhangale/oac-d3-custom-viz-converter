# OAC D3 Custom Viz Converter

A reusable Codex skill and sample framework for converting D3.js visuals into Oracle Analytics Cloud / Oracle DV custom visualization extensions.

This repository contains platform-specific skill packages, a reusable prompt, a setup blog post, an Oracle Circle Pack compatibility sample, and a working Arc Tween custom visualization ZIP.

## Repository Contents

- `oac-d3-custom-viz-converter-mac skill.zip` - macOS-focused Codex skill package.
- `oac-d3-custom-viz-converter-windows skill.zip` - Windows-focused Codex skill package.
- `custom extension prompt.txt` - reusable master prompt for creating Oracle DV custom visualizations.
- `OAC_D3_Custom_Viz_Converter_how_to.md` - setup and usage walkthrough.
- `sample circlepack/` - Oracle DV Circle Pack sample used as the compatibility baseline.
- `com-company-arctweenviz.zip` - uploadable sample Oracle DV custom visualization extension.

Local working files and drafts are preserved under `archive-unused-local-files/` and ignored by Git.

## Install the macOS Skill

Install as a project skill:

```bash
mkdir -p .agents/skills
unzip -o "oac-d3-custom-viz-converter-mac skill.zip" -d .agents/skills
```

Install as a user skill:

```bash
mkdir -p "$HOME/.codex/skills"
unzip -o "oac-d3-custom-viz-converter-mac skill.zip" -d "$HOME/.codex/skills"
```

Restart Codex after installing a skill.

## Install the Windows Skill

Install as a project skill from PowerShell:

```powershell
New-Item -ItemType Directory -Force -Path ".\.agents\skills"
Expand-Archive -LiteralPath ".\oac-d3-custom-viz-converter-windows skill.zip" -DestinationPath ".\.agents\skills" -Force
```

Install as a user skill from PowerShell:

```powershell
$skillRoot = "$env:USERPROFILE\.codex\skills"
New-Item -ItemType Directory -Force -Path $skillRoot
Expand-Archive -LiteralPath ".\oac-d3-custom-viz-converter-windows skill.zip" -DestinationPath $skillRoot -Force
```

Restart Codex after installing a skill.

## Usage

Ask Codex to use the installed skill:

```text
Use the oac-d3-custom-viz-converter-mac skill.

Convert this D3 visual into an Oracle Analytics custom visualization extension.
Source: [paste code, provide a file, or link to source]
Target plugin id: com-company-myvisual
Display name: My Visual
Create the extension folder, validate it, package the ZIP, and tell me the bucket assignment.
```

For Windows, use `oac-d3-custom-viz-converter-windows`.

## Validation and Packaging

The bundled scripts validate Oracle DV extension structure, parse embedded `plugin.xml` JSON, run `node --check` when Node is available, and package ZIP entries with forward-slash paths required by Oracle DV.

The sample `com-company-arctweenviz.zip` has been validated for:

- `customviz/<plugin-id>/plugin.xml` structure.
- Renderer and data model handler JavaScript syntax.
- Forward-slash ZIP paths.
- Required CSS, icon, and NLS resources.

## Sample Extension

`com-company-arctweenviz.zip` is an uploadable Oracle DV custom visualization package. It renders a pure SVG Arc Tween / radial donut-style visual using:

- Rows / Label for arc labels.
- Values / Measure for arc size.
- Optional Color grouping.
- Optional Detail / Tooltip fields.

Use `sample circlepack/` as the Oracle DV compatibility reference when creating new visualizations.

## License

This project is licensed under the MIT License. See `LICENSE`.

Note: `sample circlepack/` is included as an Oracle DV compatibility reference and may be subject to Oracle's original sample terms.
