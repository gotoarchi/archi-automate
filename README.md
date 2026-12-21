# Archi Automate — AI for AEC

**One AI connection for Revit, Archicad, Rhino, AutoCAD, Vectorworks, SketchUp, Blender, QGIS, Unreal Engine, FEM-Design, openBIM/IFC, Tekla Structures through the Dynamic Bridge — and Autodesk Forma and Construction Cloud in the cloud. FEM-Design (StruSoft) as a preview: your assistant builds or changes a structural model, runs every analysis and design check FEM-Design's API offers, and reads every result table. New in 27.62: compare a study with a country's rule, early fire questions, and railway noise, on Windows.**

Archi Automate is a commercial **MCP (Model Context Protocol) server** that connects AI assistants — the Claude (Anthropic), GPT/Codex (OpenAI), and Gemini (Google) families — to your **live AEC models**. Query, analyze, validate, and automate with natural language, across multiple design tools at once, from the AI client you already use.

> **AI for AEC, not just one CAD tool.** A single MCP connection reaches every supported host, so one conversation can read context in one tool and act in another — including a cloud project with nothing installed at all.

🔗 **Examples:** https://archiautomate.com · **Product:** https://goto.archi/ai-for-aec · **User guide:** https://goto.archi/archi-automate-user-guide

[![Website](https://img.shields.io/badge/website-goto.archi-0f62fe)](https://goto.archi/ai-for-aec)
[![Examples](https://img.shields.io/badge/examples-archiautomate.com-3346B8)](https://archiautomate.com/)
[![MCP](https://img.shields.io/badge/protocol-MCP-5b9bff)](https://modelcontextprotocol.io)
[![Trial](https://img.shields.io/badge/trial-14--day%20free-2e7d32)](https://goto.archi/ai-for-aec)
[![Version](https://img.shields.io/badge/version-27.62-4d4d4d)](https://goto.archi/ai-for-aec)

**Platforms:** Windows and Mac. The cloud connectors (Forma, Construction Cloud / BIM 360) need no installed app.

**Mac:** Archi Automate for Mac 27.7 connects Claude Desktop and Claude Code to Rhino, Archicad, Vectorworks and Blender, on Macs with Apple silicon and macOS 15 or later. A licence seat works on a PC or a Mac, from the same pool. The Hub opened by the installer first offers an AI app (Claude recommended; Get Claude puts Archi Automate in its settings before Claude first opens), then sets up your design programs. Download: https://goto.archi/downloads

---

## See it working

Real examples made with Archi Automate, each with the prompt and the tools behind it, on **[archiautomate.com](https://archiautomate.com/)**.

<p>
<a href="https://archiautomate.com/renders/grundtvigs-church-west-front/"><img src="docs/media/showcase/grundtvigs-church-west-front.jpg" width="32%" alt="Grundtvig's Church, West Front: an AI-generated render from a Revit view"></a>
<a href="https://archiautomate.com/simulations/trafalgar-square-sun-hours/"><img src="docs/media/showcase/trafalgar-square-sun-hours.jpg" width="32%" alt="Trafalgar Square: hours of direct sun on 21 June, computed by Archi Automate and recorded in the Archi Automate viewer"></a>
<a href="https://archiautomate.com/models/farnsworth-house-anatomi/"><img src="docs/media/showcase/farnsworth-house.jpg" width="32%" alt="Farnsworth House, modelled in Revit through Archi Automate"></a>
</p>

**Render**: [Grundtvig's Church, West Front](https://archiautomate.com/renders/grundtvigs-church-west-front/) (AI-generated) · **Sun study**: [Trafalgar Square, sun hours on 21 June](https://archiautomate.com/simulations/trafalgar-square-sun-hours/) · **Model**: [Farnsworth House in Revit](https://archiautomate.com/models/farnsworth-house-anatomi/) · **[Prompts](https://archiautomate.com/prompts/)** to copy and adapt.

### Examples by program and skill

Each example has the prompt, the tools used, the result and its limits on its page. The full index, with one line per example, is in **[EXAMPLES.md](EXAMPLES.md)**.

| Program | What the examples cover | Start here |
|---|---|---|
| **Revit** | a model built from survey sheets; AI renders and rendered drawings from a Revit view; facade sun, daylight and glare studies | [Farnsworth House modelled in Revit](https://archiautomate.com/models/farnsworth-house-anatomi/) · [Revit view to AI render](https://archiautomate.com/workflows/revit-view-to-ai-render/) · [all Revit examples](https://archiautomate.com/workflows/programs/revit/) |
| **Rhino and Grasshopper** | a Grasshopper definition from a Rhino form; a site modelled from open elevation data; a timber frame searched inside a wall | [Grasshopper definition from a Rhino model](https://archiautomate.com/workflows/grasshopper-definition-from-a-rhino-model/) · [all Rhino examples](https://archiautomate.com/workflows/programs/rhino/) |
| **IFC / openBIM** | IDS, BCF, clash, bSDD, COBie, quantities, embodied carbon, AR | [IDS from a sentence](https://archiautomate.com/workflows/ids-from-a-sentence/) · [Clash register](https://archiautomate.com/workflows/clash-register/) · [all IFC examples](https://archiautomate.com/workflows/programs/ifc/) |
| **Open site data** | sun hours and wind on city squares, from OpenStreetMap context | [Sun hours on Trafalgar Square](https://archiautomate.com/simulations/trafalgar-square-sun-hours/) · [Wind speed-up on Trafalgar Square](https://archiautomate.com/simulations/trafalgar-square-wind-speedup/) |

| Skill | Examples |
|---|---|
| **Modelling** | [Modelled from survey drawings](https://archiautomate.com/workflows/modelled-from-survey-drawings/) · [Landscape from open elevation data](https://archiautomate.com/workflows/landscape-from-open-elevation-data/) |
| **Rendering** | [Zurich office, Golden hour](https://archiautomate.com/renders/zurich-office-golden-hour/) · [Farnsworth House, White Hush](https://archiautomate.com/renders/farnsworth-white-hush/) · [all renders](https://archiautomate.com/renders/) |
| **Drawings** | [Grundtvig's Church, Rendered sections](https://archiautomate.com/drawings/grundtvigs-church-rendered-sections/) · [Rendered elevations](https://archiautomate.com/drawings/grundtvigs-church-rendered-elevations/) |
| **Simulation** | [Sun hours on a city square](https://archiautomate.com/workflows/sun-hours-on-a-city-square/) · [Pedestrian wind screening](https://archiautomate.com/workflows/pedestrian-wind-screening/) · [all simulations](https://archiautomate.com/simulations/) |
| **Checks and data** | [Revit to IFC, checked with IDS](https://archiautomate.com/workflows/revit-to-ifc-checked-with-ids/) · [Carbon per m²](https://archiautomate.com/workflows/carbon-per-m2/) · [COBie handover](https://archiautomate.com/workflows/cobie-handover/) |

Renders are AI-generated and labelled as such on their pages. Studies marked "in development" are early-stage. Examples for Archicad, AutoCAD, Vectorworks, SketchUp, QGIS, Unreal Engine, Forma and Construction Cloud are not published yet.

---

## What's new in 27.62

Compare a study with a country's rule, measure early fire questions, and add trains to the noise map. Ask in your own words, and give your own limit or target: the result is compared with it.

- **Country rules for your studies (`sim_country_profile`).** *"Do these rooms reach the 2.0 % daylight factor in the Norwegian guidance?"* Compare a finished sun, daylight, traffic noise or flood study with one rule of Norway, Sweden, Denmark, Germany or Switzerland. Each rule names its official page and the date it was read. Of 39 rules, 34 were read at the official source; 5 stay blocked until a person checks the source (the Oslo sun norm, sun in Swedish dwellings, the Bern window rule, Swiss road and rail noise). You choose the rule; the authority decides.
- **Early fire questions (`sim_fire_check`).** *"Use 10 mm per person. Is the stair wide enough for 140 people upstairs?"* Exit widths, distances between facades and windows, fire data in the model, and hose and ladder access, against limits you give. Scene exports carry no fire ratings yet, so you supply them. Every result starts by saying it is an early design estimate, not a fire concept and not an approval.
- **Railway noise (`sim_noise`).** *"Two tracks with 120 passenger and 30 freight trains a day: does a 3 m screen help the house?"* Road, rail and both together on each facade, by day, evening and night. You give the trains for each track and period. Level ground; viaducts, embankments and reflections from trains are not included. Road noise is unchanged.
- **Viewer:** fire check results are shown on the plain map.

Not in 27.62: the peak cooling load per room, and the yearly heating and cooling needs from the room study (type them in `sim_energy`).

These simulations are estimates for early design decisions. Reference checks are marked not run unless the result says otherwise. Read the limits and the withheld values in each result. 27.62 is for Windows; the Mac version is separate.

## What's new in 27.61

See how air moves in a room, where flood water goes, and how hot a square gets, before you build. Ask in your own words, and give your own limit or target: the result is compared with it.

- **How air moves in a room (`sim_room_air`).** *"Should we move the supply grille 1.2 m to the side?"* Compare up to four positions of air grilles: how old the air is where people sit, and the fastest air there. Only rectangular rooms, without heating or cooling. It does not predict draught or comfort. It needs OpenFOAM, like the wind study.
- **River and sea floods (`sim_water`).** *"Does the river at 1.6 m reach the shop door?"* Give a water level and its source, also one that changes over time. Archi does not say how likely a flood is; this is not a flood risk assessment.
- **Water paths, basins, walls, gullies and pipes (`sim_water`).** *"Does a small basin keep water from my door?"* Where rain water runs and which hollows fill, and the same rain or flood with and without a basin, ditch, wall, raised ground, gully, pipe or culvert. A full engine handles fast water, such as a broken flood wall. Differences up to 10 mm are too close to call.
- **A hot day outdoors (`sim_outdoor_comfort`, `hot_day`).** *"Do eight street trees help this square?"* Radiant heat on a person and ground temperature, for two designs. Trees, grass and water give shade but do not cool the air in this study.
- **Trees in the sun study (`sim_sun`).** Tree crowns now dim the sun, with leaves or bare.
- **More studies:** yearly energy and CO2 from the heating and cooling needs you type (`sim_energy`); the Norwegian blue-green factor (`sim_green_factor`); protected views (`sim_views`); echo time with furniture and people (`sim_acoustics`); glass panes from the maker's data (`sim_glazing`); movement from heat and cold and joint widths (`sim_thermal_movement`); escape distances and exit widths against your limits, not an approval (`sim_escape`); rights of light in England and Wales, to be confirmed by a surveyor (`sim_rights_of_light`).
- **Ground heights and hazard maps (`sim_site_terrain`, `sim_site_hazards`).** Public ground heights in Norway, Switzerland, the Netherlands and England, and hazard maps in Norway. "Not mapped" does not mean "no hazard". Both ask once per project before they send the site's location to a public map service; the model and the project name are not sent.
- **Room temperatures with shade (`sim_facade`, comfort).** How warm rooms get in summer, with shade from the building and its neighbours, after two questions: are the rooms cooled, and do windows open at night and at weekends? With cooling, only the sun that enters is shown.
- **Fixed, run these studies again:** noise on the quiet side of buildings no longer depends on how the same building is drawn; glare ratings work for ordinary ceiling lights; a raised slab no longer blocks the rain below it. The yearly outdoor comfort map cannot compare ground materials and now says so: use the hot day study.

Not in 27.61: comparison of kitchen exhaust outlets (its checks are not finished, so the request is refused), and hazard maps outside Norway.

These simulations are estimates for early design decisions. Reference checks are marked not run unless the result says otherwise. Read the limits and the withheld values in each result. 27.61 is for Windows; the Mac version is not changed.

## What's new in 27.60

Ask in your own words, and give your own limit or target: the result is compared with it.

- **U-values and moisture in a wall, roof, floor or window (`sim_envelope`).** *"Does this wall reach 0.25, and how thick must the insulation be if not?"* Compare up to 12 build-ups. Each gets its U-value against your limit and the insulation thickness in whole millimetres. Timber studs and battens are included; when your limit lies between the lowest and highest possible value, the result says "too close to call". With monthly inside and outside conditions, it also shows whether water condenses inside the build-up, whether it dries out again, and the risk of mould on the inner surface. The U-value is withheld when metal crosses the insulation. Insulation at the edge of a floor slab is not counted yet, and basements are not covered.
- **Sound insulation between rooms (`sim_acoustics`).** *"Which of these three party walls reaches 55 dB, and which path lets most of the sound through?"* Sound is followed through the wall or floor itself and around it through the connected walls, and your options are ranked. If not all the connected walls are given, the value is an upper limit and is not judged.
- **Glare from lamps (`sim_lighting`).** *"What is the glare rating at each desk, and where is it worst?"* The glare rating (UGR) for each viewing direction, its range and the worst place. It is withheld, with the reason, where the method does not apply, for example for lamps that shine mainly upwards.
- **Sun and shade in an open space (`sim_facade`, ground grid).** *"How much of this courtyard has two hours of sun on 21 March?"* The share of a courtyard, playground or square that gets at least the hours of sun, or of shade, you ask for. Ground inside buildings is left out. Clouds are not counted.
- **Full wind studies from the Claude desktop app (`sim_wind`).** Comfort classes from all directions, with the expected time before the run starts. Keep the app open until the run is done; if it is stopped, a new run with the same inputs continues from the finished directions. Safety classes need a long weather record: with a typical-year file they are withheld.
- **Flooded area in a cloudburst (`sim_water`).** The largest area under at least 10 cm and under at least 30 cm of water. These areas count the depth only, not the speed of the water.
- **Archicad in other languages.** The installer now puts the add-on into the add-ons folder your Archicad really uses, such as `Extensions` in the French version. If your Archicad is not in English and the add-on is missing, run the 27.60 installer. Mac 27.7 has the same fix. Not yet tried in a real French Archicad.
- **Also fixed:** the PV yield now includes reflection at the module glass and the lower efficiency in weak light; the uniformity in electric lighting could read too low in rooms lit mostly by reflected light; the status of a run stopped from outside no longer reads as if it were still working.

Room temperatures and overheating hours were withheld in 27.60 (shown since 27.61, with shade).

These simulations are estimates for early design decisions. They follow published methods; their standard checks are marked not run unless the result says otherwise. Read the limits and the withheld values in each result. 27.60 is for Windows.

**Archi Automate for Mac 27.6 and 27.7.** Mac 27.6 runs a first set of simulations on the Mac: thermal bridges, reverberation time of a room, weather and climate, and outdoor comfort at one point. The results open in your browser. Mac 27.7 adds the Archicad fix above.

## What's new in 27.59

- **Road noise (`sim_noise`).** Noise maps on the site and levels at the facades, and a check of the sound insulation of a facade against an indoor target. The road emission values for light, medium and heavy vehicles were checked against the published EU directive table, and all of them match; two-wheelers are not modelled. Sound absorption in air, screening and the weather correction come from published secondary sources; they have not been checked against the standard text, and every result says so.
- **Room areas and volumes from IFC spaces (`ifc_quantities`).** `IfcSpace` is now accepted: each space gets its declared floor area and volume, its volume measured from its geometry, and totals per storey and for the building. A site, building, storey or zone is refused with a message that says what to ask for instead.
- **Long simulations from the Claude desktop app.** Hourly ventilation, cloudburst, envelope, noise and large acoustics runs now run when you use Archi Automate from the Claude desktop app. Keep the app open until a run is done: closing it can stop the run, and the reply says so. Full wind studies run there since 27.60.
- **PV yield label.** In 27.59 the annual yield and performance ratio of the PV array read about 4 to 8 % high, and every result said so. Corrected in 27.60.
- **Also fixed:** heating loads use a thermal bridge value when the envelope study withheld only the surface temperature factor; the printed evidence shows each run's main result, labels, limits and withheld values; a missing wind speed no longer stops a PV study; a wrong PV or ground grid option in `sim_facade` is refused by name; room-acoustics results whose sampling error may be larger than it looks are marked.

These simulations follow published methods; their standard checks are marked not run unless the result says otherwise. Read the limits and the withheld values in each result. 27.59 is for Windows.

## What's new in 27.58

- **Heating loads per room (`sim_heating_load`).** The design heat load of each room in W and W/m², set out the way EN 12831-1 sets it out: heat lost through each element and thermal bridge, heat lost to ventilation and air leakage, and an optional heat-up allowance, with the building total. The thermal bridge values (ψ and χ) can come from your envelope study results. No national annex value is assumed: you give the design temperatures and the other inputs, each with its source. The coefficients come from published secondary sources; they have not been checked against the standard text, and every result says so.
- **Natural ventilation (`sim_airflow`).** Do these openings ventilate the rooms enough, and which way does the air go? The rooms are modelled as a pressure network; windows and doors carry air both ways, and cracks, ducts and stacks are included. Steady mode (one wind and temperature condition) runs at once; hourly mode (a period from a weather file) runs as a background job. You get the flow through each opening, the air changes in each room and whether the air balance closes. The standard check is not run.
- **PV array layout (`pv.array` on `sim_facade`).** Places real modules on roofs and facades and works out what they produce: rows spaced so that one row does not shade the next at winter noon, modules kept clear of exclusions and openings, and the cost of shading counted. If the winter sun runs along the roof, a row's shadow never ends; the layout is then refused with a clear message, so give the row spacing yourself.
- **Electric lighting (`sim_lighting`).** A lux grid on the work plane, the maintained average Em, the minimum and the uniformity U0, each checked against the target you give, with luminaires from their photometric (IES) files and the room's reflected light included. A verdict within the known accuracy limit of the calculation is marked borderline, with a warning; the lux values are not changed.
- **Openings inside an envelope study.** An envelope study can hold voids, such as an opening in a wall or a cavity, each with its own environment, and a new guard checks the f_Rsi temperature factor on the inside surface.
- **Room acoustics (`sim_acoustics`, method `geometric`)**, a first study: EDT, T20 and T30 per octave band, C50, C80 and D50, and the paths of possible echoes; STI and bands without enough data are withheld.

These simulations follow published methods; their standard checks are marked not run unless the result says otherwise. Read the limits and the withheld values in each result. 27.58 is for Windows; the Mac version is not changed.

## What's new in 27.57

- **Differences between two options.** Run a whole-building facade study for option A, then for option B with `compareWith` set to A's results: the viewer shows B − A as a map and as colours on the model. Changes too small to be meaningful show as "No change"; points without a match show as no data, never as zero.
- **Water (`sim_water`).** See where the water of a heavy rain collects, how deep it gets and when it arrives, as a map with playback, and compare rainwater tank sizes. Every cloudburst result says it is a screening estimate, not a flood risk assessment.
- **Wind statistics from an EPW weather file** in `wind_climate`, with no account and no internet: comfort classes only, as a weather file has no rare storms.
- **Carbon data for Finland, Sweden and Norway** with `epdSource="auto"` in `ifc_carbon_estimate` (Norway needs your own EPD-Global licence; the Swedish and Norwegian connections are tested with sample data only); the built-in factors stay the default. **Carbon totals can change:** benefits beyond the building's life (module D) are now reported separately from the total, and materials set only on the type now count; run both options again before you compare them.
- Fast mode no longer reports a shading effect on daylight. Scripts that read `sim_climate` replies directly: the `_kh` names are gone (read `_k_h`), and `weeks` is now an object.

The 27.57 changes are covered by automated tests; not yet checked on a live project.

## What's new in 27.56

- **Thermal bridges (`sim_envelope`).** Describe a construction detail (its materials and the inside and outside conditions) and get the linear and point thermal transmittances ψ and χ, and the temperature factor f_Rsi at the coldest inside point. For 2D sections and 3D details, fast or refined; a refined run is checked against a coarser one. The solver follows the ISO 10211 method; the Annex C reference cases have not been run yet, and every result says "ISO 10211 Annex C validation not run".
- **Results open as studies in the viewer**, on the view that suits the data: a thermal section (materials, temperature bands, isotherms, the coldest point, ψ and f_Rsi) or a 3D detail cut open at a plane you can move, with optional heat-flow arrows; outdoor comfort (UTCI), water, solar, glare and reflection maps with the outlines of the buildings around them, a north arrow and a scale bar; and for acoustics a room plan coloured by each room's verdict, with an octave chart of the chosen room.
- **Figures from `viewer_capture`.** Study views capture as SVG (with real text) and PNG, up to 4 pages, each with a figure record: the results file and its hash, run, field, unit, range, method, assumptions, credits, validation status and app version.
- **Fixes.** A roof's value is now the mean over all its cells (before, it was understated); reflection runs are much faster on many cores and report progress; compared options share one colour scale; class fields such as daylight bands get a stepped legend. `ifc_job_status` replies are capped at 256 KiB; larger results stay in their files.
- **Run the 27.56 installer** with the host applications closed: the add-ins inside the host applications changed, and the automatic update does not replace them.
- **27.55** made Archicad more patient: a command Archicad has not answered within 30 seconds is reported as possibly still running, not as failed; nothing is sent to a busy Archicad; the connection stays up while Archicad is busy; Teamwork release calls never open a dialog, and a refused edit names who holds the element or says a group is the cause.
- **Archi Automate for Mac 27.5** has the Archicad changes of 27.55, and BCF and PDF import and export accept Mac paths. **Mac 27.4** finds Vectorworks installed in a folder with a language tag (such as Vectorworks 2026 NL), and the Hub's Refresh scans again. The 27.56 changes are for Windows; the Mac version stays 27.5.

Limits: reflection receptors are not drawn in the 3D view (the map shows them); the study panel on screen shows page 1 of a figure record (captures have every page). The study views are covered by automated tests; not yet checked on a live project.

## What's new in 27.54

- **8K renders with Google's Nano Banana 3.** Choose `google/gemini-nano-banana-3` in `render_view`, `render_mask` or `render_estimate`, and a render from your model can come back at 8K (10880 × 6120 at 16:9), as a JPEG, for about $0.35 an image (4K costs about $0.12). Nano Banana 3 is opt-in: the default render model stays OpenAI GPT Image 2.5 Sunburst.
- **Real masks.** Nano Banana 3 receives your mask as a mask, not as a written instruction. Measured: the area outside the mask changes by 0.2–0.5 levels on average.
- **Transparent backgrounds and previews.** `background: "transparent"` returns a PNG with its alpha channel. 4K and 8K results too large to decode get a 512 px preview, so your assistant can see what it made. `render_raw_schema` has Nano Banana 3 recipes (layers, text, upscale task, 8K).
- **A saved 4K policy allows 8K.** A company policy that says `maxImageSize "4K"` now allows 8K; 2K, 1K and 512 stay real limits, and the monthly budget is the cost guard. New policies default to 8K.
- **Archi Automate for Mac 27.3** has the same render code: Nano Banana 3, the 8K tier, real masks and transparent backgrounds. Its scope is unchanged from 27.2.

Limits: Google refuses Nano Banana 3 masked edits above 2K (make the edit at 2K, then enlarge); Nano Banana 3's upscale task is reached through `render_raw_call`, not yet `render_upscale`; the Topaz upscale estimate is low above 24 MP, and the ledger records the metered price.

## What's new in 27.53

- **Setup offers an AI app when it finds none (Windows).** The setup shows Claude, ChatGPT and Mistral Vibe; Claude is chosen by default, and the click on **Install with Claude** is the consent. The Archi Automate installer runs first, then the chosen app's settings are written, then the AI app installs, silently and per user (Claude from winget or Anthropic's own download, checked for Anthropic's signature; ChatGPT from the Microsoft Store; Mistral Vibe opens Mistral's download page). If an app cannot be installed, setup opens the vendor's page instead. The Hub then opens with one step, "Open Claude and sign in", and a first prompt to copy: it asks your assistant to check the connection and name the design apps found on your computer. Set `ARCHI_NO_AI_APP_OFFER=1` to turn the offer off.
- **Claude Desktop in Chat mode, and the Code tab.** Claude Desktop's Chat mode gets the tools from Claude's settings file. The Code tab reads Claude Code's own file, which exists once the Code tab has been opened; the Hub adds Archi Automate to it then, and never re-adds it after you removed it.
- **ChatGPT runs read-only tools without an approval block.** 78 audited read-only tools (sessions, documents, ping, check connection, collect elements, parameters, API search and status reads) are now marked read-only, so ChatGPT no longer asks for approval before listing your Revit sessions. Tools that can change something, or start FEM-Design, are not marked.
- **Archi Automate for Mac 27.2.** The Hub opened by the installer first offers an AI app, then sets up your design programs. **Get Claude** downloads Claude from Anthropic, checks that Anthropic signed it and Apple notarised it, and puts it in Applications, with Archi Automate already in its settings: sign in, and the Hub moves on by itself. ChatGPT and Mistral Vibe are offered too, and **Skip for now** goes straight to your design programs. The programs and versions are those of 27.1. To move from 27.1, download the new installer and open it.

## What's new in 27.52

- **Vectorworks setup on German and other localised editions.** On the German edition of Vectorworks (and others that translate their folder names), setup could say that the Vectorworks user folder could not be found, although it was in use. Setup recognised the folder only by its English `Settings` folder; German Vectorworks calls it `Einstellungen`. Now setup reads the user folder Vectorworks itself records for your Windows account, so it finds it in every language and also when you moved it in Vectorworks' preferences. Without that record, it looks for `Vectorworks Preferences.xml` in the settings folder, whatever it is called. Year folders of Vectorworks versions Archi Automate does not support (for example 2024 or 2025) no longer make setup fail. If your user folder is on a network or removable drive, setup says so.

## What's new in 27.51

- **Archi's automatic updater 1.2.** The updater reads the signed-in user's licence key when it asks whether an update may be installed, so desktop codes and floating licences get the updates their licence allows. The same updater ships with every Archi program.

## What's new in 27.50

- **FEM-Design: everything its API offers.** Your assistant can run every analysis your FEM-Design version offers through its API (static, second order, stability and imperfections, eigenfrequencies, construction stages, seismic and dynamic analyses, footfall, bedding, max of load groups), the steel, timber and concrete design modules with FEM-Design's own options, and read every result table FEM-Design's API can list. `femdesign_list_result_tables` shows what your version offers. A change your assistant makes can use FEM-Design's whole API.
- **No fixed time limit.** Up to 27.49 a step stopped after 2 minutes and an analysis or design after 15 minutes. Now a job runs as long as FEM-Design keeps working, and stops only after 10 minutes without any sign of work, so large models finish. Your assistant can still set a fixed limit.
- **Save the model.** `femdesign_save_model` saves the current model to a `.str` (with results) or `.struxml` file in a folder you name.
- FEM-Design reports its own design warnings in the reply.

## What's new in 27.49

- **FEM-Design names every bar it drops.** FEM-Design can leave out a bar it was given, without a message; up to 27.48 nobody was told, and the analysis gave results only for the bars it kept. Now, after every change to the model and when your assistant opens your own `.struxml` file, Archi Automate compares the bars it wrote with the bars FEM-Design holds, and the reply names each bar FEM-Design dropped. A curved bar is kept only when its section's local y axis is perpendicular to the plane of the arc; the reply lists such bars with the angle, so your assistant can correct them in its next change. `femdesign_get_context` marks each bar as kept or not.
- **Each change starts from FEM-Design's own libraries.** A change that edited a section or a material in FEM-Design's default libraries carried that edit into every later change. Now each change starts from the section and material libraries as FEM-Design ships them, on FEM-Design 23, 24 and 25.

## What's new in 27.48

- **FEM-Design (StruSoft), as a preview.** FEM-Design 23, 24 and 25 (tested on 25.01.001, 24.00.005 and 23.00.007). Your assistant builds or changes a model in C# on a copy (bars, slabs, walls, supports, point, line, surface and moment loads, load cases, combinations and load groups), or opens a copy of a `.str` or `.struxml` file. It runs a linear static analysis of all load cases and combinations and a steel design check, and reads the results with their units: bar internal forces and displacements, nodal displacements and steel utilisation. It shows FEM-Design's own pictures of the model, the deformed shape, moments and utilisation, and exports the scene to the Archi Automate viewer. Tools: `femdesign_*`.
- **Your file stays as it is.** Your own model file is never opened or changed: the work is done on copies. FEM-Design is shown on your desktop while it works; turn off **Show FEM-Design while it works** on its Hub card and it runs out of sight.
- **Example.** A 12 m IPE 400 portal beam fails the steel design check at 232 % (lateral-torsional buckling). Purlins on the top flange alone leave it at 232 %; with fly braces at the first purlin on each side it passes at 53 %.
- **Not in the preview:** eigenfrequency (modal) analysis, concrete and timber design, and shell internal-force tables.
- Corrected third-party licence notices for the FemDesign.Core SDK (MIT).

Results are preliminary: a qualified engineer checks the model, the loads and the results.

➡️ Setup step by step: [user guide](https://goto.archi/archi-automate-user-guide).

## Earlier releases

**27.46** — the Windows installer also installs Archi's automatic updater (if you installed 27.45 or earlier and Archi Automate is your only Archi program, run the 27.46 installer once); changes run again in Vectorworks 2026; Claude Desktop connects through the settings file it reads; calm Hub states.

**27.45** — the Windows setup sets up the design apps and AI assistants it finds, with no click after the install; uninstall removes only the entries Archi Automate added; `archi_check_connection`; Vectorworks 2027; your assistant can take a picture of the view in Archicad, AutoCAD, Blender, QGIS, Rhino, SketchUp, Unreal and Vectorworks.

**27.44** — Vectorworks 2026 (preview) set up by the installer, with no menu click in Vectorworks; one plug-in for Rhino 8 and Rhino 9 (Grasshopper 1 tools work in Rhino 9; Grasshopper 2 is not supported); a Mistral Vibe card; separate Claude and Claude Code cards, with the exact steps after Connect.

**27.43** — option search for facade-bay studies (`sim_option_search`), outdoor comfort as UTCI (`sim_outdoor_comfort`); embodied carbon counts only your building, not the site context.

**27.35 to 27.42** — sun studies in the viewer, a wind quick look and a pedestrian wind comfort study, facade analyses, a citable record on every result, whole-life carbon per option, and Revit document tools: see the version history in the [user guide](https://goto.archi/archi-automate-user-guide).

**27.34** — AutoCAD 2021 to 2024, with their own build of the AutoCAD plug-in (run the installer to get it); a link to buy a license in the message shown when a trial has ended.

**27.33** — Setup starts the 14-day trial (name, email and a 6-digit PIN) or saves your license key; nothing to register when you are already licensed, and updates do not ask again. The full end-user license agreement in setup. Fixed: license checks on computers set to a non-Gregorian calendar.

**27.32** — Archicad: the AI uses Archicad's own functions, the ones Archicad offers to add-ons: **595 of the 606** useful ones in Archicad 30 (93 to 95% in Archicad 27, 28 and 29), for views and layouts, project preferences and tool defaults, documentation, quantities and data, hotlinks, issues and BCF, Teamwork reservations, libraries, new GDL objects and freeform Morph elements. Changes Archicad cannot undo run in a separate step, and the answer says that Undo does not remove them. Guardrails: deletes are allowed unless "Never delete elements" is on (off by default since 27.32; settings saved before 27.32 keep their value; a company policy can only turn it on). Archicad users run the installer once, then restart Archicad: the automatic update cannot replace the add-on inside Archicad.

**27.31** — Archicad: the AI can create, read and change any element, with every setting: 71 element types and about 2,400 settings in Archicad 30, with geometry, doors, windows and objects with their GDL parameters, and materials, surfaces, layers and composites by name.

**27.30** — Unreal Engine: scenes exported from Revit, IFC, Rhino and Forma now import standing up.

**27.29** — **Archicad 30** support. In Archicad 29 and 30 the AI reads and draws in 2D, lists and opens views, and sends its work as all-or-nothing batches that are one undo step and can be previewed (Archicad 27 and 28 have these since 27.31). A new **Unreal Engine** bridge: the AI reads the open level, runs read-only Python probes and undoable write tasks inside the Unreal Editor, exports the level and imports scenes.

**27.28** — new image generation models (FLUX 3 Image, Nano Banana 2.1, FLUX.2 klein 4B and more through fal.ai), and the **Dynamic Bridge**, which works with Tekla Structures: your AI assistant reads the API of your own installation and writes the code as you ask, on your machine. It replaces the `tekla_*` tools of 27.27 and earlier. Free guide: [Working with Tekla Structures through the Dynamic Bridge](guides/tekla-structures/).

**27.27** finds every installed Archicad 27, 28 and 29 and installs the matching add-on, on install and on repair.

**27.26** added AI image generation from your own model: the viewer's depth, hidden-line and mask passes keep your geometry, with your own provider account, a price before you spend, and a provenance file beside every image.

Before that: **27.24** added the **Grasshopper** graph connector and **Revit 2024**; **27.20** added Archicad 27 and 28 alongside 29, and the **Autodesk Construction Cloud / BIM 360** connector — including moving a whole project between hubs or data regions. **Forma** has been a supported cloud host since 27.16.

Tekla and Tekla Structures are trademarks of Trimble. Unreal and Unreal Engine are trademarks or registered trademarks of Epic Games, Inc. Archi Automate is independent and is not affiliated with or endorsed by Trimble or Epic Games.

---

## What it does

Archi Automate exposes your design tools to any MCP-capable AI client through a single server. Tools are namespaced per host (`revit_*`, `archicad_*`, `rhino_*`, `grasshopper_*`, `autocad_*`, `vectorworks_*`, `sketchup_*`, `blender_*`, `qgis_*`, `unreal_*`, `femdesign_*`, `ifc_*`, `forma_*`, `acc_*`), plus the Dynamic Bridge's `dotnet_*` tools, which are the same for every application, image-generation tools (`render_*`, `provider_*`) and a cross-host discovery tool, so the AI can see and act on every open model at once.

- **Ask questions in plain language** — "How many fire-rated doors are on level 3?", "List elements missing a type mark", "Summarize this IFC's spatial structure."
- **Automate modeling and documentation** — drive repetitive or multi-step tasks the AI composes for you across the host's capabilities.
- **Validate and coordinate openBIM** — check models against standards, detect clashes, and raise coordination issues.
- **See and present models** — render snapshots, drive a local 3D viewer, run a solar study, and export for AR.
- **Work across desktop and cloud** — read a cloud site, bring its context into a desktop tool, and send massing back.
- **Work in visual programming** — read, build, debug and lay out **Grasshopper** definitions themselves, not just the geometry they produce.
- **Render presentation images** — turn the model's own geometry into an AI-rendered visual, with the geometry locked, the price known before you spend, and provenance written beside every result.
- **Move cloud projects** — copy an Autodesk project's folders and files to another hub or data region, Revit cloud models included.

For Revit, Archicad, Rhino, AutoCAD, Vectorworks, SketchUp, Blender, QGIS and Unreal Engine, the AI can compose operations across the host's full capability surface — not just a fixed command list. In Archicad it looks up the element setting or Archicad function it needs before it acts. Through the **Dynamic Bridge** it does the same for Tekla Structures: it looks the API up in your own installation and writes the code. **All write operations are policy-gated, checked before they run, and fully audited** (see [Governance & privacy](#governance--privacy)).

---

## Supported hosts

| Host | Versions | Integration |
|------|----------|-------------|
| **Autodesk Revit** | 2024, 2025, 2026, 2027 | In-process add-in |
| **Autodesk AutoCAD** | 2021, 2022, 2023, 2024, 2025, 2026, 2027 | In-process plug-in (per-release bundle) |
| **Graphisoft Archicad** | 27, 28, 29, 30 | Native add-on + bridge (signed, per version) |
| **Rhino (McNeel)** | 8, 9 — incl. **Grasshopper** (Grasshopper 1) | Rhino plug-in |
| **Dynamic Bridge** — works with Tekla Structures | Applications with a .NET Framework API, 64-bit; tested with Tekla Structures 2026 | Nothing installed into the application; your assistant sets it up the first time you ask. No read-only mode |
| **Vectorworks** | 2026, 2027 | In-process plug-in |
| **Trimble SketchUp** | 2026 | Ruby extension |
| **Blender** | current releases | Python add-on |
| **QGIS** | current releases | Python plug-in |
| **Unreal Engine** | tested with 5.8 | Engine plug-in, editor only, through Epic's Python Editor Script Plugin |
| **StruSoft FEM-Design** (preview) | 23, 24, 25 | Works on copies of your model; FEM-Design shown while it works, or out of sight |
| **openBIM / IFC** | IFC2x3 · IFC4 · IFC4x1 · IFC4x3 | Headless connector — **no CAD app or host license required** |
| **Autodesk Forma** | cloud service | **Cloud connector — nothing to install**; browser sign-in |
| **Autodesk Construction Cloud / BIM 360** | cloud service (US · EMEA) | **Cloud connector — nothing to install**; browser sign-in |

On a Mac (Archi Automate for Mac 27.7, Apple silicon, macOS 15 or later): Rhino 8 (8.17 or later) and 9, with part of the Grasshopper tools; Archicad 27, 28, 29 and 30; Vectorworks 2026 and 2027; Blender 4.2 or later. Tested on a Mac: Rhino 9, Archicad 30 and Vectorworks 2027; the other versions pass our automated setup checks but have not yet been tested in the program on a Mac. A first set of simulations runs on the Mac: thermal bridges, reverberation time, weather and climate, and outdoor comfort at one point, with the results in your browser. The other hosts, saving and exporting Vectorworks files, the other studies and the IFC tools need Windows.

openBIM works on IFC exported from **any** authoring tool (Revit, Archicad, Rhino, Tekla, MicroStation, …), independent of vendor.

Archicad 27, 28, 29 and 30 are each served by their own signed add-on built from the same source; the installer deploys the build that matches every Archicad it finds. The Archicad features of 27.29 to 27.32 were tested live in Archicad 29 and 30; Archicad 27 and 28 run the same add-on code.

Unreal Engine works in the Unreal Editor only and adds nothing to packaged projects. The installer adds the Archi Automate engine plug-in to each Unreal Engine it finds.

---

## Capabilities

**Model intelligence (all hosts)** — natural-language query, analysis, and automation against live models.

**Desktop hosts** — read and query models, parameters, and document structure; author and modify where your policy allows, with governed writes (rollback on failure in Revit and Vectorworks, single-undo in Rhino and Vectorworks). Geospatial context comes from QGIS; asset libraries and rendering-oriented work from Blender.

**openBIM — the full standards trio**
- **IFC** — open or **federate** models, read/query/author, save; render a **visual snapshot** the AI can see; export **COBie** (FM handover) and **glTF**.
- **IDS** — validate a model against a buildingSMART **Information Delivery Specification** (pass/fail per requirement), run a schema health check, search the buildingSMART Data Dictionary (**bSDD**), and **author new IDS from plain language**.
- **BCF** — read and author **BIM Collaboration Format** issues (with embedded snapshots + camera); turn IDS failures or clashes into a coordination issue set in one step.

**Autodesk Forma (cloud)**
- Read a Forma project's **proposals**, elements, and full site context — terrain, surrounding buildings, roads, property boundaries — with **no local installation**.
- Export the whole site to the portable **Scene Contract**, so a real, geolocated context flows into your desktop tools and our simulation stack.
- **Author back into Forma:** create design proposals, contribute massing geometry (from a footprint + height, or an existing `.glb`), and place it **automatically grounded on the terrain**.
- Trigger **Forma's own sun analysis** on the buildings in a proposal and read the result.

**Autodesk Construction Cloud / BIM 360 (cloud)**
- Reach **hubs and projects across data regions** — a US and an EMEA hub in the same conversation — walk folder trees, and read item, version, permission and membership detail, with **no local installation**.
- **Download and upload** project files with per-version integrity verification; create folders, items and new versions, or whole **projects** with their initial members.
- **Move a project to another hub or region** — BIM 360 → ACC, US → EMEA — file by file and verified, **including republishing Revit cloud models**, which no Autodesk service does for you.
- Stated plainly: latest versions travel, version history stays with the source project, and issues, markups and permissions do not move.

**Analysis & sustainability** — geometric **clash detection** (federation-aware), **quantity take-off**, classification authoring (**Uniclass / OmniClass / bSDD**), and **embodied-carbon estimation** (EN 15978 / EN 15804, with open EPD data).

**Simulation & visualization (cross-host)**
- A portable **Scene Contract** exported identically from IFC, Revit, Rhino, and Forma.
- A **local 3D viewer** the AI launches, drives, and screenshots — fully local, nothing uploaded.
- An offline **solar-access (sun) study** computed against the model's own geometry.
- **Site context** from public open data (address → surrounding building footprints).
- **AR export** to **USDZ** (Apple AR Quick Look) alongside glTF.

See sun studies: [archiautomate.com/simulations](https://archiautomate.com/simulations/)

**Archicad (27, 28, 29, 30)**
- **Every element, every setting** (since 27.31) — create, read and change any element type with its documented settings: slabs, roofs, columns, beams, meshes, zones, hatches, curtain walls, stairs and railings with geometry; doors, windows, skylights and objects with their GDL parameters; materials, surfaces, layers and composites by name.
- **Archicad's own functions** (since 27.32) — views and layouts, project settings, documentation, quantities and data, hotlinks, issues and BCF, Teamwork reservations, libraries, new GDL objects and freeform Morph elements.
- **2D, views and batches** (since 27.29) — read and draw in plans, sections, elevations and layouts. Every batch is all or nothing and one undo step, and can be previewed.
- **Reading never changes the model** and works in every Guardrails mode. Changes Archicad cannot undo run in a separate step, and the answer says so.
- **Limits.** A new polygon wall cannot be created through Archicad's API; existing library parts are not edited in place; working in Teamwork projects is not supported yet, although the AI can reserve elements.

**Unreal Engine (since 27.29)**
- **Read the open level** — sub-levels, selection, viewport camera, and actors with their class, transform, bounds, tags, components, meshes and materials; list the project's assets.
- **Python probes and write tasks** inside the Unreal Editor. A write task is one editor transaction: one Ctrl+Z takes it back, and a task that fails part-way is rolled back. A preview runs the task, reports and reverts it.
- **Scenes in and out** — export the level as glTF, and import `.glb`, `.gltf`, `.fbx`, `.obj` and Datasmith files, including the scenes Archi Automate exports from Revit, Rhino, Blender and IFC.
- **Limits.** Editor only; tested with Unreal Engine 5.8; "Never delete elements" does not apply there; imports cannot be previewed or undone; the AI does not save, open or switch levels.

**Dynamic Bridge (since 27.28)**
- **Nothing is pre-programmed.** Archi ships no tools, no code and no settings for any particular application. Your assistant finds the installation, shows you who signed its API files, and stores a small **profile** on your machine: the installation folder, the API files to use and the objects a piece of code starts with.
- **Looks the API up before it writes.** Types, members and the publisher's own documentation text are read from your installed files, so the assistant does not guess names. Then it writes a short piece of C#, runs it, reads the result and goes on, one step at a time.
- **Governed like every bridge.** The code-safety rules (no file, process, network or reflection access by default) apply before code runs; the licence and the audit log apply, and the audit record says which profile the code ran against. A profile is accepted only for an installation under Program Files whose API files carry a valid publisher signature.
- **On your machine.** Everything runs on your computer, with your own installed application and your own licence for it. Archi's servers take no part in running the code (only the Archi Automate licence is checked), and Archi never sees the code, the model or project data.
- **Limits.** No read-only mode; nothing is undone, committed or saved for you; applications with a .NET Framework API, 64-bit; no 3D viewer or rendering export for these applications in this release; a capable AI model is needed.

**Grasshopper (inside Rhino)** — the AI works on the definition itself, not only its output: inspect the live graph, its wires and computed values, search the installed component catalogue, and apply batched edits that land as **one undo step** and roll back entirely if any part fails. It can auto-lay-out a graph left-to-right by dependency depth so the data flow is readable, build and explode clusters, export a picture of the whole definition to look at what it built, and bake results into Rhino as a single, explicit undo step. Diagnostics name the component that **actually** broke rather than the dozens downstream of it. Script-component code sits behind a separate, administrator-enabled capability.

**AI image generation (since 27.26)**
- Render from **your model, not a text prompt alone** — the local viewer's beauty, **depth**, **hidden-line** and **selection-mask** passes become the control input, so the building you designed is the building in the picture.
- Five ways to work: a fresh image from a prompt, a **restyle** that keeps your composition, a **geometry-locked** render driven by depth or line art, **inpainting** of just a masked area, and **upscaling**.
- **Your provider account, your keys** — Google (Gemini), OpenAI, Black Forest Labs (FLUX) and fal.ai; keys are entered in the Hub, encrypted for your Windows user, and never returned to the assistant.
- **Costed before it runs** — a free estimate for any model and size, an optional monthly cap, and a local ledger of what was actually spent.
- **Provenance beside every image** — source image and SHA-256, camera, model, prompt as sent, size, seed, cost and watermark kind, so an AI-assisted visual can be disclosed and audited.
- The model catalogue is **data you can edit**, and a raw passthrough reaches models newer than your build.

See renders from real models: [archiautomate.com/renders](https://archiautomate.com/renders/)

📖 Full capability reference: [`docs/capabilities.md`](docs/capabilities.md)

---

## Works with your AI client

Archi Automate is a standard **MCP stdio server**, so it works with **any MCP-capable client**. One-click connection is built in for:

**Claude (Desktop & Code) · OpenAI Codex · Cursor · VS Code (Copilot agent) · Windsurf · Antigravity · Gemini CLI · Cline** — plus guided setup for **JetBrains AI Assistant**.

Any other current or future MCP client connects with the same copy-paste stdio configuration.

➡️ How to connect: [`docs/connect.md`](docs/connect.md) · [User guide](https://goto.archi/archi-automate-user-guide)

---

## Quick start

1. **Install** — one installer sets up the shared components and every host bridge for the design tools on your machine. Restart any open host (Revit/Archicad/…) after install.
2. **Activate, in setup** — start your **14-day free trial** (full-featured, all hosts): enter your name and email, then the 6-digit PIN we email you. Or choose **I have a license key**. A floating seat needs no registration, and updates never ask again.
3. **Set up your apps and AI client** — if you have no AI app yet, the Windows setup offers Claude, ChatGPT and Mistral Vibe; leave **Set up the design apps and AI assistants** ticked in the Windows setup: after the install the Hub sets up what setup found, with no click. Nothing is closed; an open app or assistant loads Archi Automate the next time you start it. Or connect a client from the Hub's **LLMs** page, or paste the standard MCP stdio config. Then ask your assistant to run `archi_check_connection`: a reply that starts with "Connected" means it works.
4. **Ask away** — open a model, point your AI client at it, and start in natural language.

No PIN email? Check your spam folder, wait 30 seconds and click **Resend PIN**, or **Change email**. No connection? **Retry**, or **Continue without registering**: the install is never blocked. Got a key later? Enter it in the Hub under **License** → **Enter license key**; your key is on your account page at goto.archi.

For the cloud connectors — Forma and Construction Cloud / BIM 360 — there is nothing to install: sign in to Autodesk from the Hub and register the project you want to work with. Cloud projects also require a one-time authorization of Archi Automate by an account administrator, once per Autodesk account and region — the Hub shows you exactly what to send them.

Full step-by-step setup, per-client instructions, and troubleshooting are in the [**user guide**](https://goto.archi/archi-automate-user-guide).

---

## Governance & privacy

- **Writes are policy-gated** — read access is open by default; write operations run only where your policy permits, and are **checked before they run** and **fully audited**. A new installation starts in **Allow changes**; choose Read only or Preview changes on the Hub's Guardrails page whenever you want the AI to look without touching.
- **"Never delete elements"** — off by default since 27.32. While it is on, the AI cannot delete elements in Archicad, Grasshopper, Forma or Vectorworks. A company policy can turn it on for every managed seat, never off. In the other applications the setting does not apply: use Read only or Preview changes to keep changes out.
- **The Dynamic Bridge has no read-only mode.** Its code runs only in Allow changes; Read only refuses it and Preview changes checks it without running it. Looking the API up works in every mode.
- **A local control center (the Hub)** monitors every host connection and lets administrators edit guardrails graphically.
- **Local by default** — scene export, the 3D viewer, and the solar study run entirely on your machine; **no model data is uploaded**. The only optional outbound calls are public open-data lookups for site context (address geocoding and surrounding footprints) — no model data leaves your machine.
- **Cloud connectors never see your password.** Sign-in happens in your own browser on the vendor's page; Archi Automate receives only a revocable access token, stored encrypted for your Windows user account on your machine. Nothing is held on our servers, and you can revoke access at any time from your vendor account or by disconnecting in the Hub. A cloud connector can only ever reach what the signed-in user is already permitted to see.
- **AI image generation is bounded by the same policy** — it can be switched off entirely, restricted to named providers, capped by monthly budget and image size, and put in **confidential-project mode**, where every request carries the provider's no-store switch and any model whose provider trains on customer inputs is refused outright. Provider keys can be locked to Hub entry so a key never passes through a chat.
- **AI-generated images are labelled** — outputs carry the provider's watermark (Google SynthID, OpenAI C2PA) and a provenance sidecar; disclose AI-assisted imagery where a client or competition requires it.
- **License checks send no project data** — only technical identifiers of the computer and the software's release date. The license agreement in setup says exactly what, and how a trial registration is used.
- **Your AI provider** handles your prompts per its own terms; Archi Automate adds the governed bridge between the AI and your models.

---

## Learn more

- [Examples](https://archiautomate.com/): renders, sun studies and models, with the prompts and tools behind them
- [Examples by program and skill](EXAMPLES.md): the full index, one line per example
- **Product overview:** https://goto.archi/ai-for-aec
- **User guide:** https://goto.archi/archi-automate-user-guide
- **Free guide — Working with Tekla Structures through the Dynamic Bridge:** [`guides/tekla-structures/`](guides/tekla-structures/)
- **MCP for Revit:** https://goto.archi/blog/post/mcp-for-revit
- **MCP for Rhino:** https://goto.archi/blog/post/mcp-for-rhino
- **MCP for Archicad:** https://goto.archi/blog/post/mcp-for-archicad
- **MCP for IFC / openBIM:** https://goto.archi/blog/post/mcp-for-ifc-openbim
- **Connect Claude / Cursor / Codex / VS Code to AEC:** https://goto.archi/blog/post/connect-claude-to-aec

---

## About

Archi Automate is built by **Archi (Archi Systems AS)**, Oslo, Norway — makers of professional automation tools for AEC since 2011.

**Note:** Archi Automate is **commercial software**. This repository is the official **integration and documentation** hub — it does not contain the product source. Questions, setup help, and issue reports are welcome via [Issues](../../issues) or https://goto.archi.

© Archi Systems AS. "Archi" and "Archi Automate" are trademarks of Archi Systems AS. Revit, AutoCAD, Forma, Autodesk Construction Cloud, BIM 360, Archicad, Rhino, Vectorworks, SketchUp, Blender, QGIS, Unreal Engine, FEM-Design, Claude, GPT, Gemini, and other names are trademarks of their respective owners. Tekla and Tekla Structures are trademarks of Trimble. Unreal and Unreal Engine are trademarks or registered trademarks of Epic Games, Inc. in the United States of America and elsewhere. Archi Automate is independent and is not affiliated with or endorsed by Trimble or Epic Games.
