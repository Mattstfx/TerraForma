# Project log

Keep this up to date as you go — a few lines per work session is enough. It's much harder to reconstruct at the end.

**Team name:** Individual project
**Startup name:** TerraForma
**Live site link:** https://mattstfx.github.io/TerraForma/

---

## Commit history — chronological summary

This archive records the purpose of every repository commit. More detailed work-session notes appear in the following sections.

### 2026-11-02 — `62c827f` — Initial commit

- **What changed:** Added the starter site and project structure: `README.md`, `index.html`, `styles.css`, `app.js`, `data.js`, the business-case worksheet, and the initial project log.
- **Project state:** TerraForma was established as a browser-only student prototype with no install or build step.

### 2026-11-06 — `f8e36cd` — TerraForma MVP first commit

- **What changed:** Replaced the generic starter experience with the first working TerraForma MVP: fictional property dashboard, sample observations, feature selection, local plan storage, and a responsive visual layout.
- **Project state:** Established the first usable course demo around one fictional Atlantic Canada property.

### 2026-11-07 — `9d7c3eb` — first run with first modifications

- **What changed:** Added interactive sample map footprints, parcel-boundary and overlap checks, land-use totals, local plan migration and persistence, perspective viewpoints, guild concepts, infrastructure choices, crop and fruit selections, and the first configurable planting workflow.
- **Project state:** Expanded the MVP from a sample dashboard into an interactive planning prototype.

### 2026-11-07 — `4d46b6f` — add sourced plant profiles and bed settings

- **What changed:** Added source-linked plant information cards, bed sun/watering settings, a rough crop-fit selector, and a guild layer/role summary with visible accuracy limits.
- **Project state:** Made plant choices more configurable while clearly separating evidence from unsupported companion or regional claims.

### 2026-11-07 — `6f6b27a` — add sourced plant profiles and regional caveats

- **What changed:** Deepened the species catalog, linked selectable entries to source profiles, added safety and unknown-information notes, removed unsuitable/uncited choices, and strengthened regional and companion-compatibility caveats.
- **Project state:** Improved source transparency and data accuracy across the plant catalog.

### 2026-11-07 — `44e8c90` — strengthen design perspectives with grounded workflows

- **What changed:** Reworked the permaculture, landscape, and homestead perspectives into source-linked planning workflows with distinct priorities, process steps, idea-specific cautions, and existing-feature connections.
- **Project state:** Made the perspectives more useful and less dependent on unsupported expert claims.

### 2026-11-07 — `7d70580` — add property brief and pre-planning checks

- **What changed:** Added a browser-local property brief and seven advisory pre-planning checks covering boundaries, utilities, water, soil, rules, access, and maintenance.
- **Project state:** Added project context while preserving the checklist's clear limits and keeping AI out of the MVP.

### 2026-11-07 — `a16ce87` — refine MVP brief, themes, and plant menus

- **What changed:** Added explicit brief Save/Cancel behavior, progressive disclosure, interface themes, a saved landscape-style preference, and more cautious plant/rain-garden choices.
- **Project state:** Reduced first-use overwhelm and made user edits, source limits, and local-only storage clearer.

### 2026-11-07 — `57d7da2` — add sized and snap-to-grid map footprints

- **What changed:** Added freeform, rectangle, and square drawing modes; metre-based dimensions; 1 m, 5 m, and 10 m snapping; and capacity/boundary/overlap validation.
- **Project state:** Made planned footprints more measurable and easier to place without claiming survey accuracy.

### 2026-11-07 — `a0c2113` — add editable property profile

- **What changed:** Added a separate local property-profile editor for name, general location, and approximate acreage or hectares.
- **Project state:** Kept profile changes independent from plans, briefs, themes, and map boundaries.

### 2026-11-07 — `35023d9` — feat: add local property outline editor

- **What changed:** Added point-by-point property-boundary editing with keyboard/pointer tools, save/cancel behavior, malformed/self-crossing outline rejection, and protection for existing plans.
- **Project state:** Provided a local-only editable outline foundation that is explicitly not a surveyed or georeferenced boundary.

### 2026-11-07 — `9f4b999` — feat: add Halifax HRDEM terrain preview

- **What changed:** Integrated Natural Resources Canada HRDEM WMS styles, including elevation colors, bare-earth hillshade, grayscale slope, and surface hillshade.
- **Project state:** Added regional terrain context with clear limits around accuracy and parcel relevance.

### 2026-11-07 — `f0d8509` — Add Waverley terrain test workspace

- **What changed:** Added a separate Waverley terrain workspace with a fixed regional WMS preview and synthetic boundary/drawing workflow, while preserving Cedar Ridge as an archived demo.
- **Project state:** Enabled workspace switching and independent storage for plans, profiles, briefs, and boundaries.

### 2026-11-07 — `99e097e` — Improve map navigation and footprint editing

- **What changed:** Added zoom/reset/pan controls, zoom-aware SVG coordinates, footprint movement and shape editing, circle footprints, feature focusing, and validation/reversion for invalid moves.
- **Project state:** Made large and small map edits easier to inspect and revise.

### 2026-11-12 — `b23063a` — Add individual bed planting and map pinch-to-zoom

- **What changed:** Added pinch-to-zoom and a separately scrollable bed-level planting grid with clickable, numbered planting positions. Species, spacing, method, date, and source labels can be saved per position.
- **Project state:** Added precise plant placement within beds while keeping map symbols scale-limited and schematic.

### 2026-11-12 — `8495925` — Update PROJECT_LOG: mark all sessions as committed with commit SHAs

- **What changed:** Corrected project-log commit references and added missing commit IDs to existing work-session records.
- **Project state:** Improved the traceability of completed feature sessions.

### 2026-11-12 — `ca8e226` — Add undo/redo for plan items with keyboard shortcut (Ctrl+Z)

- **What changed:** Added an undo stack for plan additions, removals, and footprint edits, an undo button, and the Ctrl/Cmd+Z keyboard shortcut.
- **Project state:** Made single-session plan corrections easier to recover.

### 2026-11-12 — `9e6f969` — Update undo button state on every plan render

- **What changed:** Updated undo-button availability whenever the plan is rendered.
- **Project state:** Kept the undo control synchronized with remaining history.

### 2026-11-12 — `cd76540` — Document undo/redo feature session

- **What changed:** Added an undo/redo work-session entry to the project log.
- **Project state:** Recorded implementation scope and validation for undo behavior.

### 2026-11-12 — `e2b6310` — Add visual grid preview and distance/dimension labels while drawing

- **What changed:** Added a visible snapping grid, live distance labels for freeform drawing, and live width/depth or diameter labels for shape previews.
- **Project state:** Improved drawing feedback and approximate measurement visibility.

### 2026-11-12 — `65549e8` — Enhance drawing status to display active grid snap setting

- **What changed:** Added the active grid-snap setting to the map drawing status.
- **Project state:** Made the current snapping behavior visible while placing features.

### 2026-11-12 — `64384ca` — Document drawing feedback session in project log

- **What changed:** Recorded the grid-preview and drawing-feedback implementation in the project log.
- **Project state:** Added testing and accuracy notes for visual drawing aids.

### 2026-11-12 — `ace884f` — Add feature note editor for plan items

- **What changed:** Added an editable note panel for selected plan items, with save/deselect controls and browser-local persistence.
- **Project state:** Allowed users to document design decisions and research questions alongside mapped features.

### 2026-11-12 — `e60ea0c` — Document feature note editor session

- **What changed:** Added the feature-note editor work-session entry to the project log.
- **Project state:** Recorded note editing, persistence, undo integration, and validation.

### 2026-11-15 — `fd79db6` — Add sourced terrain and water overlays

- **What changed:** Added Nova Scotia vector contours and mapped-water overlays, separate proposed rain-garden visibility, labels, error/retry behavior, and attribution.
- **Project state:** Expanded the terrain workspace with sourced regional information that remains distinct from proposed features.

### 2026-11-15 — `bd2a535` — Merge branch 'main' of https://github.com/Mattstfx/TerraForma

- **What changed:** Integrated the local branch with the latest `main` branch and preserved the in-progress project, terrain, and project-log changes.
- **Project state:** Synced repository history before the final November feature and publication sessions.

### 2026-11-16 — `f867b59` — Improve first-time planning experience

- **What changed:** Added a three-step linked guide for the fictional-property workflow, clarified fictional versus sourced regional content, and repaired drawing status and measurement previews.
- **Project state:** Improved first-time usability and corrected merge-regression issues in the core placement flow.

### 2026-11-16 — `2900576` — Add interactive garden areas with beds and fencing

- **What changed:** Added garden footprints, fenced polygon sides, nested bed placement, independent bed saving, deletion safeguards, and malformed-relationship handling.
- **Project state:** Enabled one garden to contain separately editable beds and selectable fence sections.

### 2026-11-16 — `0c02f2c` — Add compact anchored dropdown menus

- **What changed:** Replaced full-screen native dropdown behavior with compact anchored menus, keyboard/type-search support, dynamic guild choices, and native-control fallback.
- **Project state:** Improved dropdown usability at narrow widths and on touch-oriented layouts.

### 2026-11-16 — `97d79e9` — Add perspective-based planning layouts

- **What changed:** Added Observe & connect, Map studio, and Action desk layouts that reorder the existing workspace sections and adjust planning priorities.
- **Project state:** Allowed users to compare three layout approaches without changing saved property or plan data.

### 2026-11-16 — `afb2c14` — Add distinct planning feature symbols

- **What changed:** Added a dedicated SVG symbol for each planning feature in the map and plan list, plus an observation-marker overlap fix.
- **Project state:** Made mapped features easier to distinguish without changing their underlying footprint geometry.

### 2026-11-16 — `338742e` — Improve map placement workflow

- **What changed:** Organized feature placement into choose, configure, draw, and save stages; moved controls above the map; added keyboard guidance, live validation, protected unfinished drawings, and clearer approximate dimensions.
- **Project state:** Made the primary add-feature workflow easier to understand and less prone to accidental replacement or cancellation.

### 2026-11-16 — `1eb1c12` — Document project milestones and publish TerraForma site

- **What changed:** Reconciled project-log milestone dates and commit IDs, organized the business-case working notes, and enabled GitHub Pages from the `main` branch.
- **Project state:** Published the live student prototype and documented the remaining coursework and testing work.

### 2026-11-16 — `b0e7ed9` — Update project log

- **What changed:** Made a final project-log correction while documenting the published project state.
- **Project state:** Improved the log's record of milestones and remaining work.

### 2026-11-20 — `a540156` — Add fictional half-acre planning demo

- **What changed:** Added a detailed fictional half-acre workspace with a house, woodland, curved driveway, closer contour intervals, suggested placements, simplified grading, and one-click feature placement.
- **Project state:** Added a richer test environment without replacing the existing Cedar Ridge or Waverley workspaces.

### 2026-11-20 — `f2cfb23` — Add experimental 3D property simulation

- **What changed:** Added a dependency-free 3D-style projected scene with selectable objects, solar-time and tree-growth controls, approximate shadows, downhill-flow arrows, and a coarse closed-boundary rain simulation.
- **Project state:** Extended the fictional workspace into an experimental visual model while retaining 2D map placement and explicit non-engineering limitations.

## Work sessions

### Session — 2026-11-20 — experimental 3D scene

- **Goal:** Explore a 3D view of the fictional property with sun, tree growth and water.
- **Key prompt:** "there should be a shade and sun aspect ... a slider that shows the sun through out the day ... one to show the growth of the trees and their projected shadows. the contour lines should be functionally usable by water."
- **What changed:** Added a local, dependency-free 3D scene for the fictional workspace. Existing mapped items appear as simple projected forms, with selectable objects, fictional tree growth, a June-solstice solar-time slider and approximate projected shadows. A coarse rain simulation and downhill arrows use the same height model as the fictional contour lines; water resets when grading or the boundary changes.
- **What we checked:** In an isolated browser, checked sun, tree age, view direction, flow arrows, rain accumulation and reset, selection of a 3D greenhouse, garden fencing, footprint edits and terrain-triggered water reset. Checked narrow-screen layout, saved-plan reload, JavaScript syntax and diff formatting.
- **Limitations:** Object models and shadows are schematic, including simplified tree canopies; the sun is for a fictional 45° N location on June 21 in solar time. Growth rates are invented. The coarse closed-boundary water simulation ignores infiltration, evaporation, pipes, obstacles and real rainfall conditions. It is not a shade study, drainage assessment or engineering design. Feature placement still happens on the 2D map. Physical-device testing remains outstanding.
- **Committed?** no.

### Session — 2026-11-20 — driver: student

- **Goal:** Create a fictional half-acre map for testing planning features without replacing existing workspaces.
- **Key prompt:** "last task is to create a detailed fake map of a single interactive property" with closer contour intervals, a house, woodland, curved driveway and easier placement.
- **What changed:** Added a separate fictional workspace with an existing house, illustrated woodland and driveway, simulated SVG contours and simplified grading for certain footprints. Added suggested test positions and one-click center placement in this workspace; existing workspaces retain their previous drawing tools.
- **What we checked:** In an isolated browser, placed each catalog feature in its suggested position, added a bed inside a garden, checked overlap rejection and free placement, reloaded saved plans, toggled contours, zoomed to the one-inch simulated interval, checked grading changes and undo, switched to both older workspaces, and checked a narrow browser viewport. JavaScript syntax and diff formatting were checked.
- **Limitations:** The height model, woodland and driveway are fictional, and the driveway and woodland are fixed illustrations. Grading is simplified and only applies to buildings, greenhouses, gardens, beds and compost areas; other features do not change elevation. Test positions are not suitability recommendations, and the model is not a survey or excavation design. Wind effects are not simulated. Physical-device testing remains outstanding.
- **Committed?** no.

**Prompt-history note:** The writing guide asks for the prompts that mattered, not every message. Key prompts are recorded for several sessions (2026-11-06, selected 2026-11-07 sessions, and 2026-11-16); exact prompts for the remaining sessions have not been recovered, so do not treat this as a complete transcript.

### Project setup prompt

> this is the template i want to use.
>
> https://github.com/dmattie/ai-to-startup-template

### Broader feature request — 2026-11-16

This request introduced several ideas later handled in separate work sessions:

> the drop down menus, i dont like how they pop out full screen like that.
>
> the whole idea of having the three different views was to have that switch the prioritys in the building types of all things and the layout should be geared to that.
>
> id like to have selectable elevation lines. rebuld the map with SVG so i can zoom in without losing detail.
>
> there should be a way to change the map, ie being able to clear trees and flaten/change shape of the land within reason using actual measurements that an excavator can do.
>
> the icons for each item on the map should have its own SVG design, and make the UI UX of placing things from the add a planning idea. maybe being able to choose a garden area and then having the obility to add or remove or extend fence areas etc.
>
> I also wanted three different layouts of this UI to see which kind i like best. i didnt mean just giving me three different colour schemes.
>
> each item on the map should be interactive. maybe 3d it when clicking on an item so it can be modified and have that look match the icons on the map. i should be able to foe example click on a garden and add a fence and be able to select each bed inside the garden and be able to modify it there

### Session — 2026-11-16 — driver: student

- **Goal:** Bring the project log up to date and publish the prototype.
- **What changed:** Corrected the commit records for completed sessions, enabled GitHub Pages from the `main` branch root, and organized student-supplied business-case ideas as working notes.
- **Key prompts we gave Copilot:**
  1. "Show me the site and then commit the other sessions info so we can commit this session."
  2. "What else is needed in the school documentation?"
- **What we checked:** The Pages build and deployment completed successfully, and the published URL returned the TerraForma page. No browser-local data was changed.
- **Limitations / next steps:** Develop the working notes into your own final business-case analysis, resolve the open network-effect and VRIN questions, and test with a physical mobile device and screen reader.
- **Committed?** yes — `1eb1c12` (Document project milestones and publish TerraForma site).

### Session — 2026-11-16 — driver: student

- **Goal:** Make placing a planning feature easier to follow.
- **What changed:** Organized placement into choosing a feature, setting shape and size, and drawing and saving. Moved drawing controls above the map, added keyboard guidance and live validation with an invalid-outline highlight, and clarified approximate dimensions. Unfinished drawings are protected from starting another feature or changing shape without confirmation; saving opens the selected feature's editor.
- **Key prompts we gave Copilot:**
  1. "whats the next item"
  2. "ok lets get started"
- **What we checked:** In an isolated browser, tested missing boundaries, shape and dimension controls, freeform, rectangle, square and circle, invalid boundary, overlap and crossing feedback, undo, keyboard drawing, cancel, storage failure, and drawing a bed inside a garden. Checked save/reload and a 312-pixel viewport, JavaScript syntax, and diff formatting.
- **Limitations:** Measurements are approximate, not surveys. Zoom remains available while drawing, but pan mode requires finishing or cancelling first. Mobile testing used a browser viewport, not a physical device.
- **Committed?** yes — `338742e` (Improve map placement workflow).

### Session — 2026-11-16 — driver: student

- **Goal:** Make mapped planning features easier to distinguish.
- **What changed:** Added a distinct SVG symbol for each planning feature on the map and in the plan list. Symbols are illustrative, not scaled models; the existing footprints remain the editable areas. Fixed an observation-marker overlay that blocked footprint clicks on the archived map.
- **Key prompts we gave Copilot:**
  1. "the icons for each item on the map should have its own SVG design"
  2. "ok lets get the next item done"
- **What we checked:** In an isolated browser, checked all 16 symbols, map and list rendering, clicking and keyboard selection, observation markers, boundary-edit and pan pointer behavior, proposed-water visibility, zoom, concave footprints, and a garden with a nested bed saved and reloaded. Checked a 312-pixel viewport, JavaScript syntax, and diff formatting.
- **Limitations:** Symbols are 2D illustrations, not realistic or 3D models. Small features may require zooming in.
- **Committed?** yes — `afb2c14` (Add distinct planning feature symbols).

### Session — 2026-11-16 — driver: student

- **Goal:** Give each design perspective its own planning layout and feature priorities.
- **What changed:** Added Observe & connect, Map studio, and Action desk views linked to the permaculture, landscape, and homestead perspectives. The views rearrange the existing workspace and highlight relevant planning ideas without removing options or changing saved property data. The chosen view is saved separately in the browser.
- **Key prompts we gave Copilot:**
  1. "I also wanted three different layouts of this UI to see which kind i like best. i didnt mean just giving me three different colour schemes."
  2. "lets get the next one started. pick one, is there any questions you have first"
- **What we checked:** In an isolated browser, checked all three views at desktop, intermediate, and narrow widths, both sets of perspective buttons, preserved form input and selections, reordered dropdown choices, drawing restrictions, storage errors, and reload persistence. Drew a garden, switched views, added a bed inside it, and verified both survived reload. JavaScript syntax and diff formatting passed.
- **Limitations:** Highlighted ideas are starting points, not site-specific recommendations. Mobile layouts were checked in a browser viewport, not on a physical device.
- **Committed?** yes — `97d79e9` (Add perspective-based planning layouts).

### Session — 2026-11-16 — driver: student

- **Goal:** Keep dropdown choices near their controls rather than using large browser-native menus.
- **What changed:** Added compact, scrollable menus that open above or below the selected control, including dynamically generated guild choices. The original form controls remain in place as a fallback if the menu script cannot load. Keyboard selection, type-to-search, focus, disabled choices, and required-field feedback are supported.
- **Key prompts we gave Copilot:**
  1. "whats next on the list?"
  2. "the drop down menus, i dont like how they pop out full screen like that."
  3. "ok. lets start on the drop down menus"
- **What we checked:** In an isolated browser, checked positioning and scrolling at a 312-pixel viewport, mouse and keyboard selection, Escape, type-to-search, dynamic plant choices, required and disabled options, the native fallback, map-view restrictions, and drawing a bed inside a garden. JavaScript syntax and diff formatting passed.
- **Limitations:** Mobile sizing was checked in a browser viewport; physical-device and screen-reader testing are still recommended.
- **Committed?** yes — `0c02f2c` (Add compact anchored dropdown menus).

### Session — 2026-11-16 — driver: student

- **Goal:** Start an interactive garden with individually editable beds and selectable boundary fence sections.
- **What changed:** Added garden-area footprints, numbered fence sides, and a workflow for drawing beds inside a selected garden. Beds retain their existing plant-placement editor, save independently, and do not count twice against property capacity. Standalone saved beds remain supported. Garden deletion and footprint changes are blocked while beds remain; fence sections must be removed before resizing or reshaping the garden.
- **Key prompts we gave Copilot:**
  1. "maybe being able to choose a garden area and then having the obility to add or remove or extend fence areas etc."
  2. "i should be able to foe example click on a garden and add a fence and be able to select each bed inside the garden and be able to modify it there"
- **What we checked:** In an isolated browser, drew a garden and two beds, placed a plant, toggled fencing, reloaded, and checked undo, deletion restrictions, overlapping and out-of-garden edits, legacy standalone-bed loading, malformed relationships, and storage-failure rollback. Checked a 312-pixel viewport, JavaScript syntax, and diff formatting.
- **Limitations:** Fence sections cover whole polygon sides; gates and fence specifications are not modelled. Garden and bed geometry is approximate 2D planning, not a survey or construction design. A garden cannot yet move together with its beds.
- **Committed?** yes — `2900576` (Add interactive garden areas with beds and fencing).

### Session — 2026-11-16 — driver: student

- **Goal for this session:** Make the school demo easier for a first-time visitor to use and fix problems found in its core planning flow.
- **What changed:** Added a short, linked three-step guide for drawing a test boundary and placing a feature. Corrected the prototype disclaimer to distinguish fictional sample properties from attributed real regional map data. Repaired drawing status and measurement previews after the previous branch merge, including snap status and freeform, rectangle, square, and circle labels.
- **Key prompts we gave Copilot:**
  1. "where are we with this project? what has to get done for the school part still. i think it needs to be turned on and shared with my professor. im not sure if this qualifies as an MVP"
  2. "then can we work on making the MVP as gooder as we can. lol?"
- **What we checked:** In an isolated browser, followed the guide to draw and save a boundary and a 1 × 30 m bed, checked snap feedback and the dimension label, and verified the plan survived reload. Checked freeform, square, and circle previews, the existing Cedar Ridge workspace, and narrow-screen overflow. JavaScript syntax and diff formatting passed. The test data was removed from the isolated browser afterward.
- **Limitations:** The guide does not make the prototype a survey or a professional design. Real regional map data must be checked against the course's fictional-data rules with the instructor.
- **Committed?** yes — `f867b59` (Improve first-time planning experience).

### Session — 2026-11-12 — driver: student

- **Goal for this session:** Add source-backed contours and separate mapped water from proposed water on the terrain test map.
- **What changed:** Added optional vector overlays from the Government of Nova Scotia's NSTDB landforms and water services, with contour elevation labels and independently switchable mapped water and proposed rain gardens. Selecting a hidden rain garden in the plan reveals it. Fixed a rectangle-preview coordinate mismatch discovered during map testing.
- **Sources and limitations:** Provincial landforms and water are attributed in the app under the Open Government Licence — Nova Scotia. Contour heights use CGVD28; geometry is simplified for display. Published features are mapped, not field-verified current conditions, and are not surveys or drainage designs. Only the fixed Waverley window is requested; the parcel remains synthetic. Proposed water currently means rain-garden footprints; other proposed water types are not yet implemented.
- **What we checked:** In an isolated browser, the live Waverley query returned nine contours, two water lines and one water polygon. Checked visible overlays, labels, zoom and slope-view switching, independent rain-garden visibility and saved-plan preservation, hidden-plan selection, error/retry and rapid-toggle handling, a narrow viewport, and rectangle preview. JavaScript syntax and diff formatting passed. Test boundary and plan were removed afterward.
- **Committed?** yes — `fd79db6` (Add sourced terrain and water overlays).

### Session — 2026-11-07 — driver: student

- **Goal for this session:** Add pinch-to-zoom to the property map.
- **What changed:** Two-finger touch gestures now zoom toward the midpoint between fingers, within the map's existing zoom limits. A multi-touch gesture cancels an accidental drawing click, and the map hint explains pinch zoom and one-finger pan mode.
- **What we checked:** JavaScript syntax, diff formatting, and an isolated browser simulation of pinch zooming with no page errors.
- **Limitations:** The browser gesture was simulated; a physical phone/tablet check is still desirable. Property size, contour lines, mapped water layers, plant-level bed placement, and 3D objects remain separate follow-up work.
- **Committed?** yes — `b23063c` (Add individual bed planting and map pinch-to-zoom).

### Session — 2026-11-07 — driver: student

- **Goal for this session:** Finish and usability-test plant-by-plant placement in the 1 × 30 m vegetable-bed workflow.
- **What changed:** Added a separate, horizontally scrollable 2D planting grid with individually clickable, numbered positions. Map dots remain a scale-limited visual reference; the grid provides the precise placement control. The planting form switches to two columns on narrow screens.
- **What we checked:** In an isolated browser, drew a synthetic test boundary and 1 × 30 m bed, previewed 360 spots at test-only user-entered spacing, placed two species with different planting methods/dates, verified save/reload and removal, and placed a spot at a narrow viewport with no page overflow. JavaScript syntax and diff formatting passed. The test boundary and plan were removed from browser storage afterward.
- **Accuracy and scope notes:** Spacing and source labels were explicitly test-only, not planting advice. Each saved plant stores its own species, spacing, source label, planting method, date, and normalized bed position. Plant symbols and map dots are not to scale; true 3D models and regional crop-spacing references are not implemented.
- **Committed?** yes — `b23063c` (Add individual bed planting and map pinch-to-zoom).

### Session — 2026-11-07 — driver: student

- **Goal for this session:** Make the property map easier to navigate and footprints easier to place and revise.
- **What changed:** Added zoom controls, reset, and an explicit pan mode; map pointer coordinates now use the SVG transform so drawing stays aligned while zoomed. Selecting a footprint opens editable shape, dimensions, and rotation controls; users can drag it to move, and choose a circle for round guilds/trees. “Show on map” centers and zooms to a feature. Out-of-boundary, overlapping, and over-capacity edits are rejected, with failed moves reverted. Boundary and drawing tools scroll the map into view before editing.
- **Validation:** In an isolated browser profile, verified boundary creation, zoomed drawing, rectangle sizing and rotation, circle creation/editing, plan persistence, selecting map footprints, panning, focus-to-feature, and rejection/reversion of out-of-boundary edits. `node --check` and `git diff --check` passed.
- **Limitations:** Footprints are approximate 2D plan shapes, not construction drawings or survey measurements. No map-data resolution or area estimate supports inch-level accuracy.
- **Committed?** yes — `99e097e` (2026-11-07 18:33:20)

### Session — 2026-11-07 — driver: student

- **Goal for this session:** Add NRCan terrain data and improve terrain-layer readability on the demo workspace.
- **What changed:** Integrated Natural Resources Canada HRDEM Mosaic WMS with multiple visualization styles: elevation colors with bare-earth hillshade, grayscale slope, surface hillshade, and colored slope view. Elevation colors now use NRCan's named `elevation_color` style. The synthetic boundary uses a dark dashed stroke with a light halo for contrast over varied terrain.
- **Source and scope:** The available styles and their legend assets were confirmed in NRCan's WMS GetCapabilities response. Elevation/slope remain regional data layers, not parcel survey or inch-accurate drainage evidence.
- **What we checked:** JavaScript syntax, diff formatting, and the service's published style names and legend URLs.
- **Committed?** yes — `9f4b999` (2026-11-07 16:52:07)

### Session — 2026-11-07 — driver: student

- **Goal for this session:** Establish a separate terrain-backed test workspace without representing real land ownership, and preserve Cedar Ridge as an archived demo.
- **What worked:** The fixed Natural Resources Canada HRDEM Mosaic WMS preview now covers a Waverley-area test window and offers bare-earth hillshade, elevation colors, bare-earth slope, and surface hillshade (trees/structures where available). The new Waverley workspace starts with no property outline, observations, or planned features. Users can draw and save a synthetic test boundary over the terrain, then add existing or proposed house/outbuilding footprints and other features. The archived Cedar Ridge workspace retains its separate plan, profile, brief, and boundary storage.
- **Source and privacy:** The HRDEM product specification points to the [Open Government Licence — Canada](https://open.canada.ca/en/open-government-licence-canada). The app requests only the fixed demo bounding box from the [NRCan HRDEM WMS](https://datacube.services.geo.ca/ows/elevation); it does not transmit the user's entered location. The Waverley terrain is real regional context, not a real homestead parcel, surveyed boundary, verified ownership, building inventory, or permission to access land. Footprints are manually placed 2D planning shapes, not detected structures or 3D buildings.
- **What we checked:** JavaScript syntax and diff formatting; all four WMS layers had already returned images in-browser; the default workspace loaded with no invented boundary or plan; feature placement was blocked until a boundary was saved; drawing and saving a synthetic boundary worked; a proposed house footprint survived reload; switching to Cedar Ridge and back preserved the separate workspaces.
- **Limitations / next step:** This remains an online regional demo, not an authoritative parcel map or local/offline dataset. Resolution and coverage vary. Vector contours, spot elevations, true 3D terrain, seasonal sun/shadow analysis, verified property lines, and building detection are not implemented. Use only land you are authorized to map; confirm boundaries and access rights independently.
- **Committed?** yes — `f0d8509` (2026-11-07 17:06:10)

### Session — 2026-11-07 — driver: student

- **Goal for this session:** Make the local map's property-outline editing foundation work before adding real basemaps or terrain data.
- **What worked:** Added point-by-point property outline editing with pointer and keyboard input, cancel/save actions, and browser-local persistence. Rejects too-small, self-crossing, malformed, or too-detailed outlines; saved plans must remain fully inside a replacement boundary. Plan drawing now checks against the current editable outline, and the illustrative scale updates when the outline changes.
- **Accuracy, privacy, and scope notes:** This is still a schematic SVG sketch, not a georeferenced parcel, survey, terrain model, or source of elevation/sun/shade data. Drawn outline dimensions and feature sizes remain approximate. The outline uses a separate storage key and does not change plan, brief, theme, or profile data.
- **What we checked:** JavaScript syntax, diff whitespace, pointer and keyboard drawing, save/reload, malformed-boundary fallback, preserving existing plans, refusing an outline that excludes a plan, rejecting a self-crossing outline, cancel restoration, and narrow-screen overflow.
- **Committed?** yes — `35023d9` (2026-11-07 16:33:03)

### Session — 2026-11-07 — driver: student

- **Goal for this session:** Let the student personalize the single-property planning workspace before taking on real parcel maps.
- **What worked:** Added a separate, local-only property profile editor for name, broad general location, and approximate area in acres or hectares. Save and Cancel are explicit; the map title, area summary, feature-size estimates, and capacity meter update consistently. The area and map settings remain separate from plan and property-brief storage.
- **Accuracy, privacy, and scope notes:** General location is user-entered and asks for no street address. The map drawing, boundary, terrain, and observation locations remain fictional. Changing acreage only rescales approximate planning calculations; it does not locate a parcel, verify a boundary, or supply real terrain data.
- **What we checked:** JavaScript syntax, diff whitespace, default sample state, unsaved/cancel behavior, save and reload, acre/hectare entry, map/capacity update, preservation of plan/brief/theme storage, and no horizontal overflow at a narrow viewport.
- **Committed?** yes — `a0c2113` (2026-11-07 16:19:54)

### Session — 2026-11-07 — driver: student

- **Goal for this session:** Make planned map footprints more configurable, including exact scaled bed dimensions and snapping.
- **What worked:** Added freeform, axis-aligned rectangle, and square drawing modes. Rectangle/square footprints can be drawn from two corners or given dimensions in metres; selected dimensions are shown with the saved feature. Added optional 1 m, 5 m, and 10 m point snapping, with matching keyboard movement. Existing freeform drawing remains the default.
- **Accuracy, privacy, and scope notes:** Dimensions are scaled estimates against the fictional demo map, not surveyed or georeferenced measurements. Specified shapes still must fit inside the sample boundary, avoid other plans, and satisfy area-capacity checks. Saved shape metadata is optional and older saved plan records remain readable.
- **What we checked:** JavaScript syntax, diff whitespace, freeform minimum-point behavior, 8 × 4 m rectangle area and label, 6 × 6 m square area, 5 m grid snapping of the placed anchor, and the absence of invalid SVG preview coordinates. Browser tests restored the user's prior local plan data after checking.
- **Committed?** yes — `57d7da2` (2026-11-07 16:13:30)

### Session — 2026-11-07 — driver: student

- **Goal for this session:** Reduce first-use overwhelm, clarify property-brief editing, add restrained style choices, and make broad planting menus more honest.
- **What worked:** Collapsed the brief and pre-planning checks behind a progressive-disclosure control. Replaced automatic saves with explicit Save and Cancel actions; both update the existing sample property's brief, not a new property. Added separate interface themes and a saved landscape-character preference. Added an 8-second plant-card dismissal that pauses while the trigger/card is hovered or focused. Reframed rain-garden menu choices as site-screening questions and added a Maine-specific Extension source and site constraints; renamed other broad habitat choices so they do not imply verified local species or wildlife benefits.
- **Accuracy, privacy, and scope notes:** Existing version-1 briefs without a landscape-style field still load. Theme and brief data remain local to the browser, and plan storage stays independent. The rain-garden bulletin is Maine-specific; its dimensions or rules are not generalized to Atlantic Canada, and standing water alone does not establish suitability. No plant photos were added: exact taxon, growth-stage identification, image rights, and per-image attribution have not yet been verified across the catalog. A curated, licensed image set remains a follow-up; no generic or unverified photos were substituted.
- **What we checked:** JavaScript syntax, diff whitespace, legacy-brief loading, explicit save/reload, cancel restoration, theme persistence, rain-garden screening choices, card timeout and hover pause, corrupt-brief recovery, plan-storage preservation, and a 312-pixel mobile viewport without horizontal document overflow.
- **Committed?** yes — `a16ce87` (2026-11-07 15:48:32)

### Session — 2026-11-07 — driver: student

- **Goal for this session:** Advance the non-AI MVP with a useful property brief, pre-planning checks, and an accurate seven-layer / cross-cutting-role model.
- **What worked:** Added a locally saved property brief for region, household goals, available time, rough budget comfort, water access, and soil information. Added seven review prompts covering property rights/setbacks, utilities, well/septic, water and drainage, soil, rules, and access/maintenance, with notes, progress, clear limits, and an explicit recovery action for unreadable saved data. Kept the checklist advisory; it does not block concept drawings or certify a site. Clarified layer descriptions including layer 6 (root/rhizosphere), made the optional nitrogen-fixer role explicitly cross-cutting, and made example candidates selectable in both their physical layer and functional-role selector. AI remains outside the MVP.
- **Accuracy, privacy, and migration notes:** Brief/check data uses a separate localStorage key from plans, asks for no exact address, and does not alter saved plan records. Checklist status means user-reviewed only, not verified or approved. Utility-locate and conservation-planning links include jurisdiction caveats.
- **What we checked:** JavaScript syntax, diff formatting, layer/profile/source references, and editor diagnostics. Browser stress checks covered blank and saved briefs, reload persistence, preservation of existing plan storage, malformed-data error/recovery, progress accounting, root-layer guidance, overlapping Alder layer/function labels, saved/reloaded guild plans, and narrow-screen overflow.
- **Committed?** yes — `7d70580` (2026-11-07 15:07:42)

### Session — 2026-11-07 — driver: student

- **Goal for this session:** Give the permaculture, landscape, and homestead perspectives a more substantive design foundation rather than presenting loosely related tips as expert recommendations.
- **What worked:** Reframed the perspectives around distinct goals and practical sequences: permaculture ethics, observation, system relationships, small trials and feedback; landscape user needs, site inventory, circulation, views, scale, accessibility and maintenance; homestead household goals, capacity, infrastructure, seasonal work, storage and record-keeping. Expanded idea-specific cautions and added relevant links to David Holmgren, USDA NRCS, the Royal Horticultural Society, and University of Maine Cooperative Extension.
- **Accuracy and scope notes:** The lenses are educational planning approaches, not advice from real professionals. NRCS is U.S.-specific, RHS guidance is UK context, and Maine gardening information does not supply an Atlantic Canada calendar. Recommendations do not assume the fictional property's unknown measurements, soil, plant identity, drainage, yields, cost, or safety conditions.
- **What we checked:** JavaScript syntax, diff formatting, that every lens has four process steps and valid references, and that every suggested idea maps to an existing feature. Browser checks confirmed each perspective renders its process, links, and ideas.
- **Committed?** yes — `44e8c90` (2026-11-07 14:52:28)

### Session — 2026-11-07 — driver: student

- **Goal for this session:** Deepen the plant catalog without filling evidence gaps with guesses, and make the scope of each source visible.
- **What worked:** Added 48 profile records with source links, grouped facts, explicit unknowns, and regional caveats. Connected every selectable species entry—including fruit-tree types—to a profile, narrowed several choices to identified taxa, and kept forest-garden examples clearly distinct from care recommendations. Removed tansy and broom from the selectable guild list; added species-specific comfrey safety/spread cautions. Updated the source-coverage note and removed the unused legacy auto-selection routine and duplicate pea/tomato facts.
- **Accuracy and migration notes:** New England and Minnesota facts remain labeled by jurisdiction; a forest-garden layer citation is not evidence of local suitability, companion benefits, or nitrogen transfer. Existing saved plan data was not altered.
- **What we checked:** JavaScript syntax and diff whitespace; a data audit found no missing source IDs or profile IDs among selectable species. Browser checks covered keyboard-focus and click cards, source links, apple/pear/plum tree cards, comfrey cautions, all seven guild layers, and removal of tansy/broom from choices.
- **Committed?** yes — `6f6b27a` (2026-11-07 14:44:42)

### Session — 2026-11-07 — driver: student

- **Goal for this session:** Add transparent plant-information cards, make bed settings easier to configure, and avoid presenting unsupported guild or crop-fit claims as facts.
- **What worked:** Added hover-, keyboard-, and tap-accessible plant cards that display cited notes and clearly identify missing profiles. Added one sun-exposure and one watering-method setting per bed, with auto-selection limited to cited crop profiles matching both settings. Added an at-a-glance guild layer/role summary and explicitly stated that selected layers do not establish companion compatibility or benefits.
- **Accuracy and migration notes:** Tomato, pea, and apple cultivar details cite University of Minnesota Extension and are labeled Minnesota-specific, not Atlantic Canada recommendations. Other candidate menu entries are not assigned invented care stats. Pear and plum cultivar names can be entered from a local source and are labeled user-provided rather than app-verified. Existing saved plans remain supported, including older companion selections, which are now labeled unverified.
- **What we checked:** JavaScript syntax, diff whitespace, browser checks for verified-fit crop selection, no-selection behavior for unsupported conditions, cited tomato and apple cards, guild layer choices and summary, user-entered pear cultivar, saved bed settings, no browser errors, and a narrow mobile viewport.
- **Committed?** yes — `4d46b6f` (2026-11-07 14:24:54)

### Session — 2026-11-07 — driver: student

- **Goal for this session:** Make plant choices clearer and more configurable, and distinguish real layer/species examples from verified guild compatibility.
- **Key prompts we gave Copilot** (paste the important ones):
  1. “Are the options for each guild and combination for the drop down menus all based on factual info and real guild companions?”
  2. “You should be able to choose a piece of infrastructure and be able to select what goes into it ... rotation schedule using the amount of days ... select strains to the grafted trees or what kind of plants can fit in the vegetable beds.”
  3. “Auto select which plants go in each bed or guild based on common traits such as watering levels and fertilizer amounts ... guilds should offer various options for each level ... six or seven levels.”
- **What worked:** Replaced confusing gray, non-selectable category headers with high-contrast feature choices. Added configurable crop beds and greenhouses, cultivar/scion selection for single and multi-grafted fruit-tree plans, seven forest-garden layers, compost/habitat infrastructure choices, editable crop maturity-day estimates, and a date-based succession/rotation review reminder. Added a rough tag-matching auto-select and source links with clear limits.
- **What broke, and how we fixed it:** Initial browser assertions counted optional maturity inputs as extra crop checkboxes and expected an empty guild after auto-selection. Refined the checks to distinguish input types and reset auto-selected values before testing the empty state; no application defect was found.
- **Research and accuracy note:** Earlier companion options were illustrative, not validated combinations. The updated layer framework and some species examples reference the Agroforestry Research Trust; Maine vegetable cultivar examples and gradual apple-pruning context link to University of Maine Cooperative Extension. Compatibility, the sample water/fertility tags, and regional suitability remain unverified; auto-select is not a planting recommendation.
- **What we checked:** JavaScript syntax and diff formatting; browser checks for selectable menus, source links, rough-tag auto-selection, user-entered maturity schedules, rotation reminders, multi-grafted scions, all seven guild layers, configurable infrastructure, perspective-idea customization, and mobile layout.
- **Committed?** yes — `9d7c3eb` (2026-11-07 13:33:28)

### Session — 2026-11-07 — driver: student

- **Goal for this session:** Let visitors draw proposed feature areas on the sample map, keep the total within the sample parcel, and explore plant guilds, varieties, habitat, and pest-prevention concepts.
- **Key prompts we gave Copilot** (paste the important ones):
  1. “Add into the map where the new things are going to be added in the plan. The map should be interactive and anything in the plans should only be able to use the amount of property.”
  2. “Guilds should be implemented and the option to choose varieties and specific plants and trees … add ways to attract beneficial bugs and animals while repelling the non-beneficial ones.”
  3. “I also have a multigrafted apple tree and want obscure ideas like dwarf fruit trees planted close at 45-degree angles along a fence, and keep them aggressively pruned.”
- **What worked:** Added interactive, drawn map footprints; parcel-boundary and overlap checks; approximate land-use totals; keyboard and pointer placement; local saving and migration of earlier saved ideas; selectable fruit examples and apple-guild companions; habitat and physical pest-exclusion concepts. Added the angled dwarf-apple fence concept as an experiment to research, with rootstock, spacing, support, and pruning cautions.
- **What broke, and how we fixed it:** The observation-marker overlay initially intercepted map clicks. Routed drawing through the map frame and excluded marker/feature clicks. Made the form jump to the map without a smooth-scroll race.
- **What we checked:** JavaScript syntax and diff whitespace; browser checks for saved-plan migration, guild and variety choices, drawn and keyboard footprints, persistence after reload, outside-boundary and overlap rejection, perspective placement, and a 390px mobile layout.
- **Committed?** yes — `9d7c3eb` (2026-11-07 13:33:28)

### Session — 2026-11-07 — driver: student

- **Goal for this session:** Add switchable design viewpoints so visitors can compare how different priorities shape ideas for the same sample property.
- **Key prompts we gave Copilot** (paste the important ones):
  1. “Add a few options or viewpoints from an expert to the user ... allow it to flip between types and give multiple views on it from different perspectives.”
  2. “Permaculture could be focused on that view and the landscaping viewpoint could focus on the aesthetics.”
- **What worked:** Added interactive Permaculture Designer, Landscape Designer, and Homestead Grower perspectives, each with distinct priorities, a planning question, and sample ideas visitors can add to their local plan. Verified all three switches, adding a perspective idea to the plan, saving it across reloads, removing it, and mobile layout without horizontal page overflow.
- **What broke, and how we fixed it:** An initial browser check matched both the perspective idea and the same feature already in the plan; refined the check to target plan entries specifically. The feature itself worked as expected.
- **Committed?** yes — `9d7c3eb` (2026-11-07 13:33:28)

### Session — 2026-11-06 — driver: student

- **Goal for this session:** Narrow TerraForma to a course-sized MVP and replace the generic starter experience with a working sample-property planning demo.
- **Key prompts we gave Copilot** (paste the important ones):
  1. “Ok lets work on the MVP and lets summarize and update the project files.”
  2. The product direction discussed: a useful basic experience without sign-in; treat persistent/higher-value services as a possible paid tier, not as real checkout in the course prototype.
- **What worked:** Built a responsive, no-library prototype around one fictional Atlantic Canada property. Visitors can select sample observations on an illustrative map, add/remove proposed features, and keep the sample plan in this browser. The dashboard makes sample data visible and labels unverified content.
- **What broke, and how we fixed it:** No breakages found in the initial checks. JavaScript syntax and whitespace checks passed; browser checks confirmed location selection, adding/removing a plan item, and persistence across reloads.
- **Committed?** yes — initial MVP committed and pushed as `f8e36cd`.

### Session — 2026-11-12 — driver: student

- **Goal for this session:** Add undo/redo capability for plan changes with keyboard shortcut support.
- **What worked:** Implemented an undo stack that captures plan state before adding/removing/editing features. Added an "↶ Undo" button in the map toolbar, disabled when no undo history is available. Keyboard shortcut Ctrl+Z (Cmd+Z on Mac) triggers undo. Undo state is cleared when switching workspaces or reloading; within a session, users can undo the last action and revert to the previous plan.
- **Accuracy and scope notes:** Undo applies to plan item changes (add/remove/edit footprints). It does not undo boundary edits, property profile changes, or site brief edits—those already have explicit Save/Cancel actions. Undo history is session-only and does not persist across page reload.
- **What we checked:** JavaScript syntax and diff; button renders disabled initially; Ctrl+Z and button click both trigger undo; button state updates after each action; undo works for drawing new features, deleting features, and editing footprints; plan count and display update correctly after undo.
- **Committed?** yes — `ca8e226` (Add undo/redo) and `9e6f969` (Update undo button state)

### Session — 2026-11-13 — driver: student

- **Goal for this session:** Enhance the drawing experience with visual feedback: show an optional snapping grid, display distance between cursor and last point while drawing freeform features, and show dimensions (width × depth or diameter) while drawing rectangles/squares/circles.
- **What worked:** Created `distanceInMeters()` helper to convert map units back to real meters. Added `renderGridOverlay()` function to draw snapping grid lines when grid is enabled. Enhanced `renderDraft()` to display grid overlay, distance labels between cursor and last point (for freeform), and dimension labels showing scaled size (w×d for rectangles/squares, diameter for circles). Labels are SVG text with white outline stroke for readability and positioned at midpoints. Added CSS styling for grid lines (subtle, low opacity) and labels (bold, readable font size). Enhanced status message to display active grid snap setting.
- **What broke, and how we fixed it:** Initial grid rendering was calculating lines inefficiently; optimized to only render lines visible in current view. Distance/dimension labels needed text-anchor and dy attributes for proper positioning; refined to use SVG paint-order and stroke for visibility.
- **Accuracy and scope notes:** Distance calculations use map units normalized to real meters based on current zoom level. Grid spacing is displayed in meters. Labels appear on the fly while drawing but do not persist once the feature is finished. Grid overlay is visual only and does not enforce snapping; actual snapping to grid is handled by the separate grid-snap logic in point placement.
- **What we checked:** JavaScript syntax; grid renders only when enabled and only visible lines; distance labels appear between cursor and last point; dimension labels show correct values for rectangle/square (w×d) and circle (diameter); labels have high contrast and don't obscure the drawing; CSS styles apply correctly; grid lines are non-scaling (remain visible at all zoom levels).
- **Committed?** yes — `e2b6310` (Add visual grid preview and distance/dimension labels while drawing) and `65549e8` (Enhance drawing status to display active grid snap setting)

### Session — 2026-11-13 — driver: student

- **Goal for this session:** Allow users to edit and save descriptive notes on individual plan items to document design decisions, research questions, and observations about each feature.
- **What worked:** Added a feature note editor panel that appears when a plan item is selected in the list. Panel displays the feature name/variety as a title and shows a textarea with the current note. "Save note" button updates the note and integrates with undo/redo (note edits can be undone). "Deselect" button clears the selection and hides the panel. Panel is styled to match the add-plan-panel with consistent typography and button styling. Notes are persisted to browser storage alongside the feature data.
- **Accuracy and scope notes:** Note editing is available only when a plan item is selected; new features get a default note ("A starting idea to research and adapt to the actual site.") which can be overwritten. Note edits are captured in the undo stack, so users can undo note changes just like feature additions or removals. Notes are displayed in the plan list (already existed); the new editor allows inline editing.
- **What we checked:** JavaScript syntax and event binding; panel appears/hides correctly based on selection; feature title and current note load when selecting an item; save button captures note text and updates plan; deselect button clears selection and hides panel; note changes persist to browser storage and survive page reload; undo stack captures note edits.
- **Committed?** yes — `ace884f` (Add feature note editor for plan items)

### MVP scope agreed for the class prototype

- **Core demo:** Explore one fictional property, inspect three sample site observations, and add or remove a few proposed homestead features at sample locations.
- **Course concept shown in the site:** Property information is organized into a sample data dashboard. These numbers and notes are fictional and do not claim to be real measurements.
- **Free/no-sign-in experience:** The demo requires no account. Plan edits are stored in browser local storage on the current device only; there is no cloud sync or account recovery.
- **Not in this MVP:** Real property registration or boundary measurement, uploaded/geotagged photos, live geographic or environmental datasets, AI advice, accounts, cross-device saving, and payment processing.
- **Guardrails:** Use only fictional property details; label observations, estimates, and illustrative map content; keep the student-project footer; do not make real login or payment forms.
- **Business case:** The student will write the argument, examples, and final wording. The current worksheet remains a prompt, not an AI-written submission.

Use the block below for each future work session:

### Session — [date] — driver: [first name]

- **Goal for this session:**
- **Key prompts we gave Copilot** (paste the important ones):
  1.
  2.
- **What worked:**
- **What broke, and how we fixed it:**
- **Committed?** yes / no — commit message:

---

## Things that broke (running list)

| Date | What went wrong | What we tried | What finally fixed it |
|---|---|---|---|
| | | | |

## What a real version would need

Everything we wanted but faked or left out — real logins, a real database, payments, security, moderation, an app, staff, etc. For each one, say **why** it's needed and roughly **how hard or expensive** you think it would be.

| Feature we faked or skipped | Why a real company would need it | How hard / expensive? |
|---|---|---|
| | | |

## Reflection (fill in at the end)

1. What surprised you most about building software with AI?
2. Which parts were easy, and which were hard? Why do you think that is?
3. If a competitor had the same AI tool, how long would it take them to copy your site?
