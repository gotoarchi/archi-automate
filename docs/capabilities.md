# Archi Automate — Capability Reference

A plain-language reference of what Archi Automate can do across hosts, current as of version **27.62**. For setup, see [`connect.md`](connect.md); for the product overview, see https://goto.archi/ai-for-aec.

All capabilities are exposed as MCP tools, namespaced per host (`revit_*`, `archicad_*`, `rhino_*`, `grasshopper_*`, `autocad_*`, `vectorworks_*`, `sketchup_*`, `blender_*`, `qgis_*`, `unreal_*`, `femdesign_*`, `ifc_*`, `forma_*`, `acc_*`), plus the Dynamic Bridge's `dotnet_*` tools, image-generation tools (`render_*`, `provider_*`), with cross-host tools so the AI can target any open session and check the connection (`archi_check_connection`, since 27.45: a reply that starts with "Connected" means it works). Since 27.45 the AI can also take a picture of the view in Archicad, AutoCAD, Blender, QGIS, Rhino, SketchUp, Unreal and Vectorworks (`<host>_capture_view`, as in Revit) to check its work.

---

## Across every host
- **Natural-language query** — ask about elements, parameters, quantities, and structure without knowing the host's commands.
- **Analysis** — summarize models, find inconsistencies, check data completeness.
- **Automation** — the AI composes multi-step operations for you; for most hosts this spans the host's full capability surface, not a fixed command list.
- **Multi-session, multi-host** — one conversation can reach every supported tool at the same time and carry intent between them.
- **Voice** — available wherever your connected AI client provides it.

## Revit (2024 / 2025 / 2026 / 2027)
- Read and query any open model; author and modify elements; governed writes with automatic rollback on failure.
- **Publish to the cloud** — save an open local model into an Autodesk cloud project as a cloud model, keeping its workshared or single-user state. This is what lets cloud models take part in the project move described under Construction Cloud below.
- Fast, recoverable signal when Revit is busy (starting, modal dialog, mid-command) instead of hanging.

## AutoCAD (2021 / 2022 / 2023 / 2024 / 2025 / 2026 / 2027)
- Read and query drawings — entities, properties, layers, and document structure — across multiple open drawings.
- Governed automation of drawing operations; each supported release is served by its matching plug-in build (AutoCAD 2021-2024 by a .NET Framework 4.8 build, since 27.34; run the installer to get it).

## Archicad 27 / 28 / 29 / 30
- **Archicad's own functions** (since 27.32) — the AI uses the same functions Archicad offers to add-ons: 595 of the 606 useful ones in Archicad 30, 93 to 95% in Archicad 27, 28 and 29. Views and layouts in the Navigator; project preferences, rendering settings and tool defaults; autotexts and revisions; quantities, user data and IFC data; hotlinks; issues and BCF; Teamwork reservations; libraries and favorites; new GDL objects with their scripts and parameters; opening a project, publishing a PDF set and rendering a photo; freeform Morph elements.
- **Every element, every setting** (since 27.31) — create, read and change any element type with its documented settings: 71 element types and about 2,400 settings in Archicad 30, with geometry, doors, windows, skylights and objects with their GDL parameters, and materials, surfaces, layers and composites by name.
- **2D, views and batches** (since 27.29) — read and draw in plans, sections, elevations and layouts, and open a view.
- **How changes are applied.** Reading never changes the model and works in every Guardrails mode (`archicad_query`). Changes Archicad can undo go into one batch (`archicad_execute_batch`): all or nothing, one undo step, and they can be previewed. Changes Archicad cannot undo run in a separate step (`archicad_project_ops`); Undo does not remove them, and the answer says so. The AI looks up the setting or function it needs (`archicad_api_search`), so the tool list stays light.
- **Deletes** are allowed unless "Never delete elements" is on (off by default since 27.32; a company policy can only turn it on).
- Every generation is served by its own signed add-on, built from one shared source. The installer detects each Archicad on the machine and deploys the matching build, so mixed-version offices need no special handling. After an update, run the installer and restart Archicad: the automatic update cannot replace the add-on inside Archicad.
- Tested live in Archicad 29 and 30; Archicad 27 and 28 run the same add-on code. Not yet: creating new polygon walls, editing existing library parts in place, working in Teamwork projects (the AI can reserve elements).

## Rhino 8 and 9
- Read and query geometry and document data; author and modify; governed writes wrapped in a single undo step.
- One plug-in for every Rhino 8 (8.17 or later) and Rhino 9 (since 27.44).

## Grasshopper (inside Rhino 8 and 9)
Grasshopper 1. Grasshopper 2 is not supported.

The AI works on the **definition itself**, not just the geometry it produces.

**Read**
- The live graph: every object with its component type, canvas position, parameters, wires and solver
  state — filterable by category, message level, group or canvas selection, and paged for large
  definitions.
- Current computed **data-tree values** for any parameter.
- The **installed component catalogue** — search by name, category or GUID, and describe a component
  before using it, so the AI builds with what this machine actually has.

**Author**
- Batched graph edits — add and remove components, wire and unwire, set values — validated first and
  applied as **one Grasshopper undo step**; if any operation in the batch fails, the whole batch rolls
  back.
- **Auto-layout** arranges objects left to right by dependency depth, which is how a definition is
  read — the data flow becomes visible instead of something you reconstruct by tracing wires. Align and
  distribute are available too.
- **Clusters** — create one from an explicit selection (ports are built from the wires that crossed the
  boundary, and the surrounding graph is reconnected), explode one back onto the canvas, and save or
  load `.ghcluster` files.
- **Definitions** — create, open, duplicate, import/merge, save and close. An opened definition is
  loaded **disabled**, so components with external side effects do not fire just because a file was
  opened; solving is a separate, deliberate call.

**Debug**
- Diagnostics report each component's **actual message text** and solve phase, plus its upstream and
  downstream neighbours. One bad input turns everything after it red, so a long error list is usually
  one real error and many consequences — the report points at the **origin**: the object with a message
  whose upstream neighbours are all clean.

**See what was built**
- Export the **whole definition** to a PNG — the entire graph, not just what fits on screen, and it
  works with the editor hidden — so the assistant can look at the result of its own edits.

**Bake, deliberately**
- Baking geometry into the Rhino document is a **separate tool** from graph editing, because undoing an
  edit does not undo a bake. It takes explicit sources rather than a bake-everything default, lands as
  a single Rhino undo step, and reports what it *expected* to bake next to what it actually baked, with
  the reason when the two differ.

**Script components are gated apart from everything else**
- A script component's code runs with the machine's full privileges. Replacing it requires a **separate
  Script Authoring capability that is off by default** and that an administrator enables deliberately in
  the Guardrails app — no ordinary execution mode grants it. The write also requires the hash of the
  code that was read, so a component someone else changed in the meantime is refused rather than
  silently overwritten.

## Dynamic Bridge (since 27.28) — works with Tekla Structures
- Nothing is pre-programmed: your AI assistant reads the API of your own installation and writes the code as you ask, on your machine. It runs C# against an installed application that has a .NET Framework API (64-bit); tested with Tekla Structures 2026.
- With Tekla Structures the assistant works with the whole API of your installation — the 3D model, the drawings, the catalogs.
- **No read-only mode.** Code runs only with Guardrails set to Allow changes; Preview changes checks it without running it. Nothing is undone, committed or saved for you; an engineer checks the result.
- Replaces the `tekla_*` tools of 27.27 and earlier. Free guide: [Working with Tekla Structures through the Dynamic Bridge](../guides/tekla-structures/).

Tekla and Tekla Structures are trademarks of Trimble. Archi Automate is independent and is not affiliated with or endorsed by Trimble.

## Vectorworks 2026 and 2027
- Read and query document data; create and delete elements; export the scene for downstream simulation; save to a new file.
- Governed automation, with reads and writes dispatched so long queries never block interactive work.
- **One undo step per AI change**, and a write task that fails is rolled back (since 27.45).
- Write tasks run in Vectorworks' own Python scripting context in Vectorworks 2026 too, as in 2027 (since 27.46).
- **Building blocks** for walls, slabs, hip and gable roofs, and doors and windows cut into walls, each measured after Vectorworks has rebuilt it (since 27.45).
- **API search** of the installed version's Python reference, and **view capture** so the AI sees the drawing (since 27.45).
- While Vectorworks shows its Home screen or a dialog, nothing runs and the AI is told so; the connection recovers when it closes. Any install drive; localised editions use their own user folder, and setup finds it in every language, such as the German `Einstellungen`, also when you moved it (since 27.52).

## SketchUp 2026
- Read and query the model and its entities; export the scene, as Collada and, since 27.30, as a `.glb` that Unreal Engine can import.
- Governed Ruby automation inside the running SketchUp session.

## Blender
- Read and query scene data; export the scene.
- **Asset workflow** — search and import assets into the current file.
- Governed Python automation inside the running Blender session.

## QGIS
- Read and query project layers and features.
- **Site context export** — turn geospatial data into context for design and simulation.
- Governed Python automation inside the running QGIS session.

## Unreal Engine (since 27.29; tested with 5.8)
- An Archi Automate engine plug-in that runs inside the Unreal Editor through Epic's Python Editor Script Plugin. Editor only: it adds nothing to packaged projects.
- **Read the open level** — sub-levels, selection, viewport camera, play-in-editor state, and actors with their class, transform, bounds, tags, folder, components, meshes and materials; list the project's assets; search the editor's scripting API so the code is right.
- **Read-only Python probes**, and **write tasks** that run as one editor transaction: one Ctrl+Z takes a task back, and a task that fails part-way is rolled back. A preview runs the task, reports and reverts it.
- **Export the level** as a glTF scene; **import** `.glb`, `.gltf`, `.fbx`, `.obj` and Datasmith files, including the scenes Archi Automate exports from Revit, Rhino, Blender and IFC. Since 27.30, scenes from Revit, IFC, Rhino and Forma import standing up.
- **Limits.** "Never delete elements" does not apply in Unreal Engine; use Read only or Preview changes to keep changes out. Imports cannot be previewed or undone. The AI does not save, open or switch levels; you save. Changes are refused while Play In Editor runs.

Unreal and Unreal Engine are trademarks or registered trademarks of Epic Games, Inc. in the United States of America and elsewhere. Archi Automate is independent and is not affiliated with or endorsed by Epic Games.

## FEM-Design 23 / 24 / 25 (preview, since 27.48; no feature limits since 27.50)
Your assistant can use everything FEM-Design's API offers, on a copy: your own file is never opened or changed. What FEM-Design or its API refuses comes back in FEM-Design's own words, and results are preliminary: a qualified engineer checks them.

- **Model.** Build or change a structural model in C# on a copy, or open a copy of a `.str` / `.struxml` file. A change can use FEM-Design's whole API, including the open session. Every bar FEM-Design drops is named, and each change starts from FEM-Design's own section and material libraries (since 27.49).
- **Every analysis** (since 27.50): static, load cases, load combinations and second order; stability (buckling) and imperfections; eigenfrequencies; construction stages; seismic, ground acceleration, excitation force, periodic excitation and footfall; bedding (FEM-Design 24 and 25; the API of FEM-Design 23 has none); max of load groups. Every option the API has can be set, and the reply lists what was sent. A run that calculated nothing is reported as failed.
- **Every design module** (since 27.50): steel, timber and concrete, with FEM-Design's own options (check only or automatic design, by load combination or load group, design groups). Each module keeps its own results, the reply counts the checked bars and names the sections of the bars it skipped, and FEM-Design's own design warnings are listed with the bars they name. Masonry and composite design are not offered: the API has no command for them.
- **Every result table** the API can list (since 27.50): bar, shell and support results, stresses, equilibrium, buckling and vibration shapes, critical parameters, utilisation tables, section properties and quantity estimations (`femdesign_list_result_tables` shows what your version has), plus FEM-Design's own pictures and scene export to the viewer.
- **Save the model** (since 27.50): `femdesign_save_model` writes a `.str` (with results and its `.strFEM` file) or a `.struxml` (model, no results) into a folder you name. The open model stays as it is.
- **Large models** (since 27.50): there is no fixed time limit; a job runs as long as FEM-Design keeps working and stops only after 10 minutes with no sign of work.
- **Your guardrail decides.** Read only and Preview changes refuse changes, analysis and design; Allow changes allows them, and Code Safety checks them if you turned it on.

## openBIM / IFC (no CAD app required)
**IFC**
- Open a single model or **federate** several discipline models into one session.
- Read, query, and author the model in memory across IFC2x3 / IFC4 / IFC4x1 / IFC4x3 (schema auto-detected); save to disk.
- Render a **visual snapshot** (PNG the AI can see).
- Export **COBie** (`.xlsx`, FM handover) and **glTF** (`.glb`).

**IDS (buildingSMART Information Delivery Specification)**
- Validate a model against an IDS — pass/fail per requirement.
- Schema / EXPRESS **health check**.
- Search the **buildingSMART Data Dictionary (bSDD)** for authoritative codes.
- **Author new IDS** from a plain-language specification.

**BCF (BIM Collaboration Format)**
- Read and author `.bcfzip` coordination issues (topics, statuses, assignees, comments, referenced elements, embedded snapshot + camera).
- Turn IDS failures or clashes into a coordination issue set — with pictures — in a single step.

**Analysis & sustainability**
- **Clash detection** — geometric, federation-aware.
- **Quantity take-off** — since 27.59 also room areas and volumes from IFC spaces, per storey and for the building.
- **Classification authoring** — Uniclass / OmniClass / bSDD.
- **Embodied-carbon estimation** — EN 15978 / EN 15804 (A1–A3, optional whole-life), with open EPD data; Finnish, Swedish and Norwegian sources since 27.57, with module D reported separately from the total.

## Autodesk Forma (cloud — nothing to install)
The first **cloud host**: there is no add-in, no local application and no host licence on your machine. You sign in to Autodesk from your own browser and register the Forma project you want to work with.

**Read**
- List a project's **proposals** (design alternatives) and read the full element hierarchy.
- Pull the complete site context Forma has already assembled — **terrain, surrounding buildings, roads, property boundaries** — including its geo-reference.
- Export the whole site to the portable **Scene Contract**, so real, geolocated context flows into your desktop tools and the simulation stack.

**Author**
- Create a new **proposal** as a design alternative.
- Contribute **massing geometry** — from a footprint polygon plus a height, or from an existing `.glb` produced anywhere — and place it in the proposal so it is visible to the whole team.
- Placement is **terrain-aware**: give a plan position and the volume is set on the real ground level rather than at elevation zero.
- Describe buildings by **floors** as well as height.
- Remove geometry that Archi Automate contributed.

**Analyse**
- Trigger **Forma's own sun analysis** for the buildings in a proposal and read the result. Site coordinates and the analysed buildings are derived from the project itself.

**Access** — a Forma/Autodesk account administrator authorizes Archi Automate for the account once; after that, each user simply signs in. A cloud connector can only reach what that signed-in user is already permitted to see.

## Autodesk Construction Cloud / BIM 360 (cloud — nothing to install)
The second **cloud host**, and like Forma it needs no add-in, no local application and no host licence. You sign in to Autodesk from your own browser, and the connector reaches exactly what your account already sees — including hubs in different data regions at the same time.

**Read**
- List **hubs and projects across regions** (US and EMEA), walk **folder trees**, and read item and version detail.
- **Download** files, with the integrity of every retrieved version verified.
- Read **folder permissions** and **project membership**.

**Author**
- **Upload** files, large ones included, and create folders, items and new versions.
- Create **projects**, with their initial members set up.

**Move a project between hubs or regions**
New in 27.20, and proven end to end: copy a complete project — folder tree and files — from one hub to another, including **BIM 360 → ACC** and **US → EMEA**, with every file verified as it lands.

- **Revit cloud models travel too.** A cloud model is an identity minted by Revit's cloud-worksharing service, not a file that can be copied — copy the bytes and Revit will not see a cloud model at all. Archi Automate routes them through the Revit bridge instead: download the published model, open it locally, and republish it into the target project. Autodesk offers no service that does this.
- **What does not travel**, stated up front: the latest version of each file is copied, not its version history, so keep the source project as the custodian of that history; issues, markups and permissions stay behind; and RVT links need a relink pass afterwards.
- Republishing a cloud model needs an interactive, signed-in Revit session with the matching Autodesk entitlement — an Autodesk platform requirement, not ours. Unattended cloud publishing is not available to any third party.
- The move runs as a guided, supported workflow rather than a one-click action in the Hub.

**Access** — an account administrator authorizes Archi Automate on the Autodesk account once, and separately for each account or region the team works in, since those are separate accounts. Until that is done the hub simply does not appear in listings; Archi Automate reports it as *needs provisioning* rather than leaving you to guess. The Hub shows exactly what to send the administrator.

## AI image generation (new in 27.26)
Turn what the Archi Automate viewer is showing into a presentation image with a cloud AI model, from
inside your agent — with a price before you spend and a provenance record after.

**Rendered from your model, not from a description**
- The local viewer supplies the input: a **beauty** capture, a **linear depth** pass, a **hidden-line**
  pass and a **selection mask**, from the exact camera you chose.
- Depth and line art are what keep the geometry: the model restyles materials, light, sky and context
  without redesigning the building.

**Five ways to work**
| Mode | You give | You get |
|---|---|---|
| Text to image | a prompt | A fresh image — mood boards, material studies, context. |
| Reference | a viewer capture or any image | Your composition kept; materials, light and mood restyled. |
| Structure | a depth or line-art control image | Geometry hard-locked to the control. |
| Inpaint | a mask | Only the masked area regenerated; the rest untouched. |
| Upscale | an existing image | The same image, 2x or 4x larger. |

**Nano Banana 3 and 8K (since 27.54)**
- Google's **Nano Banana 3** (`google/gemini-nano-banana-3`) in `render_view`, `render_mask` and
  `render_estimate`. It is opt-in: the default render model stays OpenAI GPT Image 2.5 Sunburst.
- An **8K** size tier (10880 × 6120 at 16:9), about $0.35 an image; 8K comes back as a JPEG, not a PNG.
  4K costs about $0.12.
- **Real masks**: the mask is sent as a mask, not as a written instruction; measured, the area outside
  it changes by 0.2–0.5 levels on average. Google refuses masked edits above 2K: edit at 2K, then enlarge.
- **Transparent backgrounds** (`background: "transparent"`, a PNG with its alpha channel), and a 512 px
  preview for 4K and 8K results too large to decode, so the assistant can see what it made.
- `render_raw_schema` answers for Google's Interactions API, with Nano Banana 3 recipes (layers, text,
  upscale task, 8K). The upscale task (2K to 8K) is reached through `render_raw_call`, not yet
  `render_upscale`.
- A company policy saved with `maxImageSize "4K"` allows 8K; 2K, 1K and 512 stay real limits, and the
  monthly budget is the cost guard. An image Google billed for but that could not be read is still
  recorded against the monthly budget.
- The Topaz upscale estimate is a flat $0.08; above 24 MP output fal bills more (an 8K Topaz upscale
  was metered at $2.56), and the ledger records the metered price.

**Providers — your account, your keys**
- **Google** (Gemini image models), **OpenAI**, **Black Forest Labs** (FLUX) and **fal.ai** (ControlNet,
  upscalers, segmentation-based masks, preprocessors).
- Keys are entered in the Hub's **Services** view, stored **encrypted for your Windows user account**,
  never echoed back to the assistant, and scrubbed from every message and provenance file. An
  environment variable can override them on shared or CI machines. Policy can forbid key entry through
  the tools entirely, so no model ever sees a key.

**Cost is known before it is spent**
- A **free estimate** for any model, size and count — no key required.
- An optional **monthly budget**, checked before the request leaves your machine and recorded only
  after images exist, so a provider outage costs nothing.
- A local, append-only **spend ledger**; your provider's dashboard remains the authoritative invoice.

**Every image is traceable**
- Each render writes the full-size PNG, a thumbnail (the only image the assistant receives — full-size
  images stay on disk), the originating viewer capture, and a **provenance sidecar** recording the
  source image and its **SHA-256**, camera, lane, provider, model, the prompt **as sent**, size, seed,
  cost and how it was measured, watermark kind, elapsed time and product version.
- Chained edits are counted on disk and warned about, because repeated round-trips degrade an image.

**Built to outlive the release**
- The model catalogue is a **data file you can edit and reload** — prices and new model ids without a
  new build.
- Unrecognised sizes, aspect ratios and options are **passed through with a warning** rather than
  refused: the provider is the authority, not our table.
- A **raw passthrough** calls any endpoint a supported provider offers, including models that did not
  exist when your version shipped.

**Confidential projects**
- One switch sends every provider's no-store option and **refuses any model whose provider trains on
  customer inputs** — the one place in this feature that blocks rather than warns, because training
  cannot be undone afterwards.
- Outputs carry the provider's watermark (Google **SynthID**, OpenAI **C2PA**). Disclose AI-assisted
  imagery where a client or competition requires it.

## Simulation & visualization (cross-host)
- **Scene Contract** — IFC, Revit, Rhino and Forma export the same portable scene, so everything downstream behaves identically regardless of source tool.
- **Local 3D viewer** — the AI launches and drives it (layers, time, colormap, camera, selection) and captures a PNG to "see" the result. Fully local.
- **Study views (since 27.56)** — results open as studies: a thermal section or a 3D detail cut at a movable plane, maps with the outlines of the surrounding buildings, and an acoustics room plan with an octave chart. `viewer_capture` saves them as SVG and PNG figures, each with a figure record (results file and hash, method, assumptions, validation status).
- **Thermal bridges (since 27.56)** — `sim_envelope` computes ψ, χ and f_Rsi for 2D sections and 3D details of a construction detail, fast or refined. It follows the ISO 10211 method; every result says "ISO 10211 Annex C validation not run".
- **Option differences (since 27.57)** — run a whole-building facade study for two options and the viewer shows B − A as a map and on the model; changes too small to be meaningful show as "No change".
- **Surface water and rainwater tanks (since 27.57)** — `sim_water` screens where the water of a heavy rain collects and how deep it gets, and compares tank sizes. A screening estimate, not a flood risk assessment.
- **Heating loads per room (since 27.58)** — `sim_heating_load` gives W and W/m² per room, set out the way EN 12831-1 sets it out, with ψ and χ from envelope results; coefficients from published secondary sources, not checked against the standard text.
- **Natural ventilation (since 27.58)** — `sim_airflow`, steady or hourly from a weather file: the flow through each opening, the air changes in each room and whether the balance closes. The standard check is not run.
- **PV array layout (since 27.58)** — `pv.array` on `sim_facade` lays out modules on roofs and facades, with rows spaced for winter noon, exclusions kept clear and the shading loss counted. Since 27.60 the yield includes reflection at the module glass and the lower efficiency in weak light; before, it read about 4 to 8 % high.
- **Electric lighting (since 27.58)** — `sim_lighting`: a lux grid, the maintained average Em, the minimum and U0 against your target, with luminaires from IES files; borderline verdicts are marked.
- **Road and railway noise (since 27.59; railways since 27.62)** — `sim_noise`: noise maps on the site, levels at the facades, and the sound insulation of a facade against an indoor target. Road emission values checked against the published EU directive table; the other coefficients come from published secondary sources, not checked against the standard text. Since 27.62 also railway tracks, alone or with roads (the published EU rail method): road, rail and combined levels per facade point, with and without a screen. You give the trains per track and period. Level ground; no railway reference case has been run.
- **U-values and moisture (since 27.60)** — `sim_envelope` compares up to 12 build-ups (walls, roofs, floors on the ground, windows) with your limit, gives the insulation thickness needed, and shows condensation, drying and mould risk from monthly conditions. Withheld when metal crosses the insulation; basements are not covered.
- **Sound insulation between rooms (since 27.60)** — `sim_acoustics` gives the sound insulation through the separating wall or floor and around it through the connected walls, ranks your options against your target, and names the path that lets most of the sound through.
- **Glare from lamps (since 27.60)** — `sim_lighting` gives the glare rating (UGR) per place and viewing direction, its range and the worst place. Withheld where the method does not apply.
- **Sun and shade in open spaces (since 27.60)** — the ground grid of `sim_facade` gives the share of a courtyard, playground or square with at least the hours of sun, or of shade, you ask for. Clouds are not counted.
- **Wind from all directions in the Claude desktop app (since 27.60)** — `sim_wind` gives comfort classes from all directions there too; a stopped run continues from the finished directions. Keep the app open until the run is done.
- **Flooded area (since 27.60)** — `sim_water` also gives the largest area under at least 10 cm and under at least 30 cm of water. Depth only, not speed.
- **Room air (since 27.61)** — `sim_room_air` compares up to four positions of air grilles in a rectangular room without heating or cooling: the age of the air and the fastest air where people sit. Not draught or comfort.
- **River and sea floods, water paths and measures (since 27.61)** — `sim_water` takes a water level you give, shows where water runs and which hollows fill, and compares with and without basins, walls, gullies, pipes and culverts. It does not say how likely a flood is.
- **A hot day outdoors (since 27.61)** — `sim_outdoor_comfort` with `hot_day` compares radiant heat on a person and ground temperature for two designs; trees give shade, not cooler air.
- **Trees in the sun study (since 27.61)** — tree crowns dim the sun, with leaves or bare.
- **Energy, green factor, views, glass, movement, escape, rights of light (since 27.61)** — `sim_energy` (from the heating and cooling needs you type), `sim_green_factor` (Norway), `sim_views`, `sim_glazing`, `sim_thermal_movement`, `sim_escape` (against your limits, not an approval) and `sim_rights_of_light` (England and Wales, to be confirmed by a surveyor); echo time with furniture and people in `sim_acoustics`.
- **Ground heights and hazard maps (since 27.61)** — `sim_site_terrain` (Norway, Switzerland, the Netherlands, England) and `sim_site_hazards` (Norway) ask once per project before the location is sent.
- **Room temperatures with shade (since 27.61)** — `sim_facade` comfort, after two questions about cooling and open windows.
- **Country rules (since 27.62)** — `sim_country_profile` compares a finished sun, daylight, traffic noise or flood study with one rule you choose in Norway, Sweden, Denmark, Germany or Switzerland, with the rule's official page and the date it was read. 39 rules; 5 are blocked until a person checks the source. You choose the rule; the authority decides.
- **Early fire questions (since 27.62)** — `sim_fire_check` measures exit widths, spacing between facades, windows and the plot line, fire rating text and compartment areas, and hose and ladder access, against limits you give. Scene exports carry no fire ratings yet; you supply them. Not a fire concept and not an approval.
- **Solar-access (sun) study** — offline, no network; hours of direct sun per element over a date/time window, computed from the model's own geometry.
- **Site context** — geocode an address and pull surrounding building footprints from public open data into a context massing.
- **AR export** — export to **USDZ** (Apple AR Quick Look) and glTF.

---

## Compatibility
- **AI clients:** any MCP-capable client. One-click for Claude (Desktop & Code), OpenAI Codex, Cursor, VS Code (Copilot agent), Windsurf, Antigravity, Gemini CLI, Cline; steps to set up JetBrains AI Assistant by hand.
- **Recommended models** for reliable AI-composed automation: Claude Opus-class High or better; GPT-5.5 High or better.
- **Mac:** Archi Automate for Mac 27.7, for Apple silicon Macs with macOS 15 or later: Rhino 8 (8.17 or later) and 9 with part of the Grasshopper tools, Archicad 27 to 30, Vectorworks 2026 and 2027 (no saving or exporting files) and Blender 4.2 or later, with Claude Desktop and Claude Code. Tested on a Mac: Rhino 9, Archicad 30 and Vectorworks 2027. Simulations on the Mac since 27.6: thermal bridges, reverberation time, weather and climate, and outdoor comfort at one point. A licence seat works on a PC or a Mac, from the same pool.
- **AI app:** when setup finds none on Windows, it offers Claude (recommended), ChatGPT or Mistral Vibe and installs your choice after Archi Automate (since 27.53). In ChatGPT, 78 read-only tools run without an approval block, and changes still ask (since 27.53).
- **Platform:** Windows and Mac. The cloud connectors — Forma and Construction Cloud / BIM 360 — need only an internet connection and an Autodesk account.

See https://goto.archi/ai-for-aec for the full overview and a 14-day free trial.
