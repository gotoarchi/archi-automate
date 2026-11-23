# Archi Automate examples, by program and by skill

Every example below is a page on [archiautomate.com](https://archiautomate.com/) with the prompt, the tools used, the result and the limits. Open one, copy the prompt, replace the values in [brackets] with your own, and run it from your AI client.

How to read the labels. **AI-generated**: the image was made by an image model from a view of the model, and the page names the model. **In development**: the study is early-stage and still being checked, and the page says what it does not show. **How to repeat it**: a workflow page with the steps, the tools and the check that it worked.

[All examples](https://archiautomate.com/) · [Prompts to copy](https://archiautomate.com/prompts/) · [Renders](https://archiautomate.com/renders/) · [Simulations](https://archiautomate.com/simulations/) · [Models](https://archiautomate.com/models/) · [Drawings](https://archiautomate.com/drawings/) · [Workflows](https://archiautomate.com/workflows/)

## By skill

| Skill | What you can learn to ask for | Where in this list |
|---|---|---|
| Modelling | a Revit model from survey sheets; a Grasshopper definition from a Rhino form; terrain from open elevation data | [Revit](#revit), [Rhino and Grasshopper](#rhino-and-grasshopper) |
| Rendering | an AI render from a Revit view, in different light, weather and seasons; material boards | [Revit](#revit), [Image model only](#image-model-only-no-host-model) |
| Drawings | rendered elevations and sections from a Revit model | [Revit](#revit) |
| Simulation | sun hours, sun and shadow, wind speed-up, facade solar radiation, daylight, glare | [Revit](#revit), [IFC and openBIM](#ifc-and-openbim-no-design-program-needed) |
| Checks and data | IDS, BCF, clash, bSDD classification, COBie, quantities, embodied carbon | [IFC and openBIM](#ifc-and-openbim-no-design-program-needed) |
| Visualisation | a model on the desk in AR | [IFC and openBIM](#ifc-and-openbim-no-design-program-needed) |

## By tool

[Revit](https://archiautomate.com/workflows/programs/revit/) · [Rhino](https://archiautomate.com/workflows/programs/rhino/) · [IFC](https://archiautomate.com/workflows/programs/ifc/) · [IDS](https://archiautomate.com/workflows/programs/ids/) · [BCF](https://archiautomate.com/workflows/programs/bcf/) · [clash](https://archiautomate.com/workflows/programs/clash/) · [bSDD](https://archiautomate.com/workflows/programs/bsdd/) · [COBie](https://archiautomate.com/workflows/programs/cobie/) · [carbon](https://archiautomate.com/workflows/programs/carbon/) · [sun](https://archiautomate.com/workflows/programs/sun/) · [wind](https://archiautomate.com/workflows/programs/wind/) · [OpenStreetMap](https://archiautomate.com/workflows/programs/osm/) · [render](https://archiautomate.com/workflows/programs/render/) · [USDZ](https://archiautomate.com/workflows/programs/usdz/) · [viewer](https://archiautomate.com/workflows/programs/viewer/)

## By host program

Examples for the other supported hosts (Archicad, AutoCAD, Vectorworks, SketchUp, QGIS, Unreal Engine, Forma, Construction Cloud) are not published yet.

### Revit

An AI assistant works in a live Revit model; the renders and drawings start from a Revit view.

**Modelling**

- [Farnsworth House, modelled in Revit](https://archiautomate.com/models/farnsworth-house-anatomi/): a Revit model built element by element from the HABS survey sheets by an AI assistant, shown as an exploded axonometric.
- [Modelled from survey drawings](https://archiautomate.com/workflows/modelled-from-survey-drawings/): how to repeat it: a Revit model built from survey sheets, with dimensions read off the sheets and no imported geometry.
- [Ember Monolith · Timber frame in Revit](https://archiautomate.com/models/ember-monolith-timber-frame/): a curved glulam frame built as native Revit structural framing, with an analytical model and assumed foundations. Connections are concepts, not designed.

**Rendering**

- [Revit view to AI render](https://archiautomate.com/workflows/revit-view-to-ai-render/): how to repeat it: a Revit 3D view goes to an image model as the reference; the view sets camera and composition, the prompt sets light and materials.
- [Farnsworth House, Sunbeam Room](https://archiautomate.com/renders/farnsworth-sunbeam-room/): Farnsworth House living area on a clear morning with low sun. AI-generated.
- [Farnsworth House, White Hush](https://archiautomate.com/renders/farnsworth-white-hush/): Farnsworth House on a still winter morning after snowfall. AI-generated.
- [Farnsworth House, Window Stage](https://archiautomate.com/renders/farnsworth-window-stage/): Farnsworth House sleeping area in autumn, the view framed by the glass. AI-generated.
- [Grundtvig's Church, West Front](https://archiautomate.com/renders/grundtvigs-church-west-front/): the stepped west front of Grundtvig's Church on its street axis, early-spring afternoon. AI-generated.
- [Grundtvig's Church, Nave](https://archiautomate.com/renders/grundtvigs-church-nave/): the yellow-brick nave toward the altar, raking midday sun on the piers. AI-generated.
- [Queen's House, South-East Oblique](https://archiautomate.com/renders/queens-house-south-east-oblique/): the Queen's House, lit south front against the shaded east side, October morning. AI-generated.
- [Villa La Rotonda, North-West Portico](https://archiautomate.com/renders/villa-la-rotonda-north-west-portico/): Villa La Rotonda seen square-on from the lawn, October afternoon. AI-generated.
- [House Spain, Three-storey house](https://archiautomate.com/renders/house-spain-three-storey-house/): a 12 m brick cube with an open entrance court, loggia and sky terrace in a dry garden. AI-generated. Sample model, not a built project.
- [House Spain, Two-storey house](https://archiautomate.com/renders/house-spain-two-storey-house/): the low, wide two-storey version of House Spain in its dry garden. AI-generated. Sample model, not a built project.
- [House Spain, Garden](https://archiautomate.com/renders/house-spain-garden/): the Mediterranean dry garden of House Spain: clipped evergreens, lavender, olives, pool terrace. AI-generated. Sample model, not a built project.
- [House Spain, Court and terrace](https://archiautomate.com/renders/house-spain-court-and-terrace/): the entrance court, sky terrace and court void of House Spain. AI-generated. Sample model, not a built project.
- [House Spain, Rooms on axis](https://archiautomate.com/renders/house-spain-interiors-axis/): rooms of House Spain in one-point views straight down the room. AI-generated. Sample model, not a built project.
- [House Spain, Garden-facing rooms](https://archiautomate.com/renders/house-spain-interiors-rooms/): rooms of House Spain seen diagonally across, furniture in front. AI-generated. Sample model, not a built project.
- [Zurich office, Street front at golden hour](https://archiautomate.com/renders/zurich-office-street-front-golden-hour/): the long glass street front in low evening sun, a tram in the distance. AI-generated. Sample model, not a built project.
- [Zurich office, Golden hour](https://archiautomate.com/renders/zurich-office-golden-hour/): low evening sun raking across the garden facade. AI-generated. Sample model, not a built project.
- [Zurich office, Blue hour](https://archiautomate.com/renders/zurich-office-blue-hour/): floors glowing from inside across a quiet street. AI-generated. Sample model, not a built project.
- [Zurich office, Aerial at blue hour](https://archiautomate.com/renders/zurich-office-aerial-blue-hour/): the office from above at blue hour, street lamps on. AI-generated. Sample model, not a built project.
- [Zurich office, Aerial in calm daylight](https://archiautomate.com/renders/zurich-office-aerial-calm-daylight/): the office from above in soft daylight: court, awnings, street front. AI-generated. Sample model, not a built project.
- [Zurich office, Calm daylight](https://archiautomate.com/renders/zurich-office-calm-daylight/): the garden facade in calm, matte daylight. AI-generated. Sample model, not a built project.
- [Zurich office, Garden facade after rain](https://archiautomate.com/renders/zurich-office-garden-after-rain/): the garden facade behind big trees, just after the rain. AI-generated. Sample model, not a built project.
- [Zurich office, After rain](https://archiautomate.com/renders/zurich-office-after-rain/): a wet street after rain, a tram in the distance. AI-generated. Sample model, not a built project.
- [Zurich office, Summer day](https://archiautomate.com/renders/zurich-office-summer-day/): the court seen through its open passage in summer sun. AI-generated. Sample model, not a built project.
- [Zurich office, Tenant lawn](https://archiautomate.com/renders/zurich-office-tenant-lawn/): the garden facade behind a large lime tree. AI-generated. Sample model, not a built project.
- [Zurich office, Along the tram line](https://archiautomate.com/renders/zurich-office-tram-line/): a street with tram rails, the office's upper floors in soft sun. AI-generated. Sample model, not a built project.
- [Zurich office, Reception towards the court](https://archiautomate.com/renders/zurich-office-reception/): reception with glulam beams, looking into the green court. AI-generated. Sample model, not a built project.
- [Zurich office, Open office](https://archiautomate.com/renders/zurich-office-open-office/): the third-floor open office, bench desks under a glulam beam. AI-generated. Sample model, not a built project.
- [Zurich office, Team hub](https://archiautomate.com/renders/zurich-office-team-hub/): a third-floor team hub with a long table and yellow blinds. AI-generated. Sample model, not a built project.

**Drawings**

- [Grundtvig's Church, Rendered elevations](https://archiautomate.com/drawings/grundtvigs-church-rendered-elevations/): the long south facade as a flat elevation from the Revit model. AI-generated.
- [Grundtvig's Church, Rendered sections](https://archiautomate.com/drawings/grundtvigs-church-rendered-sections/): a long section and a cross-section cut through the Revit model. AI-generated.

**Simulation**

- [Zurich office · Facade solar radiation](https://archiautomate.com/simulations/zurich-office-facade-solar-radiation/): solar radiation on each part of the facades over a typical weather year, neighbours shading the lower storeys. Early-stage estimate. In development. Sample model, not a built project.
- [Zurich office · Daylight and solar gain behind the facade](https://archiautomate.com/simulations/zurich-office-daylight-and-solar-gain/): one storey, bay by bay: solar gain through the glass and daylight in each zone (Radiance). Early-stage estimate. In development. Sample model, not a built project.
- [Zurich office · Lower-g glass on the south-east facade](https://archiautomate.com/simulations/zurich-office-lower-g-glass-on-the-south-east/): a design option: lower-g glass on the south-east facade only, compared with the glass as modelled. In development. Sample model, not a built project.
- [Zurich office · Glare at the window desks](https://archiautomate.com/simulations/zurich-office-glare-at-the-north-east-desks/): annual glare screening of the desks in four bays on Level 3. Indicative only. In development. Sample model, not a built project.
- [Zurich office · Sun hours on the neighbouring facades](https://archiautomate.com/simulations/zurich-office-sun-on-the-neighbours/): direct sun hours on the streets and neighbouring buildings around the office. Early-stage estimate. In development. Sample model, not a built project.
- [Ember Monolith · Structural check](https://archiautomate.com/simulations/ember-monolith-structural-check/): a preliminary check of a timber frame with two independent open-source engines, shown in Revit, Blender and drawings. The frame failed one fit check at the wall's curl root; the page says so.

### Rhino and Grasshopper

**Modelling**

- [Grasshopper definition from a Rhino model](https://archiautomate.com/workflows/grasshopper-definition-from-a-rhino-model/): an AI assistant rebuilds a Rhino form as a Grasshopper definition: native components grouped by stage, key dimensions on sliders, checked against the Rhino model.
- [Landscape from open elevation data](https://archiautomate.com/workflows/landscape-from-open-elevation-data/): a real site modelled in Rhino from open elevation data, terraced around the building, with a forest placed by species.
- [Ember Monolith · Grasshopper](https://archiautomate.com/models/ember-monolith-grasshopper/): the wall of an invented temple rebuilt as a Grasshopper definition of 130 components from a Rhino model, with wall profiles found under self-weight.
- [Ember Monolith · Landscape](https://archiautomate.com/models/ember-monolith-landscape/): a real hillside in Shikoku modelled in Rhino from open elevation data: terrain, terraces and about 8,000 trees placed by species.
- [Ember Monolith · Structure search](https://archiautomate.com/models/ember-monolith-structure-search/): 15 timber-frame variants generated and checked inside a 0.8 m wall over three rounds, with open-source engines. Preliminary, not an engineering design.

**Rendering**

- [Ember Monolith · Renders](https://archiautomate.com/renders/ember-monolith-renders/): five views of an invented temple on a Shikoku hill ledge, rendered by an image model from flat-colour captures of the Rhino model. AI-generated.

### IFC and openBIM (no design program needed)

The IFC connector runs without a CAD application or host licence. The city studies use open OpenStreetMap context.

**Checks and data**

- [Zurich office · From model to IFC checks](https://archiautomate.com/models/zurich-office-from-model-to-ifc-checks/): an IFC model checked without opening a design program: quantities net of openings, clash runs, IDS checks and an early-stage carbon estimate with EPDs. In development. Sample model, not a built project.
- [IDS from a sentence](https://archiautomate.com/workflows/ids-from-a-sentence/): one sentence of requirements becomes a schema-valid IDS file, and the IFC model is checked against it rule by rule.
- [Revit to IFC, checked with IDS](https://archiautomate.com/workflows/revit-to-ifc-checked-with-ids/): a Revit IFC export checked against the IDS files that ship with Archi Automate, before it goes out.
- [IDS failures to BCF](https://archiautomate.com/workflows/ids-failures-to-bcf/): every failed IDS rule sent to the team as a BCF topic, with the failing elements and a snapshot.
- [Clash register](https://archiautomate.com/workflows/clash-register/): two sets of elements checked for hard clashes, the real ones written into a BCF register with snapshots.
- [Classification with bSDD](https://archiautomate.com/workflows/classification-with-bsdd/): a classification code looked up in the buildingSMART Data Dictionary and written onto a group of elements.
- [COBie handover](https://archiautomate.com/workflows/cobie-handover/): a COBie 2.4 workbook straight from an IFC model, for the facility manager to complete.
- [Quantity take-off](https://archiautomate.com/workflows/quantity-take-off/): quantities by element type, storey and material, with openings cut, compared with the authoring program's own figures.
- [Carbon per m²](https://archiautomate.com/workflows/carbon-per-m2/): an early-stage embodied carbon estimate per square metre of floor, with ÖKOBAUDAT EPDs where a material matches.
- [EPD attach](https://archiautomate.com/workflows/epd-attach/): an ÖKOBAUDAT EPD found for each material and written onto the model, so the carbon factors can be read offline.
- [Option carbon delta](https://archiautomate.com/workflows/option-carbon-delta/): two versions of a model estimated with the same factors, the difference traced to the elements that changed.

**Simulation**

- [Sun hours on a city square](https://archiautomate.com/workflows/sun-hours-on-a-city-square/): how to repeat it: hours of direct sun on every 2 m of a city square through the longest day, on OpenStreetMap context.
- [City context from OpenStreetMap](https://archiautomate.com/workflows/city-context-from-openstreetmap/): OpenStreetMap buildings, roads and landmarks around a public square imported into an IFC model for sun and wind studies.
- [Neighbouring buildings in the sun study](https://archiautomate.com/workflows/neighbouring-buildings-in-the-sun-study/): imported OpenStreetMap context used as shadow casters in a sun study, with the missing-height assumptions listed.
- [Pedestrian wind screening](https://archiautomate.com/workflows/pedestrian-wind-screening/): a wind quick look with OpenFOAM, about 10 minutes per direction. OpenFOAM is installed separately.
- [Trafalgar Square, sun hours on 21 June](https://archiautomate.com/simulations/trafalgar-square-sun-hours/): hours of direct sun on every 2 m of Trafalgar Square on 21 June.
- [Trafalgar Square, sun hours in axonometric](https://archiautomate.com/simulations/trafalgar-square-sun-hours-axonometric/): the same sun hours in axonometric, with Nelson's Column and the buildings that cast the shadows.
- [Trafalgar Square, sun and shadow on 21 June](https://archiautomate.com/simulations/trafalgar-square-sun-and-shadow/): which parts of the square are in sun and shadow, moment by moment through 21 June.
- [Trafalgar Square · wind speed-up at 1.5 m · 4 directions](https://archiautomate.com/simulations/trafalgar-square-wind-speedup/): wind speed-up at 1.5 m for four wind directions, an OpenFOAM quick look. Screening only.
- [Shibuya Crossing, sun hours on 21 June](https://archiautomate.com/simulations/shibuya-crossing-sun-hours/): hours of direct sun on every 2 m of Shibuya Crossing on 21 June.
- [Shibuya Crossing, sun hours in axonometric](https://archiautomate.com/simulations/shibuya-crossing-sun-hours-axonometric/): the same sun hours in axonometric, seen from the west between the towers.
- [Shibuya Crossing, sun and shadow on 21 June](https://archiautomate.com/simulations/shibuya-crossing-sun-and-shadow/): sun and shadow across Shibuya Crossing, moment by moment through 21 June.
- [Times Square, sun hours on 21 June](https://archiautomate.com/simulations/times-square-sun-hours/): hours of direct sun on every 2 m of the streets around Times Square on 21 June.
- [Times Square, sun and shadow on 21 June](https://archiautomate.com/simulations/times-square-sun-and-shadow/): which streets around Times Square are in sun or in the towers' shadow through 21 June.
- [Zurich office · Sun and shadow study](https://archiautomate.com/simulations/zurich-office-sun-and-shadow-study/): sun hours on the facades, roof and streets on 21 March, 21 June and 21 December. Early-stage study. In development. Sample model, not a built project.
- [Zurich office · Pedestrian wind](https://archiautomate.com/simulations/zurich-office-pedestrian-wind/): wind speed-up at 1.5 m around the office for four directions. Screening study, not a comfort rating. In development. Sample model, not a built project.

**Visualisation**

- [On the desk in AR](https://archiautomate.com/workflows/on-the-desk-in-ar/): a building from an IFC model as a USDZ file in real-world metres, for AR Quick Look on an iPhone or iPad.

### Blender

AI agents build and render scenes in Blender through the MCP, from model or analysis data.

**Rendering**

- [Ember Monolith · Presentation graphics in Blender](https://archiautomate.com/renders/ember-monolith-presentation-graphics/): presentation images of a timber frame inside a temple wall, built in Blender from the structure data and rendered in Cycles. No image model, no retouching.

### Image model only (no host model)

Boards made with an image model, without a Revit or Rhino model behind them.

**Rendering**

- [Farnsworth House, Materials](https://archiautomate.com/renders/farnsworth-materials-board/): the house's finishes as a top-down material board, made from crops of our own renders. AI-generated.
- [Scarpa Materials, Veneto Stones](https://archiautomate.com/renders/scarpa-materials-veneto-stones/): nine stones after Scarpa's buildings in Venice and Verona. AI-generated.
- [Scarpa Materials, Water and Stone](https://archiautomate.com/renders/scarpa-materials-water-and-stone/): stone, water and metal samples after Scarpa's work in Venice. AI-generated.
- [Scarpa Materials, Wood and Metal Joinery](https://archiautomate.com/renders/scarpa-materials-wood-and-metal-joinery/): wood, brass, iron and glass samples after Scarpa's joinery. AI-generated.

The sample models (Zurich office, House Spain) are invented buildings made for these examples. The Farnsworth House, Grundtvig's Church, the Queen's House and Villa La Rotonda are real buildings modelled and rendered here; Archi Automate did not design them.
