---
name: FortiGate Head-to-Head
description: Side-by-side comparison of 2 to 5 FortiGate, FortiWiFi or FortiGate
  Rugged models (hardware and VM) from official Fortinet datasheet data, or a
  FortiGate against Palo Alto PA-Series, Cisco Secure Firewall (FTD) and Cisco
  Meraki MX models from their own datasheets. Finds the closest competitor model
  for a FortiGate, or the closest FortiGate for a competitor model. Shows a table
  in chat and publishes a Fortinet-branded side-by-side report as a FortiAgent
  artifact, one artifact per comparison, updated in place on later runs. Use when
  the user says "compare the 90G and 120G", "120G vs PA-3410", "what's comparable
  to a 120G from Palo Alto", "what FortiGate replaces a Firepower 1150", "match
  this MX85", "comparable to an MX450 with at least 6 x 10G ports", or asks which
  model has more of a given spec or enough ports.
ftnt-ai-agent:
  format: 3
  autoLoad: true
  uses: []
  tags:
    - fortigate
    - datasheet
    - compare
    - competitive
    - sizing
    - artifact
---
Version 2.0.0. Compare FortiGate models with each other or with Palo Alto, Cisco Secure Firewall (FTD) and Meraki MX models from datasheet data. Every run posts a table in chat and publishes the full side-by-side report as a FortiAgent artifact page. Everything is read-only. This skill is self-contained: it loads no other skill.

## Data source
All specs come from three projects that extract them from official datasheets every week. The skill's helper `ds-specs.js` does every fetch, match and size pick; never fetch or parse the data any other way.

| Vendor | Repository | Data |
|---|---|---|
| Fortinet FortiGate, FortiWiFi, FortiGate Rugged | `jclark1978/ds-grabber` | hardware and VM |
| Palo Alto Networks PA-Series | `jclark1978/palo-ds-grabber` | hardware only (VM-Series datasheets have no spec tables) |
| Cisco Secure Firewall / Firepower (FTD and ASA), Meraki MX, Cisco 8000 (MX), Threat Defense Virtual, ASAv | `jclark1978/cisco-ds-grabber` | hardware and virtual |

- If every URL from a repository answers 404, that GitHub repository is private. Say so in one line and stop. Never fall back to remembered specs.
- Competitor data is only fetched when a competitor model is named or a match is requested.

## Step 0: Set up and fetch
The fetch is the purpose of this skill and is expected on every run. Setup is two plain commands at most. Skill files are not on the local disk; do not look for them there.

1. Download the helper into the session working directory, every run, without checking for it first:
   `curl -s -o ds-specs.js https://raw.githubusercontent.com/jclark1978/ds-grabber/fortiagent-h2h-v2.0.0/skills/fortiagent/fortigate-head-to-head/ds-specs.js`
   The helper downloads `fortigate-head-to-head-template.html` itself when a report needs it. No version check is needed.
2. Only if that curl fails: load `ds-specs.js` with the skill tool. The skill tool saves a large file as a tool-output file containing JSON; write it out with this exact command, using that file's path:
   `node -e "const fs=require('fs');fs.writeFileSync('ds-specs.js',JSON.parse(fs.readFileSync(process.argv[1],'utf8')).content)" <tool-output-file>`
   Do the same for `fortigate-head-to-head-template.html` (same command, that file name) only if the helper reports it could not download the template.
3. Never search the disk for skill files, never copy them from other session folders, and never retype a file by hand.
4. Pick the command from the request. Pass each model name exactly as typed, as one argument; quote names with spaces.

| The user asks for | Command |
|---|---|
| FortiGates only: "compare the 90G and 120G" | `node ds-specs.js --report auto 90G 120G` |
| Named models across vendors: "120G vs PA-3410 vs Firepower 1150" | `node ds-specs.js --report auto 120G PA-3410 "Firepower 1150"` |
| Comparable competitors for a FortiGate, no vendor named | `node ds-specs.js --match auto --report auto 120G` |
| One vendor: "what's comparable to a 120G from Palo Alto" | `node ds-specs.js --match palo --report auto 120G` |
| "from Cisco" | `node ds-specs.js --match cisco --report auto 120G` (returns both the closest FTD and the closest Meraki MX) |
| Only FTD, or only Meraki | `--match ftd` or `--match meraki` |
| Two vendors | `--match palo,meraki` |
| A FortiGate to replace a competitor: "what FortiGate replaces a PA-3410" | `node ds-specs.js --match auto --report auto PA-3410` |
| A port requirement: "comparable to an MX450 with at least 6 x 10G ports" | `node ds-specs.js --match auto --min-ports 10G:6 --report auto MX450` |
| Ports on named models: "does the 200G have 6 x 10G" | `node ds-specs.js --min-ports 10G:6 --report auto 200G` |
| A request sent from a match report's "Ask FortiAgent to add" button | The exact command in the message (it uses `--add`); see Requests sent from the report |

`--min-ports SPEED:COUNT` counts fixed data ports at that speed or faster (10G:6 means six ports that run at 10G or more; 25G ports count toward 10G). It can be repeated (`--min-ports 10G:6 --min-ports 25G:2`). In match mode only models that pass are picked. Management, HA, console, USB and modular expansion slots are not counted.

5. It prints one JSON object. Build everything you print from that output.
   - FortiGate only: `source`, `resolved[]`, `unresolved[]` (each with `query` and `candidates`), `report`, `report_path`, `artifact`.
   - Cross-vendor (any competitor, or `--match`): also `cross_vendor: true`, `mode` ("compare" or "match"), `match` (match mode only), `table_md` (the chat table, ready to post), `caveats[]`, and `resolved[]` entries with `vendor`, `line` and `software`.
   - `artifact` (only when a report file was written): `key`, `title` and `fingerprint`, used in Step 3.
   - `no_report` (only when no report file was written): the reason.
   - Every hardware entry in `resolved[]` has `ports` (data ports by speed, for example "8 x 10G, 8 x 5G, 12 x 1G"). With `--min-ports` it also has `port_check` (`pass`, and `have` against `required`). Answer port questions from these fields only.
6. An `{"error": ...}` output means the fetch failed or the request is not supported. Report it in one line and stop.

If node cannot reach the network but curl can, save each needed file with curl (`curl -s -o ds-models.json https://raw.githubusercontent.com/jclark1978/ds-grabber/main/data/models.json`, and the same `data/models.json` path from `palo-ds-grabber` as `pa-models.json` and from `cisco-ds-grabber` as `cisco-models.json`), then add `--data ds-models.json --palo-data pa-models.json --cisco-data cisco-models.json` to the command.

Everything the answer needs comes from the helper's JSON output. Do not list or fetch the data repositories yourself, do not read or parse the report HTML, and do not web search to confirm a spec. If the user asks for something the helper does not output, say it is not in the datasheet data.

Shell rules for this skill, with no exceptions:
- One plain command per call: no `>` redirect, no `$(...)`, no backtick, no variable, no `cd ... && ...`. A line like that cannot be read as plain commands and always raises an approval.
- Write only inside the session working directory. `/tmp` and every other path outside the chat ask for approval on every call, and those can never be granted.
- Never run a command that prints credentials or tokens: `gh auth status`, `env`, `printenv`, `cat` on a key file.

## Step 1: Resolve the models
- FortiGate names: the helper strips FortiGate, FortiWiFi, Rugged, FGT, FG-, FWF-, FGR- and spaces, and matches bare codes such as 90G, 51G, 1800F-DC or VM04S. A plain code such as 70G means the FortiGate model unless the user said FortiWiFi or Rugged.
- Competitor names: PA-3410, 3410, "Palo Alto 3410"; "Firepower 1150", FPR-1150, 1150, "Secure Firewall 3110", 3110; MX85, "Meraki MX85", C8111-G2-MX, "vMX Small"; "TDv 8 vCPU AWS", "ASAv10 Azure". A bare code tries FortiGate first, then Palo Alto and Cisco.
- Every entry in `unresolved[]` needs the user. No report is written while any remain (`no_report` says so), so no artifact is created either.
  - When it has `candidates`: call the `question` tool with the question "Which model did you mean by <query>?" and one option per candidate, exactly as printed. Do not write the question in the reply. Call it as the last action of the turn. Only if the tool returns an error, ask the same question in chat.
  - With no candidates: say the model is not in the datasheet data. Never guess.
  - Then run the same command again with the settled names.
- More than 5 models: ask in chat which 5 to compare.

## Step 2a: Chat table, FortiGate only
Take the entries from `resolved[]` and post one markdown table.
- Columns: Spec, then one column per model (use `model`), in the order of `resolved[]`: the helper sorts them smallest to largest (hardware by model number, then VMs by size), whatever order the user typed. Keep that order. With exactly 2 models add a last column "<second> vs <first>" with the percent difference, "Same" when equal, one decimal when under 1%.
- Rows, in this order, only when at least one model has the field:
  Threat Protection Throughput (`threat_protection_throughput_mbps`), NGFW Throughput (`ngfw_throughput_mbps`), IPS Throughput (`ips_throughput_mbps`), SSL Inspection Throughput (`ssl_inspection_throughput_mbps`), Firewall Throughput 1518 B UDP (`fw_throughput_1518_mbps`), Firewall Throughput 64 B UDP (`fw_throughput_64_mbps`), Concurrent Sessions (`concurrent_sessions`), New Sessions/Sec (`new_sessions_per_sec`), Firewall Policies (`firewall_policies`), IPsec VPN Throughput (`ipsec_throughput_mbps`), Site-to-Site IPsec Tunnels (`ipsec_tunnels_g2g`), Client-to-Site IPsec Tunnels (`ipsec_tunnels_c2g`), VDOMs Max (`vdoms_max`), Max FortiSwitches (`max_fortiswitches`), Max FortiAPs (`max_fortiaps_total`).
- Format from `value`: throughput of 1000 Mbps or more as Gbps (28000 becomes "28 Gbps"), otherwise Mbps; counts with thousands separators. When `value` is null, show `raw` ("N/A", "TBA"); when the field is absent, show "not listed".
- Bold the best value in each row (highest, except latency where lowest wins). Bold every tied best value.
- When the run used `--min-ports`, add a last row "Data Ports" from `ports`, with "(meets)" or "(below N x 10G)" from `port_check`.
- Under the table, 2 to 3 plain sentences on the differences that matter to a customer, for example "The 120G adds about 27% threat protection throughput, doubles firewall policies, and supports 10x the site-to-site tunnels."
- Then one line per model: "<model> datasheet: <spec_url>".
- When a VM is compared with hardware, add: "The FortiGate VM datasheet lists capacity only, not throughput."
- Mention once that performance values are "up to" figures with test conditions in each datasheet's footnotes. No other caveats.

## Step 2b: Chat output, cross-vendor
Vendors test differently, so numbers are not like-for-like. Every cross-vendor reply says so and shows the software each competitor figure was measured on.

1. Match mode only, first: one short table from `match`, columns Vendor, Closest model, Figure, Difference, Next size. Fill it from `match.results[]`: `vendor_label`, `best.model`, `best.anchor`, `best.diff_pct` (as "+7%", "-12%", "Same" when 0), and `alternative.model` with its `anchor` ("None" when null). Above it, one line: "Matched on <match.anchor.basis>: <match.source_model> is <match.anchor.value> (<match.anchor.metric>)." Add each result's `note` when present. For each entry in `match.unmatched[]`, one line: "<vendor_label>: no match, <reason>."
   - Matching rules, for your explanation if asked: threat throughput for hardware (FortiGate Threat Protection, Palo Alto Threat Prevention, Cisco FTD FW + AVC + IPS because Cisco publishes no figure with anti-malware, Meraki Advanced Security), vCPU count for virtual. Hardware matches only hardware. Rugged matches rugged when one is within 2x. Older E-generation FortiGates and variant models (POE, DSL, 5G and so on) are left out of FortiGate picks.
2. Post `table_md` exactly as printed. With `--min-ports` it already ends with a "Data Ports by Speed" row; add one line saying which models meet the requirement, from `port_check`, and the `match.port_filter` used. It is already in the right order (FortiGate first, then Palo Alto, Cisco FTD, Meraki), formatted, with best values in bold only on rows where every vendor's metric is a close match. Do not rebuild it, reorder it or add bold.
3. Under it: "† Different test method, or the closest figure the vendor publishes." Then each line from `caveats[]` as a short bullet list.
4. One line with each model's software from `resolved[].software`, for example "Measured on: Palo Alto PA-460 PAN-OS 12.1; Cisco Secure Firewall 240P Threat Defense (FTD); FortiGate FortiOS version not stated in datasheet."
5. 2 to 3 plain sentences on what matters to the customer, based only on rows without a †. Never claim a win on a † row.
6. One line per model: "<model> datasheet: <spec_url>".
7. Mention once that performance values are "up to" figures.

When `no_report` says "no comparable model found" (for example a Palo Alto request for a FortiGate VM, or an ASAv source), say why from `match.unmatched[]` and stop; there is no table, report or artifact.

## Step 3: Publish the report as an artifact (every run that wrote a report)
The command in Step 0 already wrote the report file (`report`) in the session working directory, from the skill's template, with the data embedded. Publish that file as `index.html` of a FortiAgent artifact page. Do this in the same turn as the helper run, before the chat reply: an artifact still empty when the turn ends is discarded.

How artifacts behave, so the steps below make sense:
- Titles cannot be changed after `create_artifact`, so each artifact's identity is chosen so its title stays true. The helper builds `artifact.key` and `artifact.title` for you:
  - Compare run (named models): one artifact per exact set of models, title lists them. A different set is a different artifact.
  - Match run: one artifact per source model and target, title like "Head-to-Head: Palo Alto PA-3430 vs closest FortiGate". Models added with `--add` keep the same key, so they go into the same artifact as a new version.
- The side panel refreshes when the artifact it shows gets a new version. That is why adding a model updates the open report instead of creating a new one.
- There is no tool to list, find or open artifacts. This skill reuses an artifact only within the current chat, where the earlier turn is still in the conversation. Never save artifact IDs or keys to memory: FortiAgent memory is small and shared with everything else the user keeps there.
- Every write saves a version and puts an Open card for the artifact in the chat. A read does neither. So a rerun always writes, even when the data has not changed.
- The side panel never switches to a different artifact on its own. When a turn creates a new artifact while another one is open, the user only sees the new one through its card.

1. Look back in this chat for an earlier helper output with the same `artifact.key`, and the artifact ID that turn created or wrote (from its `create_artifact` or `write_artifact_file` result).
2. Found: call `write_artifact_file` with that artifact ID, file `index.html`, `source` set to `report`, and `summary` "Datasheet refresh, data <artifact.fingerprint>".
3. Not found in this chat, or the write in step 2 returns an error:
   - Call `create_artifact` with `title` = `artifact.title`, `kind` = `page`, and `style` = the Fortinet brand style. The brand style installs `style/tokens.css` and `style/logos/`, which the template links.
   - Call `write_artifact_file` with the returned ID, file `index.html`, `source` set to `report`, and `summary` "First version, data <artifact.fingerprint>".
4. Do not write to memory in this skill.
5. Write results: an error means the file was not saved; fix the cause once (for example create a new artifact as in step 3) and report it in one line if it still fails. A warning means it was saved; warnings need no mention unless the user asks.
6. Always pass the file with `source`. Never send the report as `content`, never edit `index.html` with `edit_artifact_file`, never edit the template or the generated file by hand, and never paste records yourself. Ordinary file write and edit tools put files in the chat folder, not in the artifact.
7. Never rebuild the report, or any part of it, as an inline widget or `show_widget` view. The artifact is the report.
8. After the table and its sentences, add one line: "Full side-by-side report: <artifact.title>. Open it from the card in this chat or from the Artifacts library; export it as PDF or HTML from there."
9. When this turn created a new artifact and an earlier turn in this chat already showed a different one, start the reply with this line, before anything else: "New report created: <artifact.title>. Click Open on its card; the panel is still showing the previous report."

What the report contains:
- FortiGate only: model cards, every published spec in sections, hardware, test conditions and datasheet links.
- Cross-vendor: vendor cards, how the match was chosen, every value with the vendor's metric name and a Loose or Nearest tag where the tests differ, hardware, comparison notes, all published specs per model, and test conditions per vendor.
- Match mode: an Ask FortiAgent to add button under each "Next size the other way" model. It appears only inside FortiAgent when the page can send to the chat, never in the Artifacts library, exports, shared views or print, so customer copies stay clean.
- Expand all, Collapse all and Copy CSV. Print / Save PDF appears only outside FortiAgent; inside, the artifact's own export does that.
- All data is embedded. The page makes no network requests except Google Fonts.

## Requests sent from the report
A message sent from the artifact arrives as the user's next turn, marked as sent from the artifact. Treat it as if the user typed it.

"FortiGate Head-to-Head: add the <model> to this report ... Update this same report. Run exactly: <command>":
- Download the helper as in Step 0 if this chat has not, then run the command from the message exactly as written. It is a match run with `--add`, so the match section stays and the new model joins it.
- Keep every model already in the report. Do not swap one out, and do not ask which to keep: up to 5 models is supported.
- `artifact.key` is the same as the open report's, so Step 3 finds that artifact in this chat and writes a new version to it, with `summary` "Added <model>, data <artifact.fingerprint>". The open panel refreshes to show it. Do not create a new artifact for an add.
- Start the reply with: "Added the <model> to the open report. It refreshes in the panel; earlier versions stay in its version list." Then post the cross-vendor chat output from Step 2b.

## Rules
- Every spec comes from the datasheet data through `ds-specs.js`. Never invent or remember a value, for any vendor. If something is not found, say so.
- Always include each model's datasheet link.
- Up to 5 models per comparison. A match is one model in, the closest per vendor out.
- Matching runs FortiGate to competitors or a competitor to FortiGate, never competitor to competitor.
- Competitor model names always carry their vendor, exactly as the helper prints them in `model`: "Palo Alto PA-3410", "Cisco Secure Firewall 3110 (FTD)", "Cisco Firepower 1150 (FTD)", "Cisco Meraki MX95". Never shorten them to a bare model number in chat, sentences or tables.
- Cross-vendor replies always say figures are not like-for-like, show the software version, and never claim a FortiGate win on a † row.
- Use "Not published" for a competitor field its datasheet does not list. Never say "not disclosed".
- One artifact per set of models within a chat. Never create a second artifact for a key this chat already has a working artifact for. Never store artifact IDs in memory.
- One plain shell command per call, all writes inside the session working directory, no commands that print credentials.
- No em dashes. Plain, direct language. Oxford comma. No registered or trademark symbols in running text. Product names exactly: FortiGate, FortiWiFi, FortiSwitch, FortiAP; Palo Alto Networks, PAN-OS; Cisco Secure Firewall, Firepower, Threat Defense (FTD), Meraki MX.
