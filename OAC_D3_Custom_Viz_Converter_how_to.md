# How to Import, Set Up, and Use the OAC D3 Custom Viz Converter Skill

## Headline Options

1. Build Oracle Analytics Custom Visualizations Faster with the OAC D3 Custom Viz Converter Skill
2. From D3.js to Oracle Analytics: A Practical Developer Workflow for Custom Visuals
3. Converting D3 Visuals into OAC Custom Visualizations with a Reusable Codex Skill

## Introduction

Creating a custom visualization for Oracle Analytics Cloud or Oracle Data Visualization is powerful, but it is rarely just a charting exercise.

A developer has to understand the D3 visual, design the Oracle Analytics bucket contract, create `plugin.xml`, write the renderer, build the data model handler, prepare styles and localization files, validate JavaScript syntax, avoid Oracle DV caching issues, and package the final ZIP in the exact structure Oracle expects.

That is a lot of repeated setup before the actual visualization can even be tested.

The `oac-d3-custom-viz-converter` skill was created to make this process repeatable. It captures the lessons from building a working Arc Tween visual and turns them into a guided developer workflow for converting D3.js examples into uploadable Oracle Analytics custom visualization extensions.

## What the Skill Does

The `oac-d3-custom-viz-converter` skill helps developers convert D3.js visualizations, JavaScript snippets, HTML examples, GitHub projects, Observable notebooks, or existing Oracle DV custom visualization folders into a structured Oracle Analytics custom visualization extension.

The skill package includes:

- `SKILL.md` with the main workflow and guardrails.
- `references/` with guidance for OAC extension structure, bucket contracts, D3 feasibility, renderer rules, output templates, and validation.
- `assets/oac-extension-template/` with a reusable custom visualization scaffold.
- `scripts/` for analyzing D3 source, creating an extension scaffold, validating an extension, and packaging the uploadable ZIP.
- `agents/openai.yaml` for Codex skill metadata.

Instead of asking a developer to remember every Oracle DV packaging rule, the skill guides the agent through the full conversion path.

## Why This Helps Developers

Without the skill, a developer often has to rediscover the same issues for every new visual:

- Which Oracle Analytics bucket should map to rows, measures, color, and tooltip?
- How should `plugin.xml` be structured?
- Which D3 APIs are safe inside Oracle DV?
- Why is the chart blank even though the code looks correct?
- Why does Oracle DV still load the old JavaScript after upload?
- Why does the ZIP upload fail even though the files exist?

The skill reduces that friction by enforcing a proven workflow:

- Start with a conservative Oracle DV extension contract.
- Design the bucket assignment before writing renderer code.
- Prefer stable SVG or canvas rendering when D3 compatibility is uncertain.
- Render into the correct Oracle DV HTML container.
- Show visible no-data and render-error messages instead of blank canvases.
- Guard optional color and tooltip behavior.
- Bump `version` and `categoryVersion` after changes.
- Validate `plugin.xml`, JavaScript files, and ZIP paths before upload.

The result is faster development, fewer repeated mistakes, cleaner handover, and a more predictable route from D3 prototype to Oracle Analytics extension.

## Importing the Skill

The skill is delivered as:

```text
oac-d3-custom-viz-converter skill.zip
```

The ZIP contains a top-level folder named:

```text
oac-d3-custom-viz-converter/
```

That folder contains the required `SKILL.md` file plus scripts, references, templates, and assets.

### Option 1: Install as a User Skill

Use this option when you want the skill available across multiple projects.

On macOS or Linux:

```bash
skill_root="$HOME/.codex/skills"
mkdir -p "$skill_root"
unzip -o "oac-d3-custom-viz-converter skill.zip" -d "$skill_root"
ls "$skill_root/oac-d3-custom-viz-converter"
```

In Windows PowerShell:

```powershell
$skillRoot = "$env:USERPROFILE\.codex\skills"
New-Item -ItemType Directory -Force -Path $skillRoot
Expand-Archive -LiteralPath ".\oac-d3-custom-viz-converter skill.zip" -DestinationPath $skillRoot -Force
Get-ChildItem "$skillRoot\oac-d3-custom-viz-converter"
```

Then restart Codex so it can discover the new skill.

### Option 2: Install as a Project Skill

Use this option when the skill should travel with a specific repository or project workspace.

On macOS or Linux:

```bash
mkdir -p ".agents/skills"
unzip -o "oac-d3-custom-viz-converter skill.zip" -d ".agents/skills"
ls ".agents/skills/oac-d3-custom-viz-converter"
```

In Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force -Path ".\.agents\skills"
Expand-Archive -LiteralPath ".\oac-d3-custom-viz-converter skill.zip" -DestinationPath ".\.agents\skills" -Force
Get-ChildItem ".\.agents\skills\oac-d3-custom-viz-converter"
```

Then restart Codex in that workspace.

## Basic Setup Checklist

Before using the skill, prepare the following:

- A working Codex environment with skills enabled.
- Python, because the bundled helper scripts are Python scripts.
- Node.js, recommended for `node --check` JavaScript validation.
- Access to Oracle Analytics Cloud or Oracle DV for final upload testing.
- The D3 source you want to convert, such as a JavaScript file, HTML file, GitHub example, Observable code, or pasted snippet.
- A decision about the minimum data fields the visual needs.

For most categorical visuals, start with this simple bucket contract:

| Oracle Analytics Bucket | Required | Purpose |
|---|---:|---|
| Rows / Label | Yes | Category, label, segment, or item name |
| Values / Measure | Yes | Numeric value used for angle, size, height, or radius |
| Color | No | Optional grouping or segment color |
| Detail / Tooltip | No | Optional metadata shown in tooltips |

## How to Use the Skill

Once imported, ask Codex to use the skill directly.

Example prompt:

```text
Use the oac-d3-custom-viz-converter skill.

Convert this D3 visual into an Oracle Analytics custom visualization extension.

Source:
[paste D3 code or provide a local file/link]

Target plugin id:
com-company-myvisual

Display name:
My Visual

Bucket contract:
- Rows / Label: Category
- Values / Measure: Sales
- Color: optional Region
- Detail / Tooltip: optional Product

Create the extension folder, validate it, package the uploadable ZIP, and tell me exactly which fields to place in Oracle Analytics.
```

The skill then guides Codex through these steps:

1. Intake the D3 source.
2. Classify the conversion feasibility as green, amber, or red.
3. Decide the Oracle Analytics bucket contract.
4. Scaffold the extension folder.
5. Implement the renderer, data model handler, styles, NLS files, and manifest.
6. Validate the generated files.
7. Package the final uploadable ZIP.
8. Report the bucket assignment and limitations.

## Manual Script Workflow

Developers can also use the bundled scripts directly after extracting the skill.

macOS/Linux example:

```bash
skill="$HOME/.codex/skills/oac-d3-custom-viz-converter"

python3 "$skill/scripts/create_oac_extension.py" \
  --plugin-id "com-company-arctweenviz" \
  --display-name "Arc Tween Viz" \
  --output-dir "./com-company-arctweenviz" \
  --visual-kind "donut" \
  --version "1.0.1"

python3 "$skill/scripts/validate_oac_extension.py" \
  --extension-dir "./com-company-arctweenviz"

python3 "$skill/scripts/package_oac_extension.py" \
  --extension-dir "./com-company-arctweenviz" \
  --zip-out "./com-company-arctweenviz.zip"
```

Windows PowerShell example:

```powershell
$skill = "$env:USERPROFILE\.codex\skills\oac-d3-custom-viz-converter"

python "$skill\scripts\create_oac_extension.py" `
  --plugin-id "com-company-arctweenviz" `
  --display-name "Arc Tween Viz" `
  --output-dir ".\com-company-arctweenviz" `
  --visual-kind "donut" `
  --version "1.0.1"

python "$skill\scripts\validate_oac_extension.py" `
  --extension-dir ".\com-company-arctweenviz"

python "$skill\scripts\package_oac_extension.py" `
  --extension-dir ".\com-company-arctweenviz" `
  --zip-out ".\com-company-arctweenviz.zip"
```

The validator reads `plugin.xml` to discover visual-specific filenames like `arcTweenViz.js` and `arcTweenVizdatamodelhandler.js`, so the workflow works even when the extension does not use generic `renderer.js` names. If Node.js is not on `PATH`, set `OAC_D3_NODE`, `CODEX_NODE`, or `NODE_BINARY`; in Codex Desktop on macOS, the validator also checks the bundled Node runtime.

In practice, most developers will let Codex run these steps, inspect the generated files, and adjust the renderer logic based on the target visual.

## Example: Arc Tween Visual

The Arc Tween visual is a good example because it looks simple on the surface, but it still touches the hard parts of Oracle DV custom visualization development.

The goal was to create an Oracle Analytics custom visualization that renders a radial donut-style Arc Tween chart from a label field and a numeric measure.

The final sample extension uses:

| Item | Value |
|---|---|
| Plugin folder | `com-company-arctweenviz` |
| Plugin ID | `com-company-arctweenviz` |
| Display name | `Arc Tween Viz` |
| Renderer | `arcTweenViz.js` |
| Data model handler | `arcTweenVizdatamodelhandler.js` |
| Styles | `arcTweenVizstyles.css` |
| Upload package | `com-company-arctweenviz.zip` |

### Arc Tween Bucket Assignment

For the sample Arc Tween visual, the minimum Oracle Analytics fields are:

```text
Rows / Label:
- Place: Customer Name
- Purpose: Each customer becomes one arc segment.

Values / Measure:
- Place: Profit
- Purpose: Profit controls the arc size and total value.

Color:
- Optional
- Place: Region, Segment, or another grouping field if needed.

Detail / Tooltip:
- Optional
- Place: Any extra descriptive field that should appear in the tooltip.

Unsupported buckets:
- Size: not used
- Glyph: not used
```

### What the Skill Protects Against in This Example

The Arc Tween implementation shows why a reusable skill matters.

During custom visualization development, several small issues can break the result:

- A ZIP can fail if it contains Windows backslash paths instead of forward-slash paths.
- Oracle DV can cache old JavaScript unless `version` and `categoryVersion` are bumped.
- A renderer can silently fail and show a blank canvas if errors are not visible.
- D3 API differences can break rendering inside Oracle DV.
- Calling optional Color APIs when no Color bucket exists can crash the visual.
- Drawing into the wrong container can make the visual appear missing.

The skill turns those lessons into default behavior. For Arc Tween, the safer implementation strategy was:

- Render into `viz.ContextProperty.HTML_CONTAINER` first.
- Use a pure SVG renderer instead of relying on a specific D3 runtime.
- Parse formatted numeric values safely.
- Ignore zero or invalid values for the donut segments.
- Collapse very large category lists into `Other`.
- Show a clear no-data or render-error message.
- Validate JavaScript and manifest JSON before packaging.
- Package the ZIP with Oracle-compatible forward-slash paths.

## Implementation Flow for a New Visual

When using the skill for a new D3 visual, the developer workflow is:

### 1. Provide the D3 Source

The source can be:

- A pasted JavaScript snippet.
- A local `.js`, `.html`, or `.css` file.
- A ZIP containing a D3 example.
- A GitHub project or file.
- An Observable notebook export.
- An existing Oracle DV extension folder.

### 2. Decide the Visual Contract

Before writing code, decide what the visual needs from Oracle Analytics.

For example:

```text
Rows / Label: Customer Name
Values / Measure: Profit
Color: optional Segment
Detail / Tooltip: optional Product Category
```

This prevents the renderer from being built around unclear or unstable data assumptions.

### 3. Generate or Update the Extension

The skill creates the Oracle DV extension structure:

```text
extension-root/
  resourcefolder.lst.json
  customviz/
    com-company-visualname/
      plugin.xml
      renderer.js
      datamodelhandler.js
      styles.css
      icon.png
      nls/
        messages.js
        root/
          messages.js
```

For existing extensions, the skill can inspect and repair the current files instead of starting from scratch.

### 4. Implement the Renderer Safely

The renderer should:

- Normalize Oracle DV data into a plain internal array.
- Validate required fields.
- Render visible output only after data is checked.
- Avoid silent failures.
- Use guarded D3 APIs or pure SVG/canvas.
- Keep optional behavior optional.

For Arc Tween, the internal data shape is conceptually:

```javascript
[
  { label: "Customer A", value: 12345, color: "Segment 1", details: [] },
  { label: "Customer B", value: 9820, color: "Segment 2", details: [] }
]
```

Once data is normalized, the renderer can focus on layout and drawing.

### 5. Validate Before Upload

Before handing the extension to a developer or business user, the skill checks:

| Check | Purpose |
|---|---|
| Required files exist | Confirms the extension structure is complete |
| `plugin.xml` readable | Confirms Oracle DV can discover the plugin |
| Embedded JSON parses | Catches broken manifest configuration |
| JavaScript syntax passes | Catches renderer and handler syntax errors |
| Plugin ID matches folder | Prevents discovery and upload issues |
| ZIP paths use forward slashes | Prevents Oracle DV packaging failures |
| ZIP contains `customviz/<plugin-id>/plugin.xml` | Confirms uploadable layout |

### 6. Upload to Oracle Analytics

After packaging, upload the generated ZIP to Oracle Analytics.

Typical upload flow:

1. Open Oracle Analytics.
2. Go to the custom visualization or extensions upload area.
3. Upload the generated ZIP.
4. Refresh the browser.
5. Add the visual to a workbook.
6. Assign the required buckets.
7. Test with the sample data fields.

For the Arc Tween example:

```text
Rows / Label: Customer Name
Values / Measure: Profit
```

## What Developers Gain

The biggest benefit of the skill is not just code generation. It is repeatability.

Developers get:

- A reusable conversion workflow.
- A known-good Oracle DV scaffold.
- Built-in validation checks.
- Safer packaging.
- Clear bucket assignment guidance.
- Reduced trial-and-error during upload.
- A faster way to turn visual ideas into working Oracle Analytics extensions.

Business teams also benefit because developers can deliver more custom visuals with less manual rework. Instead of spending most of the time debugging `plugin.xml`, data-model mapping, and ZIP structure, the team can focus on the visual experience and the business question the chart is meant to answer.

## Conclusion

The `oac-d3-custom-viz-converter` skill turns D3-to-Oracle-Analytics custom visualization development into a repeatable workflow.

Using the Arc Tween visual as an example, the skill shows how to move from a D3-style chart idea to a packaged Oracle DV extension with a clear bucket contract, safer renderer, validation report, and uploadable ZIP.

For developers, this means less time fighting boilerplate and packaging rules, and more time building useful, polished custom visuals for Oracle Analytics users.

## SEO Notes

Primary keyword:

```text
Oracle Analytics custom visualization
```

Related keywords:

```text
OAC custom visualization
D3.js Oracle Analytics
Oracle DV custom visual
Codex skill
D3 to OAC converter
```

Suggested meta description:

```text
Learn how to import, set up, and use the OAC D3 Custom Viz Converter skill to build Oracle Analytics custom visualizations faster.
```
