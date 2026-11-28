# FortiGate Head-to-Head: What Changed

## v2.0.0 (2026-11-27)

The side-by-side report is now a **FortiAgent artifact**, built on FortiAgent's new Artifacts feature. It used to be an HTML file in the chat folder that you opened in a browser. Now it is a branded, versioned page inside FortiAgent, and you can add models to it from the report itself.

### Report published as a FortiAgent artifact
- Every run publishes the report as an artifact page with the Fortinet brand style: logo, brand colours, and Inter type from FortiAgent's own brand files.
- A card with an **Open** button appears in the chat. The report also stays in the **Artifacts** library after the chat ends.
- Export to PDF or HTML from the artifact. That replaces the old "open it in your browser" question and the shell command it ran.
- **One artifact per comparison within a chat.** Running the same comparison again in the same chat writes a new version instead of a duplicate. Each version note carries a data fingerprint (for example "Datasheet refresh, data 16e51c42870f"). If the fingerprint is unchanged, the datasheet data hasn't changed either.
- Titles describe the comparison and stay accurate as the report changes:
  - Named models: "Head-to-Head: 90G vs 120G"
  - Match runs: "Head-to-Head: Palo Alto PA-3430 vs closest FortiGate"
- Nothing is saved to FortiAgent memory. A new chat starts new artifacts.

### New: add another model from the report
- In a match report, each model in the **Next size the other way** column has an **Ask FortiAgent to add** button.
- Clicking it keeps every model already in the report, adds the one you picked, and **updates the open report in place**. The panel refreshes, and the previous version stays in the artifact's version list.
- The match section stays, with a line listing the models you added. Keep adding until the report holds 5 models.
- The button appears only inside FortiAgent. It is hidden in the Artifacts library, exports, and print, so copies you send to customers carry no agent controls.

### Other changes
- **Up to 5 models** per comparison (was 4).
- **Phones:** reports read at 360 px wide. Tables with 3 or more models scroll inside their own frame with the spec column pinned.
- **Copy CSV** replaces Export CSV, with a select-and-copy box where the clipboard isn't available. **Print / Save PDF** appears only outside FortiAgent; inside, use the artifact's export.
- **No network requests from the report** apart from Google Fonts. All data is embedded, as the artifact sandbox requires; the old fallback that loaded data live from GitHub is gone.
- Clicking a model choice now uses FortiAgent's `question` tool every time, instead of sometimes printing the question as text.

### Helper (`ds-specs.js` 2.0.0)
- New `--add <model_id>` option for match runs. You can repeat it, up to 5 models in total.
- New `artifact` output: `key`, `title`, `fingerprint`.
- Two output fields renamed: the reason no report was written is now `no_report`, and vendors with no match are now `match.unmatched`.
- Needs template v2.0; an older template is rejected.
- Downloaded from the `ds-grabber` branch `fortiagent-h2h-v2.0.0`.

### Known limits
- FortiAgent's panel doesn't switch to a different artifact by itself. A **new** comparison shows up as a card in the chat; click Open. Adding a model to the open report refreshes it in place.
- Artifacts are stored on this computer only, so there is no live sharing. Send customers a PDF export.
- The add button is in match reports only, not in comparisons of models you name yourself.

### Upgrading from v1.2.0
1. Import `fortigate-head-to-head-v2.0.0.tgz` into FortiAgent.
2. Optional: remove any old "FGT-H2H" and "artifact-test" entries from FortiAgent memory. v2.0.0 doesn't use them.
